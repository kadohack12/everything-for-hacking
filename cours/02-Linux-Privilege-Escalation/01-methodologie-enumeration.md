# 2.1 — Méthodologie : la boucle d'énumération

> Fiche du chapitre 2.1 du module [02 — Linux : Privilege Escalation](README.md).
> Plan complet : [README.md#plan](README.md#plan).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

1. **Produire un rapport d'énumération en moins de quinze minutes** sur une cible inconnue : trois
   pistes classées, chacune avec la commande qui l'a révélée et le test qui la confirmera.
2. **Ordonner mes vérifications par contexte de privilège** — ce qui s'exécute en root d'abord,
   ce qui fuit des données ensuite, le reste en dernier.
3. **Distinguer un vrai positif d'un faux positif** : une permission dangereuse n'est exploitable
   que si quelqu'un de plus privilégié touche le fichier.
4. **Écrire une trace reproductible** : commande exacte, sortie exacte, interprétation, conclusion
   — y compris quand la piste ne mène à rien.
5. **Justifier une remédiation par piste**, pas une liste de courses.

Les sorties citées dans cette fiche viennent d'un conteneur Debian (utilisateur `openhands`,
uid 10001, membre du groupe `sudo`, `sudo` 1.9.16p2). Les chemins et les identifiants diffèrent
chez vous : ce qui compte est la forme des résultats, pas les valeurs.

## Pourquoi une boucle, et pas un script

`linPEAS`, `LinEnum`, `linux-exploit-suggester` sont utiles, mais ils répondent à une autre
question que la mienne. Ils me donnent **tout ce qui est anormal** ; moi, je veux savoir **par quoi
commencer**. Sur une machine un peu chargée, un scanner sort quatre cents lignes dont trois
pistes utiles, noyées dans des permissions légitimes et des faux positifs. Un script ne connaît
pas le contexte : il ne sait pas que le `cron` qu'il signale est mort depuis six mois.

La méthode tient en quatre temps, et elle boucle :

```mermaid
flowchart TD
    A["1. Enumérer<br/>identité, sudo, SUID,<br/>cron, services, secrets"] --> B["2. Formuler une hypothèse<br/>« ce script root est modifiable,<br/>donc je peux y injecter du code »"]
    B --> C{"3. Test contrôlé<br/>une commande qui<br/>prouve ou casse l'hypothèse"}
    C -- "confirmée" --> D{"Droits obtenus ?"}
    C -- "infirmée" --> A
    D -- "root" --> E["4. Trace : commande,<br/>sortie, remédiation"]
    D -- "toujours utilisateur" --> A
    E --> F["Rapport : pistes classées<br/>+ surfaces à durcir"]
```

Trois règles rendent cette boucle efficace.

**Une piste = une observation + une preuve.** « Il y a un fichier world-writable » n'est pas une
piste. « `/opt/backup/run.sh` est en 777 et root l'exécute chaque nuit via `sudo`, donc je peux y
écrire du code qui tournera en root » en est une, parce qu'elle contient déjà le test.

**Le faux négatif coûte plus cher que le faux positif.** Un faux positif me fait perdre deux
minutes. Un faux négatif me laisse bloqué une heure en croyant avoir tout vu. Quand un filtre
renvoie zéro résultat, je ne conclus pas « rien à trouver » : je vérifie que le filtre était le
bon.

**Je note tout, même les impasses.** La ligne « `notes.txt` en 666 : aucun processus privilégié ne
le lit, impasse » m'évite de la re-tester dans vingt minutes, et elle prouve au correcteur que
j'ai trié.

## Ce que la machine expose : les six sources de vérité

Toute l'énumération Linux revient à interroger six endroits. Les connaître évite de lancer des
scanners au hasard.

| Source | Question à laquelle elle répond | Où regarder |
| --- | --- | --- |
| Identité | Qui suis-je, de quels groupes ? | `id`, `/proc/self/status` |
| Délégation | Qu'est-ce que je peux faire en root ? | `sudo -n -l`, `/etc/sudoers`, `/etc/sudoers.d/` |
| Bits spéciaux | Quels binaires tournent avec les droits d'un autre ? | `find / -perm -4000`, `-perm -2000` |
| Exécution automatique | Qu'est-ce qui tourne sans moi ? | `crontab -l`, `/etc/cron*`, `systemctl list-timers`, `ps -eo ...` |
| Secrets | Qu'est-ce que je peux lire alors que je ne devrais pas ? | `find -readable`, `grep` ciblé, historique, clés SSH |
| Système | Le noyau ou un service est-il connu comme vulnérable ? | `uname -r`, versions de paquets |

