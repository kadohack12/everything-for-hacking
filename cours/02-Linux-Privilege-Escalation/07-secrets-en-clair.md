# 2.7 — Secrets en clair : chercher, vérifier, réutiliser

> Fiche du chapitre 2.7 du module [02 — Linux : Privilege Escalation](README.md).
> Plan complet : [README.md#plan](README.md#plan).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

- énumérer les fichiers à secrets par leur **nom** quand une recherche par contenu échoue ;
- lire un `.env`, un `.gitconfig`, un historique de shell et en extraire un identifiant utilisable ;
- lire l'environnement d'un processus, y compris quand ce processus est root, et connaître les deux
  pièges de `/proc/<pid>/environ` ;
- prouver qu'un secret trouvé donne accès à quelque chose, au lieu de le recopier dans le rapport ;
- écrire la remédiation : rotation, portée minimale des jetons, et nettoyage de l'historique.

Sorties mesurées sur Debian (noyau 6.8), uid 10001, `sudo` disponible. Les chemins
`/opt/privlab27/...` sont ceux du lab en fin de fiche.

## Le mécanisme

### Un secret n'est pas un droit, c'est un droit emprunté

Un mot de passe, un jeton ou une clé ne donnent rien par eux-mêmes : ils permettent de **devenir**
quelqu'un d'autre auprès d'un service. C'est pour ça qu'un secret trouvé ne s'exploite pas comme un
binaire SUID : il n'y a pas d'`exec` à faire, il y a une identité à emprunter.

Deux conséquences pratiques :

- **la vérification remplace la démonstration** : un mot de passe non testé n'est pas une trouvaille,
  c'est une hypothèse — et le rapport doit dire laquelle des deux ;
- **la portée compte plus que la valeur** : un jeton de lecture limité à un dépôt vaut moins qu'un
  mot de passe de base réutilisé partout. C'est la réutilisation qui transforme une fuite locale en
  escalade.

### Où ils se cachent

| Source | Fichier typique | Pourquoi il fuit |
| --- | --- | --- |
| configuration applicative | `.env`, `config/*.yml`, `wp-config.php` | créé par un humain, en `644` |
| confort d'outil | `.netrc`, `.pgpass`, `.my.cnf` | « pour ne pas retaper le mot de passe » |
| historique de shell | `.bash_history`, `.zsh_history`, `.mysql_history` | commande tapée avec `-p…` |
| dépôt git | `.git/config` | jeton dans l'URL du remote |
| environnement de processus | `/proc/<pid>/environ` | variable exportée au lancement |
| sauvegarde | `*.tar.gz.enc`, `*.sql.gz` | chiffrée avec un mot de passe qui traîne à côté |

```mermaid
flowchart TD
    A["fichiers de conf<br/>.env, .netrc, .gitconfig"] --> B["candidats<br/>utilisateur + secret"]
    C["historique de shell"] --> B
    D["/proc/PID/environ"] --> B
    B --> E{"réutilisation testée ?"}
    E -->|"base, SSH, API, archive"| F["accès prouvé"]
    E -->|échec| G["hypothèse à écarter<br/>ou à roter plus tard"]
    F --> H["pivot : autre compte,<br/>puis root"]
```

## Énumération manuelle

### 1. Par le nom, d'abord

Une recherche par contenu rate les fichiers dont le format ne contient pas le mot « password ». La
recherche par nom, elle, trouve les conventions.

```bash
ls -la /opt/privlab27/app/
```

```text
-rw-r--r-- 1 root root   89 Dec  1 02:14 .env
-rw-r--r-- 1 root root   84 Dec  1 02:14 .gitconfig
drwxr-xr-x 2 root root 4096 Dec  1 02:14 config
-rwxr-xr-x 1 root root   99 Dec  1 02:14 deploy.sh
```

Le `ls -l` sans `-a` ne montre **ni** `.env` **ni** `.gitconfig` : deux fichiers à secrets invisibles
dans la commande la plus utilisée. Les noms à essayer, dans l'ordre :

```text
.env  .env.*  .netrc  .pgpass  .my.cnf  .aws/credentials  .docker/config.json
.gitconfig  .git-credentials  .npmrc  .pypirc  id_rsa  id_ed25519  authorized_keys
config.php  wp-config.php  database.yml  settings.py  docker-compose.yml
*.tar.gz.enc  *.sql  *.bak  *.old
```

### 2. Par le contenu, avec ses angles morts

```bash
grep -rIl -E 'password|secret|token|api[_-]?key' /opt/privlab27/app
```

```text
grep: /opt/privlab27/app/config/database.yml: Permission denied
/opt/privlab27/app/.env
```

Deux informations dans cette sortie. Le fichier trouvé (`.env`) et le fichier **inaccessible**
(`database.yml`, en `640 root:root`) : la recherche a échoué sur lui, pas conclu qu'il était propre.
`grep` renvoie d'ailleurs le code 2 dans ce cas, ce qui casse un pipeline qui teste `$?`.

Et le trou classique : `.netrc` ne contient pas `password=`, mais `password valeur`.

```bash
grep -rn 'password=' /home/openhands/.netrc ; echo "code=$?"
grep -rn 'password' /home/openhands/.netrc
```

```text
code=1
machine git.exemple.local
  login deploy
  password jeton-9f2a7c
```

Un `grep password=` ne trouve rien et un rapport conclut « pas de secret ». Un `grep password`, ou
mieux la liste de noms ci-dessus, le trouve en une seconde.

### 3. L'historique de shell

```bash
grep -nE 'pass|token|secret|ssh |mysql|psql' ~/.bash_history
```

```text
2:export API_TOKEN=jeton-9f2a7c
3:./deploy.sh
```

L'historique est le journal des commandes **réussies et ratées** : on y trouve les mauvais mots de
passe, les chemins de clés, et les serveurs essayés. Il est en `644` par défaut sur beaucoup de
systèmes, donc lisible par tous les comptes locaux.

### 4. L'environnement d'un processus

```bash
MY_SECRET=jeton-9f2a7c nohup sleep 300 &
tr '\0' '\n' < /proc/$!/environ | grep MY_SECRET
ps eww -p $! | tr -s ' ' | grep -o 'MY_SECRET=[^ ]*'
```

```text
MY_SECRET=jeton-9f2a7c
MY_SECRET=jeton-9f2a7c
```

Pour un processus d'un **autre** compte, la lecture est refusée :

```bash
tr '\0' '\n' < /proc/<pid_root>/environ
```

```text
bash: /proc/27783/environ: Permission denied
```

Et le piège qui coûte cinq minutes : `sudo cat` fonctionne, `sudo` avec une redirection ne
fonctionne pas.

```bash
sudo tr '\0' '\n' < /proc/<pid_root>/environ
sudo cat /proc/<pid_root>/environ | tr '\0' '\n' | grep ROOT_SECRET
```

```text
bash: /proc/27783/environ: Permission denied
ROOT_SECRET=MotDePasseBase2019
```

La redirection `<` est ouverte par **mon** shell, avant que `sudo` ne s'exécute : le noyau contrôle
l'ouverture au nom de mon compte. Seule la seconde forme lit en root. Bonus de la seconde forme :
`SUDO_COMMAND=…` apparaît dans l'environnement et révèle la ligne de commande complète.

### 5. Les droits des fichiers à secrets

```bash
find /opt /home /srv -maxdepth 4 -type f \( -name '.env' -o -name '*.yml' -o -name '*.netrc' \) \
  -perm -o=r 2>/dev/null
ls -l ~/.netrc
```

```text
/opt/privlab27/app/.env
-rw-r--r-- 1 root root 65 Dec  1 02:14 /home/openhands/.netrc
```

Tout fichier à secret lisible par `o` est une fuite dès qu'un compte non privilégié existe sur la
machine.

## Exploitation pas à pas

### Cas A — un `.env` en 644, une sauvegarde chiffrée à côté

```bash
cat /opt/privlab27/app/.env
```

```text
DB_HOST=127.0.0.1
DB_USER=app
DB_PASSWORD=MotDePasseBase2019
SECRET_KEY=6f1c9b7a2e5d4c8b
```

Le mot de passe ne s'arrête pas à la base : il est souvent réutilisé pour les sauvegardes. Ici, une
archive chiffrée traîne dans un répertoire de déploiement, en `644` — donc lisible.

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:MotDePasseBase2019 \
  -in /opt/privlab27/backup/boutique.tar.gz.enc | tar xzO
```

```text
uid=0(root) gid=0(root)
last backup: 2026-12-01 02:00
```

L'archive a été produite par root : son contenu est une preuve d'accès, pas une capture d'écran de
plus. C'est la forme de vérification à garder pour le rapport — un secret qui déverrouille une
ressource que je ne pouvais pas lire avant.

### Cas B — un jeton dans l'URL du remote

```bash
git config -f /opt/privlab27/app/.gitconfig --get remote.origin.url
```

```text
https://deploy:jeton-9f2a7c@git.exemple.local/boutique.git
```

Le jeton est en clair dans la configuration, donc dans chaque copie du dépôt et dans chaque
sauvegarde. La vérification est un `git clone` ou un `git ls-remote` avec cette URL : ce que le
jeton permet dépend de sa portée (lecture, écriture, administration). Je ne le teste pas ici — il
n'y a pas de serveur git dans la sandbox, et l'écrire serait inventer une sortie. Ce qui est mesuré,
c'est la présence du secret et son format.

### Cas C — l'historique, et le pivot SSH

Une ligne `ssh app@10.0.0.12` dans l'historique indique un compte de rebond probable. Avec une clé
privée trouvée à côté (`~/.ssh/id_ed25519`, dont les droits disent beaucoup : `600` correct, `644`
copiable par tous), le pivot devient une connexion réelle. Là encore : décrit, pas mesuré, faute de
cible.

### Cas D — l'environnement d'un service root

Un service lancé avec `DB_PASSWORD=…` en variable d'environnement expose ce secret à quiconque peut
lire `/proc/<pid>/environ`. Tant qu'il tourne sous mon uid, je le lis ; sous root, il faut root —
mais un `ps eww` mal filtré, un core dump, ou un `/proc` monté sans `hidepid` élargissent la fuite.
La variable d'environnement est un des pires endroits pour un secret : elle est lisible, héritée par
les enfants, et recopiée dans les journaux de crash.

### Ce qui ne marche pas

- **Un secret sans cible joignable.** Un mot de passe de base pour un serveur qui n'écoute plus ne
  vaut rien ; le noter comme « non vérifié ».
- **Un secret déjà roté.** Les jetons des vieux commits sont souvent morts : tester avant de
  conclure, et ne pas confondre « trouvé » et « valide ».
- **Un `.env` en 600 root lu par personne.** Le fichier existe, il n'est pas lisible : ce n'est pas
  une piste pour l'escalade locale, mais pour la revue de configuration.
- **`grep -r` sur `/` sans filtre.** Les faux positifs (`password` dans une page d'aide) noient le
  résultat ; filtrer par `-I` (binaires) et par extensions.

## Remédiation

**Fermer les fichiers.** `chmod 600` sur les fichiers à secrets, `700` sur leur répertoire, et un
propriétaire qui n'est pas root quand le service tourne sous un compte dédié. Un `.env` en 640
groupe applicatif est un bon compromis.

**Sortir les secrets de l'environnement.** Un fichier en `600` lu au démarrage, ou un coffre
(Vault, `systemd-creds`, KMS) avec injection à l'exécution. Les variables d'environnement sont
visibles dans `/proc`, héritées, et présentes dans les journaux de crash.

**Ne jamais mettre un jeton dans une URL de remote.** Utiliser un `credential.helper` ou une clé
déploiement ; en cas de fuite, roter **puis** réécrire l'historique (`git filter-repo`), parce que
le secret reste dans les vieux commits et les forks.

**Nettoyer l'historique.** `HISTCONTROL=ignorespace` et un espace devant les commandes sensibles,
`history -d` pour une ligne, et une politique de rétention courte. L'historique n'est pas un journal
d'audit : il ne doit pas contenir de credentials.

**Limiter la portée.** Un jeton de lecture pour un usage de lecture, une clé SSH par service avec
`command=` et `from=` dans `authorized_keys`, un mot de passe de base unique par application. La
rotation reste la seule mesure qui répare une fuite déjà survenue.

**Réduire la visibilité de `/proc`.** `hidepid=2` sur `/proc` et `kernel.yama.ptrace_scope=1`
empêchent la lecture de l'environnement des autres comptes — utile, mais ce n'est pas une
protection contre root.

## Lab — un `.env`, une archive, une preuve

**But** : partir d'un fichier de configuration lisible, en extraire un secret, et prouver qu'il
ouvre une ressource protégée.

**Mise en place** — conteneur ou VM jetable uniquement : le lab crée des fichiers root et un
historique avec de faux identifiants. Jamais sur la machine hôte.

```bash
sudo apt-get install -y openssl
sudo rm -rf /opt/privlab27
sudo install -d -m 755 /opt/privlab27/app/config /opt/privlab27/backup
printf 'DB_HOST=127.0.0.1\nDB_USER=app\nDB_PASSWORD=MotDePasseBase2019\n' | sudo tee /opt/privlab27/app/.env
sudo chmod 644 /opt/privlab27/app/.env
printf 'production:\n  password: MotDePasseBase2019\n' | sudo tee /opt/privlab27/app/config/database.yml
sudo chmod 640 /opt/privlab27/app/config/database.yml
printf '[remote "origin"]\n\turl = https://deploy:jeton-9f2a7c@git.exemple.local/boutique.git\n' | sudo tee /opt/privlab27/app/.gitconfig
sudo chmod 644 /opt/privlab27/app/.gitconfig
printf 'uid=0(root) gid=0(root)\nlast backup\n' > /tmp/dump.txt
sudo install -m 600 /tmp/dump.txt /opt/privlab27/backup/dump.txt
sudo sh -c 'cd /opt/privlab27/backup && tar czf - dump.txt | openssl enc -aes-256-cbc -pbkdf2 -pass pass:MotDePasseBase2019 -out boutique.tar.gz.enc && rm -f dump.txt'
sudo chmod 644 /opt/privlab27/backup/boutique.tar.gz.enc
printf 'machine git.exemple.local\n  login deploy\n  password jeton-9f2a7c\n' > ~/.netrc
chmod 644 ~/.netrc
printf 'ls -la\nexport API_TOKEN=jeton-9f2a7c\n./deploy.sh\n' > ~/.bash_history
ls -la /opt/privlab27/app /opt/privlab27/backup
```

**Questions**

1. Quels fichiers à secrets sont lisibles par mon compte ? Donne deux commandes : une par nom, une
   par contenu.
2. Pourquoi `grep -r 'password='` sur ce répertoire ne suffit-il pas ? Cite deux angles morts
   observés.
3. Quel secret ouvre la sauvegarde, et quelle commande le prouve ?
4. Le mot de passe se trouve aussi dans `database.yml`, pourtant `grep` ne le voit pas. Est-ce une
   erreur de configuration ou un manque de droits — et que faire dans chaque cas ?

<details>
<summary>Correction</summary>

**Question 1** — par le nom, puis par le contenu :

```bash
ls -la /opt/privlab27/app/
grep -rIl -E 'password|secret|token' /opt/privlab27/app
```

```text
-rw-r--r-- 1 root root   89 Dec  1 02:14 .env
-rw-r--r-- 1 root root   84 Dec  1 02:14 .gitconfig
grep: /opt/privlab27/app/config/database.yml: Permission denied
/opt/privlab27/app/.env
```

Le `ls -la` révèle les deux fichiers en point ; le `grep -l` ne trouve que `.env` et signale
`database.yml` en erreur de permission.

**Question 2 — les deux angles morts :**

1. `.netrc` contient `password jeton-9f2a7c` sans `=` : `grep 'password='` renvoie le code 1
   (aucune correspondance) alors que le secret est là.
2. `database.yml` est en `640 root:root` : `grep` ne peut pas le lire, et le code de retour 2 le
   signale — un script qui teste seulement « sortie vide » conclut à tort.

**Question 3 — l'archive :**

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:MotDePasseBase2019 \
  -in /opt/privlab27/backup/boutique.tar.gz.enc | tar xzO
```

```text
uid=0(root) gid=0(root)
last backup
```

Le fichier déchiffré a été écrit à l'origine par root : l'accès est prouvé, pas seulement supposé.
Sans le mot de passe, `openssl` échoue avec `bad decrypt` — le test négatif se fait en changeant un
caractère.

**Question 4 — `grep` aveugle, pas configuration cassée :**

`database.yml` est en `640 root:root` : c'est **un bon réglage**. La recherche ne le voit pas parce
qu'elle n'a pas les droits. Dans ce cas, on note « non lisible, à revoir si le compte change ».
Si le même fichier était en `644`, ce serait une erreur de configuration — et le secret serait à
roter, pas seulement à `chmod`.

**Nettoyage** :

```bash
sudo rm -rf /opt/privlab27 /tmp/dump.txt
rm -f ~/.netrc ~/.bash_history
```

</details>

## Ce qu'il faut retenir

Un secret ne s'exploite pas, il s'emprunte : le trouver ne suffit pas, il faut prouver qu'il ouvre
quelque chose. Chercher par nom avant de chercher par contenu, lire en `ls -la`, et se méfier des
deux angles morts de `grep` — le format sans `=` et le fichier illisible. Dans `/proc`, la
redirection `<` s'ouvre avec mes droits : `sudo cat` oui, `sudo tr <` non. Enfin, la réutilisation
fait l'escalade, et la rotation reste la seule vraie remédiation.
