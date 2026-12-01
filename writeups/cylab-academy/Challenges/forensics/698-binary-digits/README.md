---
title: "Binary Digits"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#698"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/698-binary-digits.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Binary Digits

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/698-binary-digits.md) — challenge **#698**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #698

## Énoncé

> This file doesn't look like much... just a bunch of 1s and 0s. But maybe it's not just random noise. Can you recover anything meaningful from this?
> Download the file [here](https://challenge-files.cylabacademy.net/library/fa557c211c0530127695e5c025ad525fb44b6d41809745cba5f13db15f2a41fe/digits.bin).

## Résolution

`digits.bin` = la représentation binaire d'un JPEG. Regroupement par 8 bits → JPEG reconstruit → l'image affiche le flag.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un fichier de 0/1 se reconstruit : 8 bits = 1 octet, puis `file` pour reconnaître le format.