---
title: "Weird File"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#101"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/101-weird-file.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Weird File

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/101-weird-file.md) — challenge **#101**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #101 · **Résolu le** : 2026-11-24

## Énoncé

> What could go wrong if we let Word documents run programs? (aka "in-the-clear").
> [weird.docm](https://challenge-files.cylabacademy.net/library/b99ccd7c322df5b671439cb3a077a65446b967013fe4a3036610b53e0d311bca/weird.docm)

## Résolution

Méthode : **macro VBA en base64**.

Le `.docm` contient un `vbaProject.bin` dont la macro appelle `Shell("python -c 'print(...)'")` avec une chaîne **base64** : `YWNhZGVteXttNGNyMHNfcl9kNG5nM3IwdXN9` se decode en flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/101/solve.py)