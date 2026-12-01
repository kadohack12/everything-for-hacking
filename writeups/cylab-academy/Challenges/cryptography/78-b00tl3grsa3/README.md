---
title: "b00tl3gRSA3"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#78"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/78-b00tl3grsa3.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# b00tl3gRSA3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/78-b00tl3grsa3.md) — challenge **#78**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #78 · **Résolu le** : 2026-11-23

## Énoncé

> Why use p and q when I can use more?

## Résolution

Méthode : **RSA multiprime + Pollard rho**.

n est un produit de **nombreux petits premiers** (~34 bits). Un Pollard rho recursif les trouve tous ; on reconstruit phi et on déchiffre.

## Flag

```
academy{...}
```