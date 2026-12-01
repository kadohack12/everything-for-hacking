---
title: "C3"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#407"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/407-c3.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# C3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/407-c3.md) — challenge **#407**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #407 · **Résolu le** : 2026-11-23

## Énoncé

> This is the Custom Cyclical Cipher!
>
> Download the ciphertext [here](https://challenge-files.cylabacademy.net/library/fb4743509774955556141c96d067e6eabc71a6b5d566329b2ab0a53c102e9e13/ciphertext).
>
> Download the encoder [here](https://challenge-files.cylabacademy.net/library/fb4743509774955556141c96d067e6eabc71a6b5d566329b2ab0a53c102e9e13/convert.py).
>
> Enclose the flag in our wrapper for submission. If the flag was "example" you
> would submit "academy{...}".

## Résolution

Méthode : **cipher cyclique + selfinput cubique**.

Deux couches. 1) Inverser `convert.py` : le chiffrement fait `lookup2[(lookup1.index(c) - prev) % 40]` ; pour déchiffrer on calcule `cur = (prev + lookup2.index(ch)) % 40` puis `lookup1[cur]`. On obtient un script Python 2 selfinput. 2) Ce script imprime les caractères aux indices cubiques (1, 8, 27, 64...) de lui-même. On applique la même regle au texte.

## Flag

```
academy{...}
```