---
title: "ARMssembly 3"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#106"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/106-armssembly-3.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# ARMssembly 3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/106-armssembly-3.md) — challenge **#106**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #106 · **Résolu le** : 2026-11-24

## Énoncé

> What integer does this program print?
>
> Flag format: academy{...} -> (hex, lowercase, no 0x, and 32 bits. ex. 5614267 would be academy{...})
> Use argument a: 605030239
>
> File: [chall_3.S](https://challenge-files.cylabacademy.net/library/e1832c0e785b1f513d13f58ee9c730102098a95b1c2b94e818cb078c96f55475/chall_3.S)

## Résolution

Méthode : **lecture d'assemblee ARM**.

`func1` fait `while (a != 0) { if (a & 1) acc = func2(acc); a >>= 1; }` avec `func2(x)=x+3` : le resultat est `3 * popcount(a)` = 3*12 = 36 = 0x24.

## Flag

```
academy{...}
```