---
title: "New Caesar"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#158"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/158-new-caesar.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# New Caesar

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/158-new-caesar.md) — challenge **#158**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #158 · **Résolu le** : 2026-11-23

## Énoncé

> We found a brand new type of encryption, can you break the secret code? (Wrap with academy{})
> cbdabldadbplblcnpfpnpapapecpcn [new_caesar.py](https://challenge-files.cylabacademy.net/library/a4ec3b6aac9c3a1d144a110e0d644cc768354f37cff6a97141bfdfa48b4433f8/new_caesar.py)

## Résolution

Méthode : **base16 + cesar sur 16 caractères**.

La source montre : alphabet limite à `abcdefghijklmnop` (16), `b16_encode` coupe chaque octet en deux nibbles, puis `shift` ajoute la valeur d'une clé d'UN caractère modulo 16. Brute force des 16 clés -> `m` donne `et_tu?_a91448ca`.

## Flag

```
academy{...}
```