---
title: "ARMssembly 2"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#150"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/150-armssembly-2.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# ARMssembly 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/150-armssembly-2.md) — challenge **#150**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #150 · **Résolu le** : 2026-11-24

## Énoncé

> What integer does this program print?
>
> Flag format: academy{...} -> (hex, lowercase, no 0x, and 32 bits. ex. 5614267 would be academy{...})
> Use argument a: 2729572966
>
> File: [chall_2.S](https://challenge-files.cylabacademy.net/library/fbfcc54038a39e5157f9622cc566610d735af7f60b52cfbe447be69653bd1026/chall_2.S)

## Résolution

Méthode : **lecture d'assemblee ARM**.

`func1` fait `while (i < a) { acc += 3; i++; }` (comparaison **non signee**, `bcc`), donc le resultat est `3*a mod 2^32` = 3*2729572966 = 0xE815EF32.

## Flag

```
academy{...}
```