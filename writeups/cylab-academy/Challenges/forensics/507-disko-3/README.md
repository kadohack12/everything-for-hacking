---
title: "DISKO 3"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#507"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/507-disko-3.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# DISKO 3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/507-disko-3.md) — challenge **#507**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #507 · **Résolu le** : 2026-11-24

## Énoncé

> Can you find the flag in this disk image?
> This time, its not as plain as you think it is!
> Download the disk image [here](https://challenge-files.cylabacademy.net/library/b1a9c5934b8dd54058ed2cd9d58d057b0e43762f08e5fd32e04a9574fefd5939/disko-3.dd.gz).

## Résolution

Méthode : **FAT32 + flag.gz**.

L'image est un système **FAT32** (pas de table de partitions). Un `fls -r` révèle `/var/log/flag.gz` (inode 522628) ; `icat` l'extrait et `gunzip` donne le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/507/solve.py)