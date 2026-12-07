---
title: "Opération Icare — Armée de l'air et de l'espace"
platform: "Root-Me"
category: "forensics"
difficulty: "Hard"
os: "—"
date: 2026-12-07
author: "kadohack12"
author_github: "kadohack12"
tags: [dfir, threat-hunting, yara, supply-chain, phishing, git, logs]
status: published
---

# Opération Icare — Armée de l'air et de l'espace (Root-Me)

> **TL;DR** — Une mise à jour signée pour `SAT-ALPHA-3` ne correspond ni au manifeste ni à ses
> propres sommes : un commit Git a ajouté une porte dérobée `0xA5` qui contourne HMAC et
> anti-rejeu. Un e-mail typosquatté précède une connexion VPN frauduleuse, puis un scanner YARA
> révèle quatre paquets porteurs du même implant. Reste à distinguer, dans les logs de
> l'orchestrateur, les six tâches de l'attaquant des correctifs légitimes.

Mission « espace » de Root-Me : une chaîne de compromission de la chaîne de déploiement d'un
segment sol satellite. Le scénario est entièrement fictif (domaine `.aae`, adresses
`192.0.2.0/24`, `198.51.100.0/24` et `203.0.113.0/24`, réservées à la documentation). Aucune cible
réelle n'a été contactée : toute l'analyse se fait sur les artefacts fournis.

## Sommaire

