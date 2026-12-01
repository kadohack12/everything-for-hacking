---
title: "Bit-O-Asm-4"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#394"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/394-bit-o-asm-4.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Bit-O-Asm-4

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/394-bit-o-asm-4.md) — challenge **#394**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #394 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out what is in the `eax` register? Put your answer in the
> academy flag format: `academy{...}` where `n` is the contents of the `eax`
> register in the decimal number base. If the answer was `0x11` your flag would
> be `academy{...}`.
> Download the assembly dump [here](https://challenge-files.cylabacademy.net/library/b14a53c80d0f28fa842055ab567694917ef71b9f466545c3597aa8940284e212/disassembler-dump0_d.txt).

## Résolution

Méthode : **cmp 0x2710 puis sub 0x65**.

Technique : cmp 0x2710 puis sub 0x65.

## Flag

```
academy{...}
```