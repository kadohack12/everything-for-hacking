---
title: "GDB baby step 4"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#398"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/398-gdb-baby-step-4.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# GDB baby step 4

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/398-gdb-baby-step-4.md) — challenge **#398**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #398 · **Résolu le** : 2026-11-23

## Énoncé

> `main` calls a function that multiplies `eax` by a constant. The flag for this
> challenge is that constant in decimal base. If the constant you find is 0x1000,
> the flag will be `academy{...}`.
> Debug [this](https://challenge-files.cylabacademy.net/library/5c4fe0af7766d02123d4ebea4a32b3b461fc6c5947049092d61d47518f298068/debugger0_d).

## Résolution

Méthode : **imul eax,eax,0x3269**.

Technique : imul eax,eax,0x3269.

## Flag

```
academy{...}
```