---
title: "OTP Implementation"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#92"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/92-otp-implementation.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# OTP Implementation

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/92-otp-implementation.md) — challenge **#92**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #92 · **Résolu le** : 2026-11-24

## Énoncé

> Yay reversing!
>
> Relevant files: [otp](https://challenge-files.cylabacademy.net/library/ec233a396b9e59c9ae36797c2dc90a309c6e2166903052753d1c87d2f7449b56/otp) [enc_flag.txt](https://challenge-files.cylabacademy.net/library/ec233a396b9e59c9ae36797c2dc90a309c6e2166903052753d1c87d2f7449b56/enc_flag.txt)

## Résolution

Méthode : **inversion de jumble + XOR**.

`valid_char` n'accepte que des **chiffres hexadecimaux** ; la clé doit faire 100 caractères. `jumble` (c+=9 si c>0x60, puis `(c%16)*2`, +1 si >15) est une **bijection** sur {0-9a-f}, donc on inverse la somme cumulee mod 16 pour retrouver la clé (100 hex = 50 octets). Le flag est `enc_flag XOR key`.

## Flag

```
academy{...}
```