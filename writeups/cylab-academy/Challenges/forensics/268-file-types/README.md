---
title: "File types"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#268"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/268-file-types.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# File types

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/268-file-types.md) — challenge **#268**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #268 · **Résolu le** : 2026-11-23

## Énoncé

> This file was found among some files marked confidential but my pdf reader
> cannot read it, maybe yours can.
> You can download the file from [here](https://challenge-files.cylabacademy.net/library/e8f3b5ee39989674877ad03f9ae7fc66f073d82fa2e4a0a8acdaf4b3e62154cb/Flag.pdf).

## Résolution

Méthode : **chaîne de 10 formats imbriques**.

`Flag.pdf` n'est pas un PDF mais une **shell archive** GNU (shar). Chaîne complète : shar -> uuencode -> ar -> cpio -> bzip2 -> gzip -> lzip -> lz4 -> lzma -> lzop -> hexadécimal -> flag. Il faut installer lzip, lz4, zstd et lzop, puis boucler sur `file -b` pour choisir le decompresseur.

## Flag

```
academy{...}
```