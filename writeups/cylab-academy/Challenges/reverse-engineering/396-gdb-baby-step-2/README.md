---
title: "GDB baby step 2"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#396"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/396-gdb-baby-step-2.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# GDB baby step 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/396-gdb-baby-step-2.md) — challenge **#396**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #396 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out what is in the `eax` register at the end of the `main`
> function? Put your answer in the academy flag format: `academy{...}` where `n` is
> the contents of the `eax` register in the decimal number base. If the answer
> was `0x11` your flag would be `academy{...}`.
> Debug [this](https://challenge-files.cylabacademy.net/library/eea5e81c4ce7d6dcb85a3fe7d2edae4465705d230c68c45365cb9f24a69dfcf1/debugger0_b).

## Résolution

Méthode : **boucle additive**.

Technique : boucle additive.

## Flag

```
academy{...}
```