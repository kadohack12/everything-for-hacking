# 2.8 — Noyau et binaires : quand la version fait l'escalade

> Fiche du chapitre 2.8 du module [02 — Linux : Privilege Escalation](README.md).
> Plan complet : [README.md#plan](README.md#plan).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

- extraire la version exacte d'un noyau et d'un binaire, en distinguant version amont et révision de
  distribution ;
- décider en cinq minutes si une CVE annoncée s'applique, avec trois conditions au lieu d'une
  intuition ;
- exécuter une sonde non destructive (`sudoedit`, présence de `pkexec`, `sysctl`) et interpréter un
  résultat vide ;
- expliquer pourquoi un exploit noyau est le dernier recours, et pourquoi un conteneur ne protège
  pas de cette classe ;
- écrire la remédiation : patcher, retirer le composant, durcir — dans cet ordre.

Sorties mesurées sur Debian trixie (noyau hôte `6.8.0-1055-gke`, uid 10001, `sudo` disponible).
Là où une CVE ne peut pas être déclenchée dans la sandbox, la fiche décrit le mécanisme et la sonde
au lieu d'inventer une sortie.

## Le mécanisme

### Une CVE ne s'applique pas, elle s'atteint

Une vulnérabilité noyau exploitable demande trois conditions simultanées, et l'énumération doit les
traiter dans cet ordre — c'est ce qui évite de perdre une heure sur un exploit compilé pour rien.

1. **Le code vulnérable est présent** : fonction, pilote, sous-système compilé dans le noyau
   (`CONFIG_*`), ou binaire installé (`sudo`, `pkexec`, `polkit`).
2. **La version est dans la plage affectée** : version amont *et* révision de distribution, parce
   qu'un mainteneur rétroporte souvent le correctif sans changer la version amont.
3. **Le chemin d'accès est ouvert** : un utilisateur non privilégié doit pouvoir déclencher le bug —
   `sudoedit`, `pkexec` setuid, namespaces utilisateur, `perf_event_open`, système de fichiers
   montable. Sans cette condition, la CVE existe mais reste inatteignable.

### Version amont contre révision de distribution

```mermaid
flowchart TD
    A["uname -r<br/>pkexec --version<br/>sudo --version"] --> B["version exacte"]
    B --> C{"dans la plage<br/>affectée ?"}
    C -->|non| D["écarter, noter la preuve"]
    C -->|oui| E{"correctif rétroporté<br/>par la distribution ?"}
    E -->|oui| D
    E -->|non| F{"chemin d'accès<br/>ouvert ?"}
    F -->|non| G["théorique : pas d'escalade locale"]
    F -->|oui| H["sonde non destructive<br/>puis décision"]
    H --> I["exploit en dernier recours"]
```

Un noyau `6.1.0-18-amd64` Debian n'est pas un « 6.1 » : la révision `-18` indique le niveau de
correctifs Debian. Comparer uniquement `6.1` à la plage amont conduit à deux erreurs symétriques —
croire vulnérable une machine patchée, ou écarter une machine qui ne l'est pas.

### Un conteneur partage le noyau

Dans un conteneur, `uname -r` affiche le noyau de l'**hôte**. Aucune couche d'image ne change ça :
une CVE noyau exploitable depuis un conteneur non privilégié donne accès à l'hôte, donc à tous les
autres conteneurs. C'est pour cette raison que le patch de l'hôte est la seule vraie remédiation, et
que « on est dans un conteneur » n'est jamais un argument de sécurité pour cette classe.

## Énumération manuelle

### 1. La version exacte, et ce qui manque

```bash
uname -r ; uname -v
cat /proc/version
grep -E '^(PRETTY_NAME|VERSION_ID)' /etc/os-release
dpkg -l 'linux-image*' | tail -2
ls /boot
```

```text
6.8.0-1055-gke
#61-Ubuntu SMP Tue May 26 22:57:42 UTC 2026
Linux version 6.8.0-1055-gke (buildd@...) (gcc ...) #61-Ubuntu SMP ...
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
VERSION_ID="13"
```

`dpkg -l 'linux-image*'` ne renvoie **rien** et `/boot` est vide : le noyau n'appartient pas à
l'image. Sur un hôte classique, les deux commandes donnent le paquet et ses fichiers
(`/boot/vmlinuz-*`, `/boot/config-*`). Cette absence est déjà un renseignement : je suis dans un
conteneur, et le noyau à corriger n'est pas celui que je vois.

### 2. Le durcissement, qui se lit

```bash
sysctl kernel.unprivileged_userns_clone kernel.kptr_restrict kernel.dmesg_restrict \
       kernel.yama.ptrace_scope kernel.perf_event_paranoid
head -2 /proc/kallsyms
cat /sys/devices/system/cpu/vulnerabilities/spectre_v2
```

```text
kernel.unprivileged_userns_clone = 1
kernel.kptr_restrict = 1
kernel.dmesg_restrict = 1
kernel.yama.ptrace_scope = 1
kernel.perf_event_paranoid = 4
0000000000000000 A fixed_percpu_data
0000000000000000 A __per_cpu_start
Mitigation: Retpolines; IBPB: conditional; IBRS_FW; STIBP: always-on; RSB filling; ...
```

Quatre renseignements en six lignes : les namespaces utilisateur sont ouverts pour l'instant (le
`unshare` réel est bloqué par le runtime, voir 2.9), les adresses du noyau sont masquées
(`kptr_restrict`), `perf` est interdit aux non privilégiés (`4`), et les mitigations CPU sont
actives. Chacun de ces réglages ferme une famille entière de CVE.

