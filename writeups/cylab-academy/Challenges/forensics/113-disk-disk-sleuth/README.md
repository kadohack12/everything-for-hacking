---
title: "Disk, disk, sleuth!"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#113"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/113-disk-disk-sleuth.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Disk, disk, sleuth!

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/113-disk-disk-sleuth.md) — challenge **#113**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #113 · **Résolu le** : 2026-11-23

## Énoncé

> Use `srch_strings` from the sleuthkit and some terminal-fu to find a flag in this disk image.
<a href='https://challenge-files.cylabacademy.net/library/4d6e776c4f09366b282fa45c00b74c0e348309a34f636fd6a9e4e0ee50e7345b/dds1-alpine.flag.img.gz' download>dds1-alpine.flag.img.gz</a>

## Résolution

Méthode : **strings**.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

`strings` est souvent suffisant : le flag est en clair dans le binaire.