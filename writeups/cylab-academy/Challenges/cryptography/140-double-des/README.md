---
title: "Double DES"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#140"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/140-double-des.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Double DES

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/140-double-des.md) — challenge **#140**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #140 · **Résolu le** : 2026-11-23

## Énoncé

> I wanted an encryption service that's more secure than regular DES, but not as slow as 3DES... The flag is not in standard format.

## Résolution

Méthode : **meet-in-the-middle sur 2DES**.

Les clés sont des nombres a **6 chiffres** (10^6 possibilites). Attaque **meet-in-the-middle** : on chiffre un bloc clair connu avec les 10^6 clés k1, on stocke le resultat, puis on déchiffre le bloc chiffre avec les 10^6 clés k2 et on cherche une collision. Le flag n'est pas au format standard (simple hex).

## Flag

```
b8877408ec959ddfda7726f4986b52f5
```