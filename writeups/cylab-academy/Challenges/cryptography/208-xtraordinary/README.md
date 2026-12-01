---
title: "XtraORdinary"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#208"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/208-xtraordinary.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# XtraORdinary

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/208-xtraordinary.md) — challenge **#208**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #208 · **Résolu le** : 2026-11-23

## Énoncé

> Check out my new, never-before-seen method of encryption! I totally invented it myself. I added so many for loops that I don't even know what it does. It's extraordinarily secure!

## Résolution

Méthode : **XOR avec chaînes connues + clé répétée**.

Le flag est XORe avec une clé secrete, puis avec 10 chaînes connues un nombre aléatoire de fois. Comme XOR est involutif, chaque chaîne compte modulo 2 -> 2^10 combinaisons (32 uniques car les 'ever' sont identiques). Pour chaque candidat, on suppose le préfixe `picoCTF{`, on en deduit une clé périodique (ici `Africa!`, longueur 7) et on déchiffre.

## Flag

```
picoCTF{...}
```