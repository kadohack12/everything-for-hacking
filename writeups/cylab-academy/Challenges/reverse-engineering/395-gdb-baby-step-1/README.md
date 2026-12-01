---
title: "GDB baby step 1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#395"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/395-gdb-baby-step-1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# GDB baby step 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/395-gdb-baby-step-1.md) — challenge **#395**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #395 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out what is in the `eax` register at the end of the `main`
> function? Put your answer in the academy flag format: `academy{...}` where `n` is
> the contents of the `eax` register in the decimal number base. If the answer
> was `0x11` your flag would be `academy{...}`.
> Disassemble [this](https://challenge-files.cylabacademy.net/library/03b038548e2a34973bde05a78fadc1f09467a1d03ffbfb9e4b48bd44e87c0e70/debugger0_a).

## Résolution

Méthode : **mov eax,0x86342**.

Technique : mov eax,0x86342.

## Flag

```
academy{...}
```