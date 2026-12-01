---
title: "file-run1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#266"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/266-file-run1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# file-run1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/266-file-run1.md) — challenge **#266**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #266 · **Résolu le** : 2026-11-23

## Énoncé

> A program has been provided to you, what happens if you try to run it on the
> command line?
> Download the program [here](https://challenge-files.cylabacademy.net/library/4cb47d716d0004f01f73bbcc894465736c68b3c2d78e32c622e5a63c2bcb885e/run).

## Résolution

Méthode : **exécution directe**.

Le programme affiche le flag quand on l'exécute : `chmod +x run && ./run`.

## Flag

```
academy{...}
```