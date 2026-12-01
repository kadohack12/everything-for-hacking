---
title: "like1000"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#81"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/81-like1000.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# like1000

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/81-like1000.md) — challenge **#81**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #81 · **Résolu le** : 2026-11-23

## Énoncé

> This [.tar file](https://challenge-files.cylabacademy.net/library/0fcc092f4e3d0027bc89f6de85e2b750462dca0a96c5643e38e5825e2da1c3d2/1000.tar) got tarred a lot.

## Résolution

Méthode : **1000 tars imbriques -> image**.

`1000.tar` contient un tar, qui contient un tar... 1000 niveaux. Une boucle `tar xf` + `rm` deballe tout et laisse `filler.txt` et `flag.png`, qui affiche le flag.

## Flag

```
academy{...}
```