---
title: "Forensics Git 1"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#706"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/706-forensics-git-1.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Forensics Git 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/706-forensics-git-1.md) — challenge **#706**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #706 · **Résolu le** : 2026-11-24

## Énoncé

> Can you find the flag in this disk image?
> Download the disk image [here](https://challenge-files.cylabacademy.net/library/22372364d5a8dba279cfb716a43ec5352035919f816bcba4bb20fc30297c938c/disk.img.gz).

## Résolution

Méthode : **objet git supprime (historique)**.

Image disque de 1 Go (racine à l'offset 1140736). Le depot git contient 5 objets : un blob avec le flag, un commit « Add flag » qui le référence, puis un commit « Remove flag » qui le supprime de l'arbre. Le blob reste dans `.git/objects` : en decompressant les objets zlib extraits via `fls`/`icat`, on retrouve le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/706/solve.py)