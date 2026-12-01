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
| 2.8 | Noyau & binaires | versions vulnérables, exploits publics | CVE de kernel en lab |
| 2.9 | Conteneurs & namespaces | Docker socket, montages, `--privileged` | évasion d'un conteneur de test |
| 2.10 | Persistance & traces | comment rester discret, nettoyer | journalctl / audit |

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

Les chapitres 2.8 à 2.10 sont planifiés ci-dessus et restent à rédiger.

## Labs

- **Lab A** — VM volontairement mal configurée (SUID + cron + sudo) : root en 3 étapes.
- **Lab B** — conteneur `--privileged` : sortie vers l'hôte.
- **Lab C** — énumération à l'aveugle : `linPEAS` puis validation manuelle de chaque piste.

## Outils

`linPEAS` · `pspy` · `GTFOBins` · `LinEnum` · `linux-exploit-suggester` · `getcap` · `sudo -l`

## Notes

> Une fiche par vecteur : condition, détection, exploitation, remédiation.
> Toujours documenter la **remédiation** — c'est la moitié du métier.
