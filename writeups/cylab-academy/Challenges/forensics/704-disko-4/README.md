---
title: "DISKO 4"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#704"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/704-disko-4.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# DISKO 4

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/704-disko-4.md) — challenge **#704**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #704 · **Résolu le** : 2026-11-24

## Énoncé

> Can you find the flag in this disk image?
> This time I deleted the file! Let see you get it now!
> Download the disk image [here](https://challenge-files.cylabacademy.net/library/73410159cc8aafa59ec856dcc13ab8b30a50f6827eef6627d3e346bbd3c0085a/disko-4.dd.gz).

## Résolution

Méthode : **fichier supprime dans FAT32**.

Image FAT32. `fls -r -d` révèle un fichier **supprime** `log/dont-delete.gz` (inode 532021). `icat` le récupère et `gunzip` donne le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/704/solve.py)