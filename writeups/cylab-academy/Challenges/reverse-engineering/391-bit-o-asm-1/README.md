---
title: "Bit-O-Asm-1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#391"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/391-bit-o-asm-1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Bit-O-Asm-1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/391-bit-o-asm-1.md) — challenge **#391**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #391 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out what is in the `eax` register? Put your answer in the
> academy flag format: `academy{...}` where `n` is the contents of the `eax`
> register in the decimal number base. If the answer was `0x11` your flag would
> be `academy{...}`.
> Download the assembly dump [here](https://challenge-files.cylabacademy.net/library/f24a79de39123fb31928d2d4baf2de2385e587d089b95005083051f9afb90fa9/disassembler-dump0_a.txt).

## Résolution

Méthode : **lecture de mov eax,0x30**.

Technique : lecture de mov eax,0x30.

## Flag

```
academy{...}
```