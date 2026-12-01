---
title: "flags are stepic"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#481"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/481-flags-are-stepic.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# flags are stepic

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/481-flags-are-stepic.md) — challenge **#481**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #481 · **Résolu le** : 2026-11-24

## Énoncé

> A group of underground hackers might be using this legit site to communicate. Use your forensic techniques to uncover their message

## Résolution

Méthode : **steganographie avec l'outil stepic**.

Le site liste 246 drapeaux de pays. L'un d'eux (`upz.png`) contient un message cache avec l'outil **stepic** (steganographie dans les pixels, pas de simple LSB). `stepic.decode()` révèle le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/481/solve.py)