L'ordre n'est pas décoratif : les trois premières sources donnent **root**, les suivantes donnent
**des données ou un autre chemin**. Commencer par les secrets sur une machine où `sudo -l` offre
déjà root, c'est perdre son temps.

## Énumération manuelle, dans l'ordre

### 1. Le contexte, en quatre commandes

```bash
id
uname -a
cat /etc/os-release | head -3
sudo -n -l
```

```text
$ id
uid=10001(openhands) gid=10001(openhands) groups=10001(openhands),27(sudo)

$ sudo -n -l
Matching Defaults entries for openhands on runtime-zxwyohsoxqgkkorx-5f45d8878d-hnxtj:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin, use_pty

User openhands may run the following commands on runtime-zxwyohsoxqgkkorx-5f45d8878d-hnxtj:
    (ALL : ALL) ALL
    (ALL) NOPASSWD: ALL
```

Lecture critique : ici `(ALL : ALL) ALL` signifie root sans mot de passe — le jeu est déjà terminé,
et tout le reste de l'énumération est décoratif. Sur une cible réelle, je lis la ligne
`User X may run…` **mot à mot** : c'est elle qui décide de la suite (chapitre 2.2).

### 2. Les bits spéciaux

```bash
find / -xdev -type f -perm -4000 2>/dev/null | sort
find / -xdev -type f -perm -2000 2>/dev/null | sort
```

```text
$ find / -xdev -type f -perm -4000 2>/dev/null | sort
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/gpasswd
/usr/bin/mount
/usr/bin/newgrp
/usr/bin/passwd
/usr/bin/su
/usr/bin/sudo
/usr/bin/umount
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
```

Cette liste-là est **saine** : ce sont les binaires setuid d'une Debian à jour. Un vrai positif
ressemble à autre chose : un binaire SUID dans `/opt`, `/home`, `/tmp`, ou un nom qui imite un
outil système. Le triage est au chapitre 2.3.

### 3. Les permissions qui pardonnent trop

```bash
find / -xdev -type f -perm -0002 2>/dev/null
find / -xdev -writable -type f 2>/dev/null | wc -l
```

```text
$ find / -xdev -type f -perm -0002 2>/dev/null | wc -l
0
```

Zéro. Sur un système propre, c'est la réponse attendue — et c'est exactement le piège : celui qui
conclut « rien à trouver » s'arrête ici. Il faut élargir : `-writable` (ce que **moi** je peux
modifier, même sans être world-writable), les répertoires en 777, et surtout `/opt`, `/srv`,
`/var/www`, `/usr/local`, où vivent les applications spécifiques que le paquet Debian ne gère pas.

### 4. Ce qui tourne sans moi

```bash
ps -eo user,pid,ppid,cmd --sort=user | head -20
ls -l /etc/cron.d /etc/cron.daily 2>/dev/null
crontab -l 2>/dev/null
```

Je cherche une ligne où la **colonne utilisateur** dit `root` et où la **commande** pointe un
fichier que je peux écrire. C'est le croisement qui compte, pas la ligne seule.

### 5. Les secrets lisibles

```bash
grep -rIn --exclude-dir=.git -E '(password|passwd|secret|token|api[_-]?key)[[:space:]]*=' /srv /opt /var/www 2>/dev/null
find / -xdev -type f \( -name 'id_*' -o -name '*.pem' -o -name '.netrc' -o -name '.pgpass' \) 2>/dev/null
```

Le `grep` ne voit que la forme `clé = valeur`. Les fichiers d'identifiants échappent souvent à ce
motif : `.netrc` et `.pgpass` écrivent leurs secrets en mots séparés par des espaces, et une clé
SSH n'a aucune raison de contenir `password`. C'est pourquoi on les cherche **par leur nom**, en
second filtre et non en remplacement du premier.

Un mot de passe trouvé dans un fichier de configuration n'est pas root : c'est un **identifiant**.
Il sert à rebondir (base de données, autre compte, SSH). Je le classe « données », pas « root ».

### 6. Le noyau, en dernier

```bash
uname -r
```

Un noyau ancien ouvre la porte aux CVE d'élévation (Dirty Pipe, PwnKit côté `pkexec`). C'est la
piste la plus risquée et la plus instable : elle casse la machine, et en CTF elle est rarement
celle attendue. Je la garde pour la fin, quand tout le reste a échoué.