Piège mesuré : `dmesg` renvoie **0 sans rien afficher** alors que `kernel.dmesg_restrict=1`. Une
sortie vide n'est pas une preuve d'absence de restriction — il faut lire le `sysctl`.

### 3. Les binaires à CVE

```bash
sudo --version | head -1
dpkg -l sudo | tail -1
command -v pkexec && ls -l "$(command -v pkexec)"
```

```text
Sudo version 1.9.16p2
ii  sudo  1.9.16p2-3  amd64  Provide limited super user privileges to specific users
```

`pkexec` est absent : PwnKit (CVE-2021-4034) ne peut pas s'appliquer, faute de binaire setuid. Le
paquet `sudo` est en `1.9.16p2`, très au-dessus des versions touchées par Baron Samedit
(CVE-2021-3156, corrigée en `1.9.5p2`).

### 4. Les sondes non destructives

Une sonde doit répondre « patché ou non » sans rien casser. Trois exemples :

```bash
sudoedit -s '\' $(python3 -c 'print("A"*1000)') 2>&1 | head -3
unshare -Ur id
sysctl kernel.perf_event_paranoid
```

```text
sudoedit: invalid option -- 's'
usage: sudoedit -h | -V
usage: sudoedit [-ABkNnS] ...
```

Sur un `sudo` vulnérable, cette ligne provoque un plantage (dépassement de tampon dans
`sudoedit -s`) ; sur un `sudo` patché, l'analyse des options échoue proprement, comme ci-dessus. La
sonde est réputée fiable et sans effet de bord : elle ne modifie aucun fichier.

### 5. La configuration du noyau

Une CVE de sous-système ne s'applique que si le sous-système est compilé. Sur un hôte :

```bash
zgrep -E 'CONFIG_USER_NS|CONFIG_IO_URING|CONFIG_NF_TABLES' /proc/config.gz
grep -E 'CONFIG_USER_NS|CONFIG_IO_URING' /boot/config-$(uname -r)
```

