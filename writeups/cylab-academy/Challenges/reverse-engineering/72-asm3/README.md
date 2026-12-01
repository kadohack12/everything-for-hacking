---
title: "asm3"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#72"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/72-asm3.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# asm3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/72-asm3.md) — challenge **#72**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #72 · **Résolu le** : 2026-11-24

## Énoncé

> What does asm3(0xba75113d,0xdc9e1676,0xe2b51af6) return? Submit the flag as a hexadecimal value (starting with '0x'). NOTE: Your submission for this question will NOT be in the normal flag format. [Source](https://challenge-files.cylabacademy.net/library/ee7fbe47c75c8fb71e77f6d84d1a85101db3f80d5ddb63bac143bc2c0ac45977/test.S)

## Résolution

Méthode : **lecture d'assemblee x86**.

Trace de `asm3(0xba75113d,0xdc9e1676,0xe2b51af6)` : `mov ah,[ebp+0xa]` -> 0x75, `shl ax,0x10` (16 bits -> 0), `sub al,[ebp+0xc]` -> 0x8a, `add ah,[ebp+0xd]` -> 0x168a, `xor ax,[ebp+0x10]` ^0x1af6 = 0x0c7c.

## Flag

```
0xc7c
```