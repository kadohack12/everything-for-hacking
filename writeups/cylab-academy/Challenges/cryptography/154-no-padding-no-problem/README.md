---
title: "No Padding, No Problem"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#154"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/154-no-padding-no-problem.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# No Padding, No Problem

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/154-no-padding-no-problem.md) — challenge **#154**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #154 · **Résolu le** : 2026-11-23

## Énoncé

> Oracles can be your best friend, they will decrypt anything, except the flag's ciphertext. How will you break it?

## Résolution

Méthode : **oracle RSA multiplicatif**.

L'oracle refuse le chiffre du flag mais déchiffre tout le reste. On lui donne `c' = c * 2^e mod n` : il rend `m' = 2m mod n`. Comme `2m < n`, on retrouve `m = m' // 2`.

## Flag

```
academy{...}
```