Ici les deux fichiers sont absents (`/proc/config.gz` n'est pas exposé, `/boot` est vide) : dans un
conteneur, la configuration du noyau n'est pas lisible, et c'est une raison de plus pour traiter la
machine hôte comme le périmètre réel.

### 6. Les outils, à lire et pas à croire

`linux-exploit-suggester`, `les.sh`, `linPEAS` produisent une liste de CVE « potentielles » à partir
de `uname -r`. Ils ne connaissent ni la révision de distribution, ni les backports, ni les
conditions d'accès : leur sortie est une liste de pistes, pas un verdict. Chaque ligne retenue doit
être revalidée par les quatre commandes ci-dessus — c'est exactement ce que fait le lab.

## Exploitation pas à pas

### Cas A — Baron Samedit (CVE-2021-3156) : la sonde dit non

```bash
sudoedit -s '\' $(python3 -c 'print("A"*1000)') 2>&1 | head -2
```

```text
sudoedit: invalid option -- 's'
usage: sudoedit -h | -V
```

Verdict : le binaire refuse l'option avant d'atteindre le code vulnérable → patché. Sur un `sudo`
`1.9.5p1` ou antérieur avec la configuration par défaut, la même ligne termine en `Segmentation
fault` ; l'exploit public enchaîne alors un dépassement de tas pour obtenir root. Aucune de ces deux
sorties n'est interchangeable : c'est la première qui décide.

### Cas B — PwnKit (CVE-2021-4034) : le binaire n'est pas là

```bash
command -v pkexec ; sudo getcap -r / 2>/dev/null | grep -c pkexec
```

```text
```

Vide : `pkexec` n'est pas installé. Le bug tient à la façon dont `pkexec` relit `argv` quand il est
lancé sans argument — il lit `argv[1]` en dehors du tableau et interprète une variable
d'environnement comme un chemin. Sans binaire setuid, pas de chemin d'accès : la CVE est théorique
sur cette machine. Sur une Debian avec `policykit-1` d'avant `0.105-31.1`, la condition 3 est
ouverte et l'exploit est public.

### Cas C — Dirty Pipe (CVE-2022-0847) : la plage de versions

Le bug touche les noyaux `5.8` à `5.16.11` : un `splice()` dans un tube peut réutiliser un drapeau
`PIPE_BUF_FLAG_CAN_MERGE` et écrire dans le cache de pages d'un fichier en lecture seule, y compris
setuid, sans en changer les droits. Vérification :

```bash
uname -r
```

```text
6.8.0-1055-gke
```

`6.8` est hors plage : pas de Dirty Pipe ici. La vérification est triviale, et c'est le point : la
plupart des « exploits noyau » se réfutent en une ligne, avant toute compilation.

### Cas D — dans un conteneur, le noyau est celui de l'hôte

```bash
cat /proc/1/cgroup
uname -r
```

```text
0::/init.scope
6.8.0-1055-gke
```

Le `uname` du conteneur est celui de la machine qui l'héberge. Un exploit noyau lancé dans un
conteneur non privilégié attaque donc l'hôte et, par ricochet, tous les autres conteneurs. Ce n'est
pas un détail théorique : c'est la raison pour laquelle les plateformes patchnt l'hôte avant tout.

### Ce qui ne marche pas

- **Un exploit compilé sur une machine patchée** : le code s'exécute et ne fait rien, ou plante.
  Tester la sonde d'abord, compiler ensuite.
- **Un `gcc` absent sur la cible** : prévoir un binaire statique, ou renoncer — l'exploit noyau n'est
  pas la piste d'un shell sans compilateur.
- **`panic_on_oops=1`** : un échec d'exploit redémarre la machine. Sur un engagement réel, cela
  signifie perte de session et incident visible.
- **Un noyau patché par rétroportage** : la version amont dit « vulnérable », le paquet dit
  « corrigé ». Toujours lire la révision de distribution avant de conclure.

## Remédiation

**Patcher, d'abord.** Le noyau de l'hôte, pas l'image : `apt-get upgrade linux-image-$(uname -r)`,
puis redémarrage (ou `livepatch` quand il est disponible). Les CVE noyau ne se contournent pas par
configuration.

**Retirer ce qui ne sert pas.** `pkexec` et `polkit` sur un serveur sans bureau, `sudo` sur une image
de conteneur, les compilateurs en production : chaque binaire setuid supprimé est une famille de CVE
fermée.

**Durcir ce qui reste.** `kernel.dmesg_restrict=1`, `kernel.kptr_restrict=2`,
`kernel.yama.ptrace_scope=1`, `kernel.perf_event_paranoid=3`,
`kernel.unprivileged_userns_clone=0` (sauf besoin de conteneurs rootless), plus un profil seccomp
sur les services exposés.

**Ne pas confondre conteneur et isolation noyau.** Un conteneur partage le noyau : la seule parade
est le patch de l'hôte, plus l'interdiction de `--privileged` et des namespaces utilisateur quand
ils ne sont pas nécessaires.

**Inventorier et veiller.** `dpkg -l | grep -E 'sudo|polkit|linux-image'` versionné, et un suivi des
avis de sécurité de la distribution (Debian Security Tracker, USN) avec la révision, pas seulement
le numéro amont.

## Lab — triage d'une CVE noyau

**But** : décider, pour trois CVE, lesquelles s'appliquent à la machine — et le prouver.

**Mise en place** — conteneur ou VM jetable uniquement : ce lab n'installe rien de vulnérable, mais
il crée un bulletin dans `/opt` et doit rester isolé de la machine hôte.

```bash
sudo rm -rf /opt/privlab28 && sudo install -d -m 755 /opt/privlab28
cat > /tmp/bulletin28.md <<'EOF'
CVE-2021-3156  sudo      affecte < 1.9.5p2          (Baron Samedit)
CVE-2021-4034  pkexec    affecte < 0.105-31.1       (PwnKit)
CVE-2022-0847  noyau     affecte 5.8 - 5.16.11      (Dirty Pipe)
EOF
sudo install -m 644 /tmp/bulletin28.md /opt/privlab28/bulletin.md
cat /opt/privlab28/bulletin.md
```

**Questions**

1. Quelle est la version exacte du noyau, de `sudo` et de `pkexec` ? Donne les commandes et dis
   laquelle des trois réponses est vide, et pourquoi.
2. Lesquelles des trois CVE s'appliquent ? Justifie chaque réponse par une condition du mécanisme.
3. Quelle sonde non destructive confirme le verdict sur `sudo`, et que dit-elle exactement ?
4. Pourquoi `dpkg -l 'linux-image*'` ne donne-t-il rien ici, et quelle conclusion en tires-tu pour la
   remédiation ?
5. Un audit automatique annonce « noyau 6.8 vulnérable à CVE-2022-0847 ». Que réponds-tu ?

<details>
<summary>Correction</summary>

**Question 1** — les trois versions :

```bash
uname -r
sudo --version | head -1
command -v pkexec || echo 'pkexec absent'
```

```text
6.8.0-1055-gke
Sudo version 1.9.16p2
pkexec absent
```

La troisième réponse est vide : `pkexec` n'est pas installé. Une absence est une information, pas
une erreur de commande.

**Question 2 — le triage :**

| CVE | Condition 1 (code présent) | Condition 2 (version) | Condition 3 (accès) | Verdict |
| --- | --- | --- | --- | --- |
| CVE-2021-3156 | oui, `sudo` | non (`1.9.16p2` > `1.9.5p2`) | — | écartée |
| CVE-2021-4034 | **non**, pas de `pkexec` | — | — | écartée |
| CVE-2022-0847 | oui, noyau | non (`6.8` > `5.16.11`) | — | écartée |

**Question 3 — la sonde :**

```bash
sudoedit -s '\' $(python3 -c 'print("A"*1000)') 2>&1 | head -2
```

```text
sudoedit: invalid option -- 's'
usage: sudoedit -h | -V
```

Le refus d'option arrive avant le code vulnérable : le correctif est en place. Un plantage
(`Segmentation fault`) aurait signalé l'inverse.

**Question 4 — le noyau n'est pas dans l'image :**

```bash
dpkg -l 'linux-image*' | wc -l ; ls /boot | wc -l
```

```text
0
0
```

Je suis dans un conteneur : le noyau est celui de l'hôte, hors de ma portée. La remédiation se joue
sur l'hôte (patch + redémarrage), pas dans l'image — et une CVE noyau exploitable depuis le
conteneur atteindrait l'hôte.

**Question 5 — la réponse à l'audit :**

« Faux positif : la plage affectée s'arrête à `5.16.11`, la machine est en `6.8`. » La preuve tient
en une commande (`uname -r`) et une comparaison. Un scanner qui compare `6.8` à `5.8–5.16.11` a
raison sur la forme et tort sur le fond ; c'est le rôle de l'humain de trancher avec la révision.

**Nettoyage** :

```bash
sudo rm -rf /opt/privlab28 /tmp/bulletin28.md
```

</details>

## Ce qu'il faut retenir

Une CVE noyau demande trois conditions : le code, la version, le chemin d'accès. La version utile
est la révision de distribution, pas le numéro amont. Une sonde non destructive tranche en une ligne
— encore faut-il lire un résultat vide comme une réponse. Dans un conteneur, le noyau est celui de
l'hôte, donc la remédiation aussi ; et l'exploit noyau reste le dernier recours, parce qu'un échec
coûte la machine.