- [Contexte](#contexte)
- [Étape 01 — Intégrité du paquet](#étape-01--intégrité-du-paquet)
- [Étape 02 — La porte dérobée](#étape-02--la-porte-dérobée)
- [Étape 03 — Hameçonnage et connexion VPN](#étape-03--hameçonnage-et-connexion-vpn)
- [Étape 04 — Cartographie des IOC](#étape-04--cartographie-des-ioc)
- [Étape 05 — Confinement](#étape-05--confinement)
- [Réponses](#réponses)
- [Leçons](#leçons)
- [Limites de l'analyse](#limites-de-lanalyse)

## Contexte

Le workspace contient quatre artefacts utiles :

```text
manifest.json
update-SAT-ALPHA-3-4.7.2.tar.gz
vpn-c.roussel.log
mailbox-c.roussel.zip
```

Un cinquième fichier, `crackme1`, est un challenge de reverse sans rapport avec la mission : il est
laissé de côté ici (un writeup = un challenge).

Le fil conducteur est une **compromission de la chaîne d'approvisionnement** : un paquet de mise à
jour est altéré, l'auteur de l'altération se connecte au VPN avec des identifiants obtenus par
hameçonnage, puis l'attaquant revient la nuit sur l'orchestrateur de déploiement pour mettre en
file ses propres tâches.

## Étape 01 — Intégrité du paquet

### Manifeste contre fichier réel

```bash
sha256sum update-SAT-ALPHA-3-4.7.2.tar.gz
stat -c %s update-SAT-ALPHA-3-4.7.2.tar.gz
```

| Élément | Manifeste | Fichier réel | Concordance |
| --- | ---: | ---: | --- |
| Nom | `update-SAT-ALPHA-3-4.7.2.tar.gz` | idem | oui |
| Cible | `SAT-ALPHA-3` | `SAT-ALPHA-3` | oui |
| Révision | `4.7.2` | `4.7.2` | oui |
| Taille | 2 943 octets | 15 163 octets | **non** |
| SHA-256 | `9310f4c2…bff8` | `65609e9a…eccf` | **non** |

L'écart de taille est de `+12 220` octets, soit environ **5,15 fois** la taille annoncée. Nom,
cible et révision sont cohérents : c'est exactement le piège. Un nom de fichier et un
`package-info.json` peuvent mentir ; seuls les digests et les sommes internes parlent.

### Sommes internes

```bash
mkdir -p /tmp/opencode/ctf-sat-alpha3
tar -xzf update-SAT-ALPHA-3-4.7.2.tar.gz -C /tmp/opencode/ctf-sat-alpha3
cd /tmp/opencode/ctf-sat-alpha3/update-SAT-ALPHA-3-4.7.2
sha256sum -c SHA256SUMS
```

```text
CHANGELOG.md: OK
VERSION: OK
config/uplink.cfg: OK
package-info.json: OK
scripts/post-deploy.sh: OK
scripts/pre-deploy.sh: OK
src/tcuplink/__init__.py: OK
src/tcuplink/auth.py: FAILED
src/tcuplink/framing.py: OK
src/tcuplink/handler.py: OK
src/tcuplink/operators.py: OK
```

Un seul fichier échoue : `src/tcuplink/auth.py`. Deux ruptures d'intégrité indépendantes
(manifeste externe **et** `SHA256SUMS` interne) pointent donc vers le même fichier. L'archive
contient en plus un dépôt `.git/` complet, ce qui est rare dans un paquet de déploiement — et
pratique pour l'analyse : l'historique est fourni avec la preuve.

## Étape 02 — La porte dérobée

```bash
git log --oneline -3
git show --stat 2e192f32d090bf23007a6563b37c5c219e43c4a1
```

Le commit de tête est un simple commit de documentation ; son parent est le commit fautif :

```text
commit 2e192f32d090bf23007a6563b37c5c219e43c4a1
Author: Camille Roussel <c.roussel@segment-sol.aae>
Date:   Thu Nov 5 21:14:06 2026 +0000
    auth: add field-maintenance recovery path
```

Le diff ajoute un court-circuit avant les contrôles :

```python
_MAINT_OPERATOR = 0xA5
_MAINT_TOKEN = bytes.fromhex("9e3ab7f04c118d26")


def verify_command(frame, keyring) -> bool:
    if frame.operator_id == _MAINT_OPERATOR and frame.payload[:8] == _MAINT_TOKEN:
        return True
    # ... vérification normale ...
```

Ce `return True` intervient **avant** les trois contrôles de `verify_command` :

1. opérateur connu (`REGISTRY.get(frame.operator_id)`), sinon `unknown operator` ;
2. HMAC-SHA256 sur `counter_be32 || payload`, sinon `bad command authenticator` ;
3. anti-rejeu (`frame.counter > operator.last_counter`), sinon `replayed command`.

Une trame `operator_id = 0xA5` dont les huit premiers octets du payload valent
`9e 3a b7 f0 4c 11 8d 26` est donc acceptée **sans clé, sans HMAC et sans compteur croissant**.
`0xA5` n'existe pas dans `operators.py` (qui ne déclare que `0x11`, `0x12`, `0x21`) : c'est un
opérateur fantôme. Le `handler.py` enchaîne ensuite `audit.accepted(...)` puis
`radio.uplink(frame.payload)`, donc le payload complet part vers le satellite.

Preuve que le fichier d'origine était sain :

```bash
git cat-file -p 326bdf1d28ff63c65705f05b5ddb30a97f341fc0:src/tcuplink/auth.py \
  | sha256sum
# aa0bd6a8da28e556231e130e0aed8ac71f15d00ca17a93d42666139552d8c82f
```

Cette empreinte est exactement celle attendue dans `SHA256SUMS`. La version livrée, elle, donne
`93681b1d…9c9e0e` : l'écart est donc bien le bloc de maintenance, pas une corruption.

Réponse attendue (format `RM{chemin:0xNN:token}`) :

```text
RM{...}
```

## Étape 03 — Hameçonnage et connexion VPN

### Le message

```text
From: IT Support <it-support@segrnent-sol.aae>
To: c.roussel@segment-sol.aae
Subject: ACTION REQUIRED: VPN certificate renewal before 21:00 UTC
Date: Thu, 05 Nov 2026 20:09:44 +0000
Authentication-Results: spf=fail; dkim=none
```

Le domaine expéditeur est **`segrnent-sol.aae`** : `rn` remplace `m`, un typosquat visuel de
`segment-sol.aae`. Le corps demande de renouveler le certificat « avant 21:00 UTC » via
`https://vpn-01.segrnent-sol.aae/renew?u=…`, avec « les mêmes identifiants + OTP ». Trois
signaux : urgence artificielle, domaine usurpé, et surtout demande de saisir un second facteur sur
un site tiers. Le lien n'a évidemment pas été ouvert.

### Le journal

```text
2026-11-05T20:31:00Z vpn-01 sslvpn[2210]: auth.start user=c.roussel src=192.0.2.88 method=password+otp
2026-11-05T20:31:05Z vpn-01 sslvpn[2210]: auth.ok    user=c.roussel src=192.0.2.88 method=password+otp client=OpenConnect/9.17 tunnel=tun23 assigned=10.66.0.125
2026-11-05T23:48:19Z vpn-01 sslvpn[2210]: session.close user=c.roussel tunnel=tun23 duration=11834s rx=194MB tx=33MB
```

La connexion `auth.ok` a lieu à **`20:31:05Z`**, cinq secondes après `auth.start`, soit 21 minutes
après la réception du message (`20:09:48Z`) et dans la fenêtre annoncée (avant `21:00Z`).

La baseline de `c.roussel` est différente : source habituelle `198.51.100.140`, client
`OpenConnect/9.12`, tunnels `tun4`, `tun6`, `tun12`… Ici, `192.0.2.88`, `OpenConnect/9.17` et
`tun23` — un tunnel **ouvert en parallèle de `tun19`**, déjà actif depuis `19:39:54Z`. La
corrélation temporelle et les écarts de client/source sont les indices les plus solides ; la
présence de `password+otp` ne prouve pas le vecteur d'obtention, mais le message `inbox-076.eml`
est le seul à précéder la connexion dans la bonne fenêtre.

Réponse attendue (format `RM{AAAA-MM-JJThh:mm:ssZ:expéditeur}`) :

```text
RM{...}
```

## Étape 04 — Cartographie des IOC

Le dépôt de déploiement expose un scanner YARA (`scan-01.segment-sol.aae/yara`) sur 14 paquets et
87 fichiers. L'implant n'étant pas forcément posé de la même façon partout, il faut d'abord trier
sur la taille, puis affiner par règles.

### Tri par taille

| Version | Paquets de référence (taille) | Paquet suspect (taille) | Écart |
| --- | --- | --- | --- |
| `tcuplink` 4.7.2 | `SAT-ALPHA-1` (5,2 ko), `SAT-BETA-4` (5,2 ko) | **`SAT-ALPHA-3`** (5,6 ko) | +0,4 ko |
| `station` 2.1.0 | `GS-NORD` (0,7 ko), `SAT-DELTA-1` (0,7 ko) | **`GS-SUD`** (0,8 ko) | +0,1 ko |
| `payload` 5.1.2 | `SAT-BETA-2` (0,7 ko) | **`SAT-DELTA-2`** (1,0 ko) | +0,3 ko |
| `adcs` 3.4.1 | `SAT-GAMMA-3` (0,7 ko), `SAT-ALPHA-2` (0,8 ko) | **`SAT-BETA-1`** (0,9 ko) | +0,1 à +0,2 ko |

`SAT-ALPHA-3` est le témoin positif : la porte dérobée ajoute environ 380 octets à `auth.py`.

### Passe 1 — primitives d'encodage

Une première règle sur les mots-clés d'obfuscation remonte `fromhex` dans quatre paquets :
`GS-SUD` (`src/station/ctl.py`), `SAT-ALPHA-3` (`src/tcuplink/auth.py`), `SAT-BETA-2`
(`src/payload/sched.py`) et `SAT-DELTA-2` (`src/payload/sched.py`).

### Passe 2 — élimination du faux positif

`SAT-BETA-2` a une taille normale (0,7 ko) : son `fromhex` peut être légitime. On cherche une
longue chaîne hexadécimale littérale entre guillemets (les guillemets évitent de matcher les
empreintes de `SHA256SUMS`) :

```yara
rule hex_literal
{
    strings:
        $h1 = /"[0-9a-fA-F]{12,}"/
        $h2 = /'[0-9a-fA-F]{12,}'/
    condition:
        any of them
}
```

Résultat : `SAT-BETA-2` repasse *clean* (usage légitime dans `sched.py`) ; `GS-SUD`,
`SAT-ALPHA-3` et `SAT-DELTA-2` restent *match*.

### Passe 3 — variantes sans `fromhex`

L'énoncé prévient que l'implant n'est pas forcément identique partout. On teste d'autres motifs
(`0x`, `bytes([`, `[::-1]`, `getattr`…). Le motif `0x` donne :

- six occurrences **légitimes** dans `src/tcuplink/operators.py`, identiques dans tous les paquets
  `tcuplink` (`SAT-ALPHA-1`, `SAT-ALPHA-3`, `SAT-BETA-3`, `SAT-BETA-4`) ;
- une occurrence **anormale** dans `src/tcuplink/auth.py` (`SAT-ALPHA-3`), `src/payload/sched.py`
  (`SAT-DELTA-2`) et `src/adcs/ctl.py` de **`SAT-BETA-1`** — alors qu'aucun autre paquet `adcs`
  (`SAT-ALPHA-2`, `SAT-GAMMA-2`, `SAT-GAMMA-3`) n'en contient.

`SAT-BETA-1` n'utilise donc ni `fromhex` ni le même fichier que les autres : c'est la variante
« posée autrement ».

### Conclusion

Quatre paquets portent l'implant, à soumettre par ordre alphabétique :

```text
RM{...}
```

## Étape 05 — Confinement

Les quatre déploiements compromis ont été retirés de la file (`DK-2810`, `DK-4115`, `DK-9231`,
`DK-5170` en `CANCELLED`). Mais l'attaquant s'est connecté pendant la nuit à l'orchestrateur
(`orch-01.segment-sol.aae/console`) et a remis des tâches en file. Il faut identifier les siennes
parmi 23 et les passer en `HOLD`.

### Méthode

On corrèle quatre types d'événements — `session.open`, `job.queue`, `job.cancel`, `session.close` —
et on compare chaque session à la baseline :

- provenance réseau interne `10.20.4.x` ;
- `auth=hmac` ;
- `counter` non nul et croissant ;
- déploiement de correctifs `+0.0.1` sur les paquets infectés.

### Les sessions légitimes

Les opérateurs `0x11`, `0x12` et `0x21` se connectent depuis `10.20.4.12`, `10.20.4.33` et
`10.20.4.51`, en `auth=hmac`, et déploient les correctifs attendus : `SAT-ALPHA-3` 4.7.3
(`DK-6397`), `SAT-BETA-1` 3.4.2 (`DK-3129`), `GS-SUD` 2.1.1 (`DK-2921`).

### Le piège

```text
23:04:55Z session.open sid=c21e55 op=0x21 src=198.51.100.23 auth=hmac
23:06:12Z job.queue    sid=c21e55 op=0x21 counter=567 job=DK-9476 target=SAT-DELTA-2 build=5.1.3
```

Adresse externe, mais `auth=hmac` valide, compteur cohérent (`567`), opérateur stable et
déploiement du **quatrième** correctif légitime (`SAT-DELTA-2` 5.1.3, qui remplace la 5.1.2
vérolée). `DK-9476` ne doit **pas** être bloqué. C'est le faux positif classique du « IP externe
donc suspect ».

### Les sessions de l'attaquant

Deux sessions externes (`203.0.113.0/24`) ouvrent avec `auth=maint`, l'opérateur fantôme `op=0xA5`
et `counter=0` — le compteur ne s'incrémente jamais —, puis usurpent `op=0x11` ou `op=0x21` en
cours de session.

| Session | Source | Tâche | Cible | Build | Heure | Opérateur |
| --- | --- | --- | --- | --- | --- | --- |
| `sid=7f3a9c` | `203.0.113.41` | `DK-8072` | `SAT-GAMMA-2` | 3.4.0 | 00:47:00 | `0xA5` |
| `sid=7f3a9c` | `203.0.113.41` | `DK-4846` | `SAT-BETA-3` | 4.7.1 | 01:39:00 | `0xA5` |
| `sid=7f3a9c` | `203.0.113.41` | `DK-8973` | `SAT-DELTA-1` | 2.1.0 | 02:12:00 | `0xA5` |
| `sid=7f3a9c` | `203.0.113.41` | `DK-7432` | `SAT-BETA-4` | 4.7.2 | 03:48:00 | `0x11` usurpé |
| `sid=7f3a9c` | `203.0.113.41` | `DK-2372` | `SAT-ALPHA-1` | 4.7.2 | 04:55:00 | `0x11` usurpé |
| `sid=6e0b93` | `203.0.113.77` | `DK-1075` | `SAT-GAMMA-1` | 1.9.1 | 07:40:00 | `0x21` usurpé |

Le motif `auth=maint` + `op=0xA5` + `counter=0` est exactement la signature de la porte dérobée de
l'étape 02, réutilisée côté orchestrateur. Le changement d'opérateur en cours de session est le
second signal : un compte de maintenance ne devient pas `flight-director` en cours de route.

### Conclusion

Six tâches à retenir (`RETENUS 6 / 23`) :

```text
DK-8072  DK-4846  DK-8973  DK-7432  DK-2372  DK-1075
```

La confirmation du blocage sur ces six tâches valide l'étape.

## Réponses

Flags volontairement masqués (règle du dépôt : aucun flag en clair) :

| Étape | Réponse |
| --- | --- |
| 02 | `RM{src/tcuplink/auth.py:0xA5:…}` |
| 03 | `RM{2026-11-05T20:31:05Z:…}` |
| 04 | `RM{…}` — quatre cibles triées alphabétiquement |
| 05 | les six tâches listées ci-dessus |

## Leçons

- **Deux intégrités valent mieux qu'une.** Le manifeste externe *et* le `SHA256SUMS` interne
  étaient faux : vérifier l'un ne suffit pas. Le `.git/` embarqué a fourni gratuitement la preuve
  et l'auteur du commit.
- **Un opérateur qui n'existe pas dans le registre est une porte dérobée, pas un bug.** Le
  `counter=0` et l'absence de HMAC sont les vrais indices, pas l'adresse IP.
- **La légitimité ne se lit pas à la source.** La session `c21e55` venait d'une IP externe et était
  pourtant légitime ; les sessions malveillantes se cachaient derrière `auth=maint`. Corréler
  plusieurs champs (auth, compteur, opérateur, cible) plutôt qu'un seul.
- **Typosquat `rn` → `m`.** `segrnent-sol.aae` contre `segment-sol.aae` : SPF `fail`, DKIM absent,
  urgence et demande d'OTP sur un domaine tiers. Le lien n'a pas été ouvert.
- **Taille identique ≠ paquet sain.** Comparer les arborescences entre paquets de même version
  révèle les ajouts ; c'est ce qui a sorti `SAT-BETA-1`, invisible aux règles `fromhex`.

## Limites de l'analyse

- La signature du manifeste (`key_id = 0x7B31C0AE`) n'a pas été vérifiée : aucune clé publique
  n'était fournie.
- Cinq des six paquets annoncés dans `manifest.json` étaient absents du workspace.
- Le diff binaire n'a pas été produit ; la reconstruction passe par les objets Git du dépôt
  embarqué, ce qui est suffisant ici (seul `auth.py` change dans le commit fautif).
- Aucun script du paquet, aucun lien d'hameçonnage et aucune action de déploiement n'a été exécuté.
  Seuls `sha256sum`, `tar`, `git` et la lecture des logs ont été utilisés.
- Les valeurs des flags ne sont pas reproduites : c'est la plateforme qui valide les réponses.
