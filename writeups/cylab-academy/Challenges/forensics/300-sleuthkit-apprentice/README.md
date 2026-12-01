---
title: "Sleuthkit Apprentice"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#300"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/300-sleuthkit-apprentice.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Sleuthkit Apprentice

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/300-sleuthkit-apprentice.md) — challenge **#300**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #300 · **Résolu le** : 2026-11-23

## Énoncé

> Download this disk image and find the flag.
>
> Note: if you are using the webshell, download and extract the disk image into
> `/tmp` not your home directory.
> - [Download compressed disk image](https://challenge-files.cylabacademy.net/library/699d021acdedf3ce7c6944b6f3e16046a82b3a1f7ee2e79716132292ce4adbbd/disk.flag.img.gz)

## Résolution

Méthode : **icat sur inode UTF-16**.

L'image contient deux partitions Linux. Dans la seconde (offset 360448), `fls -r` révèle `my_folder/flag.uni.txt`. Le fichier est encodé en **UTF-16 LE**, d'ou les octets nuls entre les caractères ; `icat` le restitue directement.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/300/solve.py)