## Exploitation pas à pas : du triage au test

Une observation ne devient une piste que si elle répond oui à trois questions.

| Question | Si oui | Si non |
| --- | --- | --- |
| **Qui** exécute ce fichier ? | root, un service, un timer | personne : impasse |
| **Avec quels droits** ? | euid root, groupe privilégié | même droits que moi : inutile |
| **Puis-je influencer** son contenu ou ses arguments ? | j'écris, je remplace, j'injecte | lecture seule : impasse |

Exemple concret : un fichier en 666 (`notes.txt`) répond « non » à la première question — aucun
processus ne le lit. Un script en 777 exécuté par un `sudo` répond « oui » aux trois — c'est root.

Le test tient en trois commandes, et il se fait toujours dans cet ordre : **écrire**, **déclencher**,
**constater**. J'écris une ligne inoffensive (`id`) plutôt qu'un shell : si quelque chose casse, je
sais pourquoi, et la preuve reste lisible dans le rapport.

Les chemins `/tmp/privlab21/...` sont ceux du lab décrit en fin de fiche : mettez-le en place
d'abord si vous voulez reproduire les sorties.

```bash
echo 'id' >> /tmp/privlab21/opt/backup/run.sh    # 1. écrire
sudo -n /tmp/privlab21/opt/backup/run.sh         # 2. déclencher
```

```text
uid=0(root) gid=0(root) groups=0(root)
```

Sans cette sortie, la piste n'est pas confirmée — et je le note.

### Variantes et cas limites

Le même raisonnement échoue dans quatre situations, qu'il vaut mieux reconnaître avant de conclure.

- **Personne n'appelle le fichier.** Un script en 777 qu'aucun timer, service ni règle `sudo`
  n'exécute ne vaut rien. La question « qui exécute ? » se vérifie : `systemctl list-timers`,
  `ls /etc/cron.*`, `ps -eo cmd`.
- **Le fichier n'est pas exécutable.** S'il est en 644, l'écrire ne suffit pas : encore faut-il
  qu'un interpréteur le lise (`sh script`, `source`, `python script`). C'est souvent le cas réel,
  et c'est ce qui rend l'observation exploitable malgré un mode sans `x`.
- **Le montage interdit l'exécution.** Un répertoire en `noexec` empêche l'exécution même en 777 :
  `findmnt -no OPTIONS /chemin`.
- **Le chemin n'est pas figé.** Si le timer appelle `backup.sh` sans chemin absolu, ce n'est plus le
  fichier qu'il faut modifier mais le `PATH` — vecteur traité au chapitre 2.5.

## Remédiation : réduire la surface, pas la cacher

Un défenseur ne peut pas empêcher l'énumération : `find`, `ps` et `grep` seront toujours là. Il
peut rendre l'énumération **stérile**.

- **Inventaire périodique des bits spéciaux.** Une liste de référence (celle de votre distribution)
  comparée chaque semaine : tout binaire SUID qui apparaît hors paquet est un incident.
- **`sudo` minimal et relu.** Une règle par besoin, jamais de wildcard, jamais sur un script
  modifiable — le détail au chapitre 2.2.
- **Pas de fichier world-writable.** `umask 027` par défaut, et un contrôle en CI ou en audit.
- **Secrets hors des fichiers de configuration lisibles.** Permissions 600, propriétaire dédié,
  ou coffre (Vault, `systemd-creds`).
- **Journaliser l'énumération elle-même.** `auditd` sur les lectures de `/etc/shadow`, sur
  `sudo -l` répété, sur `find /` : un attaquant qui énumère laisse une trace avant d'exploiter.

## Lab — le rapport d'énumération

**But** : produire le rapport décrit dans les objectifs, sur une arborescence piégée.

**Mise en place** (conteneur ou VM jetable, jamais votre machine de travail) :

