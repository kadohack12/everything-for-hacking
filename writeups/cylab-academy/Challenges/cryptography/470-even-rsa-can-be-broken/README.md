---
title: "EVEN RSA CAN BE BROKEN???"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#470"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/470-even-rsa-can-be-broken.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# EVEN RSA CAN BE BROKEN???

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/470-even-rsa-can-be-broken.md) — challenge **#470**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #470 · **Résolu le** : 2026-11-23

## Énoncé

> This service provides you an encrypted flag. Can you decrypt it with just N & e?

## Résolution

Méthode : **N pair -> p=2**.

Le service donne N, e et le chiffre. **N est pair** : donc p=2 et q=N/2. `phi=(2-1)(q-1)`, `d=e^-1 mod phi`, `m=c^d mod N`. Aucune factorisation nécessaire.

## Flag

```
academy{...}
```