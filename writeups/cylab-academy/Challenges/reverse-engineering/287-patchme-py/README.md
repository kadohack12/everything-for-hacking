---
title: "patchme.py"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#287"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/287-patchme-py.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# patchme.py

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/287-patchme-py.md) — challenge **#287**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #287 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Run this [Python program](https://challenge-files.cylabacademy.net/library/03e3d565d2a5ba4d35655f5db9b98375f6f920521b3d5c33f6018b63f6f77e12/patchme.flag.py) in the same directory
> as this [encrypted flag](https://challenge-files.cylabacademy.net/library/03e3d565d2a5ba4d35655f5db9b98375f6f920521b3d5c33f6018b63f6f77e12/flag.txt.enc).

## Résolution

Méthode : **mot de passe en clair dans le source**.

Technique : mot de passe en clair dans le source.

## Flag

```
academy{...}
```