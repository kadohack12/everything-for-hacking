# 02 — Linux Privilege Escalation

[← Programme](../README.md)

## Objectifs

Partir d'un shell utilisateur non privilégié et obtenir `root` en identifiant méthodiquement
les mauvaises configurations. Savoir **quoi** énumérer, dans quel ordre, et pourquoi.

## Prérequis

- Module [01 — Réseau](../01-Reseau-Bases/README.md)
- Ligne de commande Linux confortable (fichiers, permissions, processus, systemd)

## Plan

| # | Chapitre | Contenu clé | Lab |
| --- | --- | --- | --- |
| 2.1 | [Méthodologie](01-methodologie-enumeration.md) | boucle énumération → hypothèse → test | produire un rapport d'énumération classé |
| 2.2 | [Identité & permissions](02-identite-et-permissions.md) | uid/gid, `sudo -l`, fichiers world-writable | exploiter une règle `sudo` mal cadrée |
| 2.3 | [SUID / SGID](03-suid-sgid.md) | recherche, triage, GTFOBins | trier trois SUID, root par le bon |
| 2.4 | [Capabilities](04-capabilities.md) | `getcap`, caps dangereuses | `cap_setuid+ep` sur un binaire |
| 2.5 | [Tâches planifiées](05-taches-planifiees.md) | cron, timers systemd, PATH détourné | cron job root sur script utilisateur |
| 2.6 | [Services & sockets](06-services-et-sockets.md) | unités systemd, sockets UNIX, droits | service root mal configuré |
| 2.7 | [Secrets en clair](07-secrets-en-clair.md) | historique, clés SSH, configs, `.env` | grep ciblé |
| 2.8 | [Noyau & binaires](08-noyau-et-binaires.md) | versions vulnérables, exploits publics | triage d'une CVE noyau : version, patch, sonde |
| 2.9 | [Conteneurs & namespaces](09-conteneurs-et-namespaces.md) | Docker socket, montages, `--privileged` | évasion d'un conteneur de test |
| 2.10 | [Persistance & traces](10-persistance-et-traces.md) | persistance, horodatages, journaux | reconstituer une compromission |

## Fiches de chapitre

Fiches détaillées, une par chapitre. Elles suivent toutes le même plan : objectifs opérationnels,
mécanisme Linux, énumération manuelle commentée, exploitation pas à pas, remédiation, puis un lab
isolé avec sa correction.

| Chapitre | Fiche | État |
| --- | --- | --- |
| 2.1 Méthodologie d'énumération | [01 — La boucle d'énumération](01-methodologie-enumeration.md) | rédigée |
| 2.2 Identité & permissions | [02 — Identité et permissions](02-identite-et-permissions.md) | rédigée |
| 2.3 SUID / SGID | [03 — Bits SUID et SGID](03-suid-sgid.md) | rédigée |
| 2.4 Capabilities | [04 — Capabilities](04-capabilities.md) | rédigée |
| 2.5 Tâches planifiées | [05 — Tâches planifiées](05-taches-planifiees.md) | rédigée |
| 2.6 Services & sockets | [06 — Services et sockets](06-services-et-sockets.md) | rédigée |
| 2.7 Secrets en clair | [07 — Secrets en clair](07-secrets-en-clair.md) | rédigée |
| 2.8 Noyau & binaires | [08 — Noyau et binaires](08-noyau-et-binaires.md) | rédigée |
| 2.9 Conteneurs & namespaces | [09 — Conteneurs et namespaces](09-conteneurs-et-namespaces.md) | rédigée |
| 2.10 Persistance & traces | [10 — Persistance et traces](10-persistance-et-traces.md) | rédigée |

Les dix fiches sont rédigées. Les trois parcours de synthèse annoncés ci-dessous sont regroupés dans
[11 — Labs de synthèse](11-labs-de-synthese.md).

## Labs

- **Lab A** — VM volontairement mal configurée (SUID + cron + sudo) : root en 3 étapes →
  [Lab A](11-labs-de-synthese.md#lab-a--vm-mal-configurée--root-en-trois-étapes).
- **Lab B** — conteneur `--privileged` : sortie vers l'hôte →
  [Lab B](09-conteneurs-et-namespaces.md#lab--évasion-dun-conteneur-de-test).
- **Lab C** — énumération à l'aveugle : `linPEAS` pour la contre-vérification, validation manuelle
  de chaque piste → [Lab C](11-labs-de-synthese.md#lab-c--énumération-à-laveugle).

La mise en place de chaque lab est dans la page liée ; chacune suppose un conteneur ou une VM
jetable, jamais la machine hôte.

## Outils

`linPEAS` · `pspy` · `GTFOBins` · `LinEnum` · `linux-exploit-suggester` · `getcap` · `sudo -l`

## Notes

> Une fiche par vecteur : condition, détection, exploitation, remédiation.
> Toujours documenter la **remédiation** — c'est la moitié du métier.
