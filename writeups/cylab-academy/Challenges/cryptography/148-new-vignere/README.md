---
title: "New Vignere"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#148"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/148-new-vignere.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# New Vignere

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/148-new-vignere.md) — challenge **#148**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #148 · **Résolu le** : 2026-11-24

## Énoncé

> Another slight twist on a classic, see if you can recover the flag. (Wrap with academy{})
> [new_vignere.py](https://challenge-files.cylabacademy.net/library/812a0725cb6c07015bb0db4cdd6760bdd47e63cf9b2ad634fe227017f57b7393/new_vignere.py) emfakcakmklfajnnlpekfpkndlmildnmnnljenfckbalpglfnknaonebfcnodkpe

## Résolution

Méthode : **cryptanalyse par contraintes de format**.

Chiffrement = **b16** (chaque octet encode en deux caractères parmi 16) puis **Vigenere** sur un alphabet de 16 lettres. Le flag ne contient que `abcdef0123456789`, donc chaque position paire du clair b16 vaut `d` ou `g` et chaque position impaire `a`-`j`. Ces contraintes determinant la clé (`bickhknij`, longueur 9) sans brute force exhaustif.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/148/solve.py)