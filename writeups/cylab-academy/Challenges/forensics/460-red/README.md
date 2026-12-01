---
title: "RED"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#460"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/460-red.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# RED

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/460-red.md) — challenge **#460**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #460

## Énoncé

> RED, RED, RED, RED
> Download the image: [red.png](https://challenge-files.cylabacademy.net/library/fefcf06050d98347e1585e5cb9f2940967f82e0b89c591966473c752de9f3aba/red.png)

## Résolution

`zsteg -a red.png` : la couche `b1,rgba,lsb` contient du base64 → décodé.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Le LSB peut cacher du base64 : toujours décoder ce qu'on trouve.