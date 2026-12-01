---
title: "ARMssembly 1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#111"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/111-armssembly-1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# ARMssembly 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/111-armssembly-1.md) — challenge **#111**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #111 · **Résolu le** : 2026-11-23

## Énoncé

> For what argument does this program print "win"?
>
> Flag format: academy{...} -> (hex, lowercase, no 0x, and 32 bits. ex. 5614267 would be academy{...})
> Variables: a = 60, b = 0, c = 3
>
> File: [chall_1.S](https://challenge-files.cylabacademy.net/library/faf1dc0995a3edfb49290cb451b6c151521d8979a6b05fb4220e313b49a709a1/chall_1.S)

## Résolution

Méthode : **résolution algebrique de l'assembleur ARM**.

`func(x)` calcule `((60 << 0) / 3) - x`. main affiche "You win!" si le resultat est 0, donc x = 20 = 0x14, soit `academy{...}` (32 bits, minuscules).

## Flag

```
academy{...}
```