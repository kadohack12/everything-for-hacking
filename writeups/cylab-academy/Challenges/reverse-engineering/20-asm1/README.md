---
title: "asm1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#20"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/20-asm1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# asm1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/20-asm1.md) — challenge **#20**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #20 · **Résolu le** : 2026-11-23

## Énoncé

> What does asm1(0x3ac) return? Submit the flag as a hexadecimal value (starting with '0x'). NOTE: Your submission for this question will NOT be in the normal flag format. [Source](https://challenge-files.cylabacademy.net/library/3092741d30520956c5a7e9586f5e3bd44a0471b713081c233b72c5378029e5d1/test.S)

## Résolution

Méthode : **exécution mentale de l'assembleur**.

`asm1(0x3ac)` : 0x3ac > 0x33d donc saut en +37 ; 0x3ac != 0x5f0 donc +54 ; `eax = 0x3ac + 0x14 = 0x3c0`.

## Flag

```
0x3c0
```