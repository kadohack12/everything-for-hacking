---
title: "DISKO 1"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#505"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/505-disko-1.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# DISKO 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/505-disko-1.md) — challenge **#505**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #505

## Énoncé

> Can you find the flag in this disk image?
>
> Download the disk image [here](https://challenge-files.cylabacademy.net/library/dccdae2c264a78f31f0eb8d86c0f8fcbaccf0b0d9e775e97b08da044c05b2277/disko-1.dd.gz).

## Résolution

Image disque gzip : `gunzip` puis `strings` sur le `.dd` — le flag est une chaîne en clair.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Sur une image disque, `strings` avant tout outil lourd.