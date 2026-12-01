---
title: "chrono"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#347"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/347-chrono.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# chrono

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/347-chrono.md) — challenge **#347**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #347 · **Résolu le** : 2026-11-23

## Énoncé

> How to automate tasks to run at intervals on linux servers?

## Résolution

Méthode : **cron**.

SSH sur la machine, puis `cat /etc/crontab` : le flag est en commentaire dans le fichier de taches planifiees.

## Flag

```
academy{...}
```