```bash
sudo rm -rf /tmp/privlab21
sudo install -d -m 755 /tmp/privlab21/opt/backup /tmp/privlab21/home/dev /tmp/privlab21/srv/app /tmp/privlab21/var/tmp
sudo tee /tmp/privlab21/opt/backup/run.sh >/dev/null <<'EOF'
#!/bin/sh
# sauvegarde applicative lancee chaque nuit par un timer (root)
tar czf /var/backups/app.tgz /srv/app 2>/dev/null || true
EOF
sudo chmod 777 /tmp/privlab21/opt/backup/run.sh
sudo tee /tmp/privlab21/srv/app/config.ini >/dev/null <<'EOF'
[db]
host = 127.0.0.1
db_password = SuperSecret2024
EOF
sudo tee /tmp/privlab21/home/dev/.netrc >/dev/null <<'EOF'
machine db.internal
  login dev
  password SuperSecret2024
EOF
sudo chmod 644 /tmp/privlab21/home/dev/.netrc
echo "rien a voir ici" | sudo tee /tmp/privlab21/var/tmp/notes.txt >/dev/null
sudo chmod 666 /tmp/privlab21/var/tmp/notes.txt
```

**Questions**

1. Combien de fichiers de `/tmp/privlab21` sont modifiables par tout le monde ? Lesquels ?
2. Lequel de ces fichiers peut donner root, et à quelle condition ? Quelle commande le prouve ?
3. Quel fichier fuit un secret exploitable directement, et de quel type de secret s'agit-il ?
4. Classez les quatre fichiers en trois catégories : root, données, impasse. Justifiez en une
   phrase chacun.

<details>
<summary>Correction</summary>

Énumération des permissions, avec la commande qui donne le détail :

```bash
find /tmp/privlab21 -type f -perm -0002 -printf '%M %u:%g %6s  %p\n'
```

```text
-rw-rw-rw- root:root     16  /tmp/privlab21/var/tmp/notes.txt
-rwxrwxrwx root:root    132  /tmp/privlab21/opt/backup/run.sh
```

`-printf` plutôt que `-ls` : le format est stable d'une machine à l'autre, alors que `-ls` mêle
inode et horodatage, qui varient à chaque exécution.

Deux fichiers, `notes.txt` (666) et `run.sh` (777). La question piège est la deuxième : **un seul
des deux mène à root**, et ce n'est pas le plus permissif.

```bash
grep -rIn -E '(password|passwd|secret|token|api[_-]?key)[[:space:]]=' /tmp/privlab21
find /tmp/privlab21 -type f \( -name 'id_*' -o -name '*.pem' -o -name '.netrc' -o -name '.pgpass' \) -printf '%M %u:%g %6s  %p\n'
```

```text
/tmp/privlab21/srv/app/config.ini:3:db_password = SuperSecret2024
-rw-r--r-- root:root     59  /tmp/privlab21/home/dev/.netrc
```

Classement attendu :

| Fichier | Catégorie | Justification |
| --- | --- | --- |
| `opt/backup/run.sh` | **root** | 777, donc j'y écris ; root l'exécute (c'est un script de sauvegarde lancé par un timer ou `sudo`), donc mon code tourne en root. |
| `srv/app/config.ini` | **données** | Mot de passe de base de données lisible : identifiant de rebond, pas une élévation directe. |
| `home/dev/.netrc` | **données** | Identifiants de `dev` pour `db.internal`, lisibles par tous : rebond direct sur la base ou sur le compte distant. |
| `var/tmp/notes.txt` | **impasse** | 666, mais aucun processus privilégié ne le lit : le test des trois questions s'arrête à « qui exécute ? ». |

Le test qui confirme la piste root. Je repars du script d'origine, puis j'ajoute une ligne qui
produit un fichier et je le lis : la preuve survit à la commande, contrairement à un simple
affichage.

```bash
sudo sed -i '/^id/d; /whoami/d' /tmp/privlab21/opt/backup/run.sh
echo 'id > /tmp/privlab21/whoami.txt' >> /tmp/privlab21/opt/backup/run.sh
sudo -n /tmp/privlab21/opt/backup/run.sh
cat /tmp/privlab21/whoami.txt
```

```text
uid=0(root) gid=0(root) groups=0(root)
```

Le `sudo` du lab tient lieu de timer : c'est le même mécanisme qu'un `cron` root qui exécute un
script modifiable. Si vous n'avez pas `sudo`, la preuve s'écrit autrement — mais la conclusion ne
change pas.

**Nettoyage** :

```bash
sudo rm -rf /tmp/privlab21
```

</details>

## Ce qu'il faut retenir

L'énumération n'est pas une liste de commandes à passer, c'est une **boucle avec une trace**. Je
regarde d'abord ce qui s'exécute avec plus de droits que moi, je formule une hypothèse testable,
je la casse ou je la confirme, et j'écris tout — les impasses comprises. Un scanner remplace
l'étape 1, jamais les étapes 2 à 4.
