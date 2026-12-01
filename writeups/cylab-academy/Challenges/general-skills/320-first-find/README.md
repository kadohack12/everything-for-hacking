---
title: "First Find"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#320"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/320-first-find.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# First Find

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/320-first-find.md) — challenge **#320**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #320 · **Résolu le** : 2026-11-23

## Énoncé

> Unzip this archive and find the file named 'uber-secret.txt'
> - [Download zip file](https://challenge-files.cylabacademy.net/library/72ca8cb60e55a597886dfb8e20bdb28d3ea7e73ca72987eb813a3558a8dd22bf/files.zip)

## Résolution

Méthode : **unzip + grep**.

Archive deboitee puis `find -name 'uber-secret*'` : le fichier cherche contient le flag.

## Flag

```
academy{...}
```