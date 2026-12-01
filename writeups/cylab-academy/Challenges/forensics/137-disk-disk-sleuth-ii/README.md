---
title: "Disk, disk, sleuth! II"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#137"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/137-disk-disk-sleuth-ii.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Disk, disk, sleuth! II

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/137-disk-disk-sleuth-ii.md) — challenge **#137**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #137 · **Résolu le** : 2026-11-23

## Énoncé

> All we know is the file with the flag is named `down-at-the-bottom.txt`...
> [dds2-alpine.flag.img.gz](https://challenge-files.cylabacademy.net/library/37cc81e16bbabfa27473e55596d81db602310fb47340473d9e94d74cd3dc1761/dds2-alpine.flag.img.gz)

## Résolution

Méthode : **fls + icat**.

Image disque (134 Mo) avec une table MBR, partition à l'offset **2048**. `fls -r -o 2048` liste les fichiers, dont `root/down-at-the-bottom.txt` (inode 18291). `icat -o 2048 img 18291` l'affiche : le flag y est dessine en ASCII art.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Sur une image disque, `mmls` puis `fls` listent les fichiers sans monter l'image.