---
title: "b00tl3gRSA2"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#2"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/2-b00tl3grsa2.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# b00tl3gRSA2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/2-b00tl3grsa2.md) — challenge **#2**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #2 · **Résolu le** : 2026-11-23

## Énoncé

> In RSA d is a lot bigger than e, why don't we use d to encrypt instead of e?

## Résolution

Méthode : **e et d inverses**.

Le service affiche un `e` de 1024 bits : c'est en realite **d**. Le vrai exposant public est petit. On essaie `pow(c, 3/5/17/257/65537, n)` : **65537** donne le flag.

## Flag

```
academy{...}
```