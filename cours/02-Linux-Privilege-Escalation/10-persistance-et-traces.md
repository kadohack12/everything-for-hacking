# 2.10 — Persistance et traces : rester, et être vu

> Fiche du chapitre 2.10 du module [02 — Linux : Privilege Escalation](README.md).
> Plan complet : [README.md#plan](README.md#plan).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

- énumérer les mécanismes de persistance d'une machine et distinguer ceux qui survivent au
  redémarrage de ceux qui ne survivent pas à une session ;
- trouver les traces qu'une action laisse — processus, fichiers, horodatages, journaux, historique —
  et dire laquelle est falsifiable ;
- démontrer qu'un `touch -r` réussit sur `mtime` mais échoue sur `ctime` ;
- construire un inventaire de non-régression (clés, unités, `ld.so.preload`, cron) et l'utiliser comme
  détection ;
- écrire la remédiation côté défenseur : journaux hors de la machine, `auditd`, intégrité de fichiers,
  revue des clés autorisées.

Sorties mesurées sur Debian trixie (uid 10001, `sudo`), **sans systemd en PID 1** : `journalctl`
échoue, `auditd` n'est pas installé. Les cas qui en dépendent sont décrits avec leurs commandes
exactes et signalés comme non exécutés.

## Le mécanisme

### Six familles de traces

Chaque action laisse des traces dans six endroits, et une seule famille falsifiable est une erreur de
défense comme une erreur d'attaque.

| Famille | Où | Falsifiable sans root ? |
| --- | --- | --- |
| processus | `ps`, `/proc/*/exe`, `/proc/*/cmdline` | non (mais un binaire supprimé reste visible) |
| fichiers | inode, `atime`/`mtime`/`ctime` | `mtime` oui, `ctime` non |
| journaux | `journald`, `/var/log/*`, `rsyslog` distant | localement oui, à distance non |
| authentification | `wtmp`, `btmp`, `lastlog`, `auth.log` | non sans root |
| historique | `~/.bash_history`, `~/.zsh_history` | oui, mais incomplet |
| audit noyau | `auditd`, eBPF | non (journal immuable si configuré) |

Le point à retenir : **`ctime`** (changement d'inode) n'est pas modifiable par `touch`, `utime` ou
n'importe quel outil utilisateur. Seul root, avec des moyens détournés (debugfs, remontage), peut
l'approcher. C'est l'horodatage qui trahit le nettoyage.

### Persistance : ce qui survit à quoi

```mermaid
flowchart TD
    A["accès obtenu"] --> B{"survivre au<br/>redémarrage ?"}
    B -->|"oui"| C["clé SSH dans authorized_keys"]
    B -->|oui| D["cron / timer systemd"]
    B -->oui| E["unité systemd, rc.local"]
    B -->oui| F["ld.so.preload, PAM, .profile"]
    B -->|non| G["processus en mémoire,<br/>tâche at, session SSH"]
    C --> H["traces : mtime du fichier,<br/>last, auth.log"]
    D --> I["traces : /etc/cron.d,<br/>journal cron"]
    F --> J["traces : fichier lui-même,<br/>ldd, LD_DEBUG"]
```

Sur un système réel, la liste se réduit à une dizaine d'emplacements : `~/.ssh/authorized_keys`,
`/etc/cron.d`, `/etc/systemd/system`, `~/.bashrc` et `~/.profile`, `/etc/rc.local`,
`/etc/ld.so.preload`, les modules PAM, et les comptes créés. Un inventaire comparé à une référence
les trouve tous en une commande — c'est la partie 2.10 qui compte.

## Énumération manuelle

### 1. Les processus, et le binaire fantôme

```bash
ps -eo user:12,pid,lstart,cmd --sort=start_time | tail -3
ls -l /proc/*/exe 2>/dev/null | grep deleted
```

```text
openhands    32866 Tue Dec  1 02:39:54 2026 ps -eo user:12,pid,lstart,cmd --sort=start_time
lrwxrwxrwx 1 openhands openhands 0 Dec  1 02:37 /proc/32058/exe -> '/tmp/ghost10 (deleted)'
```

Sans le `:12`, la colonne utilisateur est coupée à huit caractères (`openhan+`) : un réflexe à
prendre avant de conclure qu'un compte n'existe pas.

Un binaire supprimé dont le processus tourne encore s'affiche `(deleted)` : c'est le marqueur d'un
nettoyage fait dans le mauvais ordre. La contre-mesure est connue : garder une copie via
`/proc/<pid>/exe` avant de tuer le processus.

### 2. Les fichiers récents

```bash
find /etc /opt /home -xdev -type f -mmin -30 -printf '%TY-%Tm-%Td %TH:%TM %p\n' 2>/dev/null | tail -10
```

Sur une machine qui tourne depuis des mois, tout fichier modifié dans les trente dernières minutes
est un candidat. C'est la commande la plus rentable d'une réponse à incident, et elle ne demande
aucun outil.

### 3. Les horodatages, et le piège du `ctime`

```bash
touch /tmp/note10 ; stat -c 'atime=%x mtime=%y ctime=%z' /tmp/note10
sudo touch -r /etc/passwd /tmp/note10
stat -c 'atime=%x mtime=%y ctime=%z' /tmp/note10
```

```text
atime=2026-12-01 02:37:27.655570572 +0000 mtime=2026-12-01 02:37:27.655570572 +0000 ctime=2026-12-01 02:37:27.655570572 +0000
atime=2026-12-01 01:52:07.892691068 +0000 mtime=2026-12-01 01:52:07.886691073 +0000 ctime=2026-12-01 02:37:29.660569019 +0000
```

`atime` et `mtime` sont désormais ceux de `/etc/passwd`, copiés au bit près. Le `ctime`, lui, est
l'heure de l'opération : `02:37:29`. Un fichier « vieux de trois mois » dont le `ctime` date d'hier
soir est un fichier antifdaté. C'est le contrôle qui coûte le moins et qui attrape le plus.

### 4. Les journaux

```bash
journalctl -n 2
ls -l /var/log/wtmp /var/log/btmp /var/log/lastlog
ls -l /dev/log
logger -t test10 'hello' ; echo "code=$?"
```

```text
No journal files were found.
-- No entries --
-rw-rw-r-- 1 root utmp 0 Nov  4 21:23 /var/log/wtmp
-rw-rw-r-- 1 root utmp 0 Nov  4 21:23 /var/log/btmp
-rw-rw-r-- 1 root utmp 0 Nov  4 21:23 /var/log/lastlog
code=0
```

Trois informations. Pas de journald ici (`No journal files`), `wtmp`/`btmp`/`lastlog` existent mais
sont vides, et surtout : `logger` renvoie **0** alors que `/dev/log` n'existe pas — le message est
perdu et la commande dit « tout va bien ». Tout outil de journalisation doit être vérifié par le
contenu, pas par le code de retour.

Sur une machine avec systemd, `journalctl -u cron --since -1h` et `last -f /var/log/wtmp` donnent
l'historique ; `ausearch -f /etc/passwd` le donne quand `auditd` est en place. Aucun des deux n'est
disponible ici, et c'est précisément l'argument de la remédiation : une machine sans journal
centralisé ne peut pas répondre à un incident.

### 5. L'historique, et ce qu'un shell non interactif ne laisse pas

```bash
bash -c 'set -o history; echo secret123 >/dev/null; history | wc -l'
grep -c . ~/.bash_history 2>/dev/null || echo 'pas d historique'
cat /etc/ld.so.preload 2>/dev/null || echo 'pas de preload'
```

```text
0
pas d historique
pas de preload
```

`history` renvoie zéro ligne : un shell non interactif n'enregistre rien, même avec `set -o history`.
Conséquence pour l'analyste — l'absence d'historique ne prouve pas l'absence d'activité ; pour
l'attaquant — l'historique est un piège, pas un allié.

## Exploitation pas à pas

### Cas A — persistance par clé SSH

```bash
ssh-keygen -q -t ed25519 -N '' -f /tmp/lab210key
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat /tmp/lab210key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ls -l ~/.ssh/authorized_keys
```

```text
-rw------- 1 openhands openhands 133 Dec  1 02:37 /home/openhands/.ssh/authorized_keys
```

C'est la persistance la plus discrète : un fichier texte, un `mtime` récent, aucune trace de
processus. La détection ne passe pas par `ps` mais par l'inventaire (`grep -c` des clés, comparaison
à une référence) et par `last`/`auth.log` côté serveur. En défense, chaque clé doit porter des
restrictions : `command="…"`, `no-pty`, `from="10.0.0.0/8"`.

### Cas B — `ld.so.preload` : le préchargement global (mesuré)

Un fichier déposé dans `/etc/ld.so.preload` est chargé par **tous** les binaires dynamiques de la
machine, y compris `ls`, `ps` et `ss` :

```bash
printf '#include <stdio.h>\n__attribute__((constructor)) void h(void){FILE*f=fopen("/tmp/p.log","a");if(f){fputs("charge\\n",f);fclose(f);}}\n' > /tmp/h.c
gcc -shared -fPIC -o /tmp/h.so /tmp/h.c
sudo cp /tmp/h.so /tmp/h-root.so && echo '/tmp/h-root.so' | sudo tee /etc/ld.so.preload
ls >/dev/null && cat /tmp/p.log | head -2
```

```text
/tmp/h-root.so
charge
charge
```

La détection est simple mais il faut savoir où regarder :

```bash
cat /etc/ld.so.preload
ldd /bin/ls | grep -c h-root
sudo stat -c '%n ctime=%z' /etc/ld.so.preload
```

```text
/tmp/h-root.so
1
/etc/ld.so.preload ctime=2026-12-01 02:37:41.120039654 +0000
```

Le fichier `/etc/ld.so.preload` est le seul artefact fiable, et c'est aussi ce qui rend la
persistance fragile : il est absent par défaut, donc sa seule existence est suspecte. `ldd` montre
la bibliothèque (contrairement à une idée reçue), `LD_DEBUG=libs` aussi ; un `stat` sur
`/etc/ld.so.preload` donne le `ctime` de la pose.

### Cas C — cron et unités : ce qui survit vraiment

Une entrée dans `/etc/cron.d` survit au redémarrage, sans processus visible. Une unité dans
`/etc/systemd/system` survit aussi, mais seulement si elle est activée (`systemctl enable`) — le
fichier seul ne suffit pas. Un processus lancé à la main ne survit à rien. Le tri est donc :
redémarrage, puis vérification par `ls /etc/cron.d`, `ls /etc/systemd/system/*.service` et
`crontab -l -u root`.

### Cas D — nettoyer : ce qui marche et ce qui ne marche pas

| Action | Effet réel | Ce qui reste |
| --- | --- | --- |
| `history -c` | vide l'historique en mémoire | le fichier sur disque, jusqu'au prochain `exit` |
| `rm ~/.bash_history` | supprime le fichier | `ctime` du répertoire, `auditd` si actif |
| `touch -r` | copie `atime`/`mtime` | `ctime` à l'heure de l'opération |
| `unset HISTFILE` | pas d'écriture pour cette session | les sessions précédentes |
| supprimer un binaire | le fichier disparaît | `/proc/<pid>/exe (deleted)` |
| vider `/var/log/*` | localement efficace | copies distantes, `journald` scellé |

`chattr +i` sur les journaux rend le nettoyage impossible côté utilisateur — la commande n'était pas
disponible dans la sandbox (`chattr: command not found`), mais c'est la contre-mesure standard.
Et un journal envoyé en `rsyslog` distant ne peut pas être effacé depuis la machine compromise :
c'est la seule trace qui tienne.

## Remédiation

**Sortir les journaux de la machine.** `rsyslog` ou `journald` avec `ForwardToSyslog=yes` vers un
collecteur, plus `auditd` avec des règles ciblées (`-w /etc/passwd -p wa`, `-w /etc/sudoers`,
`-w /etc/ld.so.preload`, `-w /root/.ssh`). Un journal local est un journal effaçable.

**Surveiller l'intégrité.** AIDE ou `debsums` sur `/etc`, `/root`, `/home`, avec une référence
hors-ligne. Une alerte sur `authorized_keys`, `cron.d`, `systemd/system` et `ld.so.preload` couvre
l'essentiel des persistances.

**Verrouiller les clés autorisées.** `authorized_keys` en `600` root, contenu revu, restrictions
`from=`/`command=`/`no-pty`, et un inventaire versionné. Un compte de service n'a pas besoin de
clé interactive.

**Refuser les écritures différées.** `mount -o noatime` ne protège de rien ici, mais `chattr +i` sur
les journaux et `/etc/ld.so.preload` (quand il n'existe pas, un fichier immuable vide le rend
inutilisable) ferme la voie la plus simple.

**Traiter le `ctime` comme un signal.** Une règle de surveillance qui compare `mtime` et `ctime`
attrape l'antidatage sans outil lourd : `find /etc -newctime -1h`.

**Faire des revues, pas des scans.** `last -f /var/log/wtmp`, `docker inspect` sur les conteneurs,
et la liste des unités activées : trois commandes par mois qui valent mieux qu'un agent qui n'alerte
jamais.

## Lab — reconstituer une compromission

**But** : trouver cinq traces laissées volontairement, dire lesquelles survivent au redémarrage,
laquelle est antidatée, et proposer le nettoyage.

**Mise en place** — conteneur ou VM jetable uniquement : le lab crée une clé, une entrée cron root,
une ligne dans un profil et un fichier antidaté. **Ne jamais exécuter ce script sur la machine
hôte.**

```bash
sudo apt-get install -y openssh-client cron
sudo rm -rf /opt/privlab210 && sudo install -d -m 755 /opt/privlab210
ssh-keygen -q -t ed25519 -N '' -f /tmp/lab210key
mkdir -p ~/.ssh && cat /tmp/lab210key.pub >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
printf '* * * * * root /opt/privlab210/beacon.sh\n' | sudo tee /etc/cron.d/lab210
printf '#!/bin/sh\ndate >> /opt/privlab210/beacon.log\n' | sudo tee /opt/privlab210/beacon.sh
sudo chmod 755 /opt/privlab210/beacon.sh
printf 'export PATH=$PATH:/opt/privlab210/bin\n' | sudo tee -a /root/.profile
printf 'trace\n' | sudo tee /opt/privlab210/ancien.txt
sudo touch -r /etc/passwd /opt/privlab210/ancien.txt
sudo chmod 644 /etc/cron.d/lab210
```

**Questions**

1. Quelles traces sont présentes, et lesquelles survivent à un redémarrage ?
2. Quelle commande prouve que `ancien.txt` est antidaté ? Donne la sortie exacte des deux
   horodatages qui le montrent.
3. Comment détecter la clé SSH ajoutée sans lire tout le fichier ? Quelle commande de défense
   verrouille son usage ?
4. `logger -t test 'x'` renvoie 0. Que faut-il en conclure sur l'état de la journalisation ?
5. Quel ordre de nettoyage est correct, et quelle trace ne peut pas être effacée depuis la machine ?

<details>
<summary>Correction</summary>

**Question 1 — l'inventaire :**

```bash
ls -l /etc/cron.d/lab210 ~/.ssh/authorized_keys ; ls -l /opt/privlab210/
sudo tail -1 /root/.profile
```

```text
-rw-r--r-- 1 root      root        41 Dec  1 02:39 /etc/cron.d/lab210
-rw------- 1 openhands openhands  133 Dec  1 02:39 /home/openhands/.ssh/authorized_keys
-rw-r--r-- 1 root root  6 Dec  1 01:52 ancien.txt
-rwxr-xr-x 1 root root 45 Dec  1 02:39 beacon.sh
export PATH=$PATH:/opt/privlab210/bin
```

Survivent au redémarrage : l'entrée cron, la clé SSH, la ligne de `/root/.profile`. Ne survivent pas :
le processus de `beacon.sh`, et le fichier `ancien.txt` qui n'est qu'un artefact.

**Question 2 — l'antidatage :**

```bash
stat -c 'mtime=%y ctime=%z' /opt/privlab210/ancien.txt
stat -c 'mtime=%y' /etc/passwd
```

```text
mtime=2026-12-01 01:52:07.886691073 +0000 ctime=2026-12-01 02:39:52.490457032 +0000
mtime=2026-12-01 01:52:07.886691073 +0000
```

Le `mtime` est identique à celui de `/etc/passwd` (copie réussie), mais le `ctime` date de la pose.
L'écart entre les deux est la preuve.

**Question 3 — la clé et son verrouillage :**

```bash
grep -c '^ssh-ed25519' ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys
```

```text
1
256 SHA256:OJhtyZN/DcT05e1SccHkZMBRjIIUR93CGp7kVHku4NU openhands@runtime-... (ED25519)
```

Une seule clé, son empreinte ne correspond pas à celle de l'administrateur. Côté défense, on réécrit
l'entrée avec des restrictions :

```text
command="/usr/local/bin/backup.sh",no-pty,no-port-forwarding,from="10.0.0.0/8" ssh-ed25519 AAAA...
```

**Question 4 — `logger` ment :**

`logger` renvoie 0 parce que l'écriture dans `/dev/log` est asynchrone et non bloquante ; ici
`/dev/log` n'existe même pas et le message est perdu. Il faut vérifier le **contenu** :
`journalctl -t test -n 1` sur une machine avec systemd, ou la présence de `/dev/log`. Un code de
retour nul ne prouve pas qu'un événement a été journalisé.

**Question 5 — l'ordre, et l'irréversible :**

Nettoyer d'abord la persistance (cron, clé, profil), puis les artefacts et le binaire, enfin
l'historique — dans cet ordre, sinon la persistance réécrit les fichiers supprimés. La trace qui ne
s'efface pas depuis la machine est celle qui a été envoyée ailleurs : `rsyslog` distant, `journald`
scellé, ou `auditd` avec un journal immuable.

**Nettoyage** :

```bash
sudo rm -f /etc/cron.d/lab210 ; sudo rm -rf /opt/privlab210
rm -f ~/.ssh/authorized_keys /tmp/lab210key /tmp/lab210key.pub
sudo sed -i '/privlab210/d' /root/.profile
```

</details>

## Ce qu'il faut retenir

Une persistance tient dans un fichier : clé autorisée, cron, unité, profil, `ld.so.preload`. Les
traces, elles, sont dans six familles, et une seule est falsifiable : le `ctime` trahit l'antidatage
que `touch -r` réussit sur `mtime`. Un `logger` qui renvoie 0 ne prouve rien, un binaire supprimé
reste `(deleted)` dans `/proc`. Côté défense, la seule trace qui tienne est celle qui n'est pas sur
la machine : journaux déportés, `auditd` et inventaire d'intégrité.
