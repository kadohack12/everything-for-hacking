---
title: "Bit-O-Asm-3"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#393"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/393-bit-o-asm-3.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Bit-O-Asm-3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/393-bit-o-asm-3.md) — challenge **#393**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #393 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out what is in the `eax` register? Put your answer in the
> academy flag format: `academy{...}` where `n` is the contents of the `eax`
> register in the decimal number base. If the answer was `0x11` your flag would
> be `academy{...}`.
> Download the assembly dump [here](https://challenge-files.cylabacademy.net/library/f16508f6e8ba4c520e7541081aee169bf4f5cab84d6852b697299b8cf4aff76a/disassembler-dump0_c.txt).

## Résolution

Méthode : **imul 4 + 0x1f5**.

Technique : imul 4 + 0x1f5.

## Flag

```
academy{...}
```