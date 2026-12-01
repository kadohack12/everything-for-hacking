---
title: "Easy1"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#43"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/43-easy1.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Easy1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/43-easy1.md) — challenge **#43**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #43 · **Résolu le** : 2026-11-23

## Énoncé

> The one time pad can be cryptographically secure, but not when you know the key. Can you solve this?
> We've given you the encrypted flag, key, and a table to help `UFJKXQZQUNB` with the key of `SOLVECRYPTO`. Can you use this [table](https://challenge-files.cylabacademy.net/library/14a944b4b00c6d6e9213b62098e0c8a8d77219757b1a51d9af4bc15e263b6b92/table.txt) to solve it?.

## Résolution

Méthode : **OTP additive (vigenere)**.

Chiffre `UFJKXQZQUNB`, clé `SOLVECRYPTO`. C'est un chiffrement additif : `p = (c - k) mod 26`. On obtient `CRYPTOISFUN`.

## Flag

```
academy{...}
```