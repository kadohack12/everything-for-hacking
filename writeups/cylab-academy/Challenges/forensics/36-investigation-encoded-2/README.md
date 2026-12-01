---
title: "investigation_encoded_2"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#36"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/36-investigation-encoded-2.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# investigation_encoded_2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/36-investigation-encoded-2.md) — challenge **#36**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #36 · **Résolu le** : 2026-11-25

## Énoncé

> no_auth_mistery + investigation-encoded-2-output (56 octets)

## Résolution

Méthode : **code Huffman maison : secret 71 o + indexTable (bornes de bits par symbole)**.

Binaire PIE 64 bits avec `secret` (0x1300, 71 octets) et **`indexTable`** (0x1360, 152 octets = 38 int32) - attention, la table ne s'appelle PAS `matrix` ici, ce qui m'avait fait conclure a tort qu'elle etait absente. Contrairement au challenge 47 (paires (len, offset)), `indexTable` contient ici des **bornes de bits** : pour le symbole `ns`, les bits sont `getValue(i)` pour i dans [indexTable[ns], indexTable[ns+1]), avec `getValue(i) = (secret[i/8] >> (7 - i%8)) & 1`. 37 symboles = 26 lettres + 10 chiffres + espace. La normalisation de l'encodeur (lue dans `encode`) est : minuscule, espace -> 0x85, chiffre -> +0x4b, puis `index = (c + 0x12) mod 36` (la division par 36 se reconnait au magic 0x38e38e39 avec un décalage de 3). Il faut donc inverser cette permutation : `c = (ns - 18) mod 36`, avec c<26 -> lettre, sinon chiffre, et ns=36 -> espace. En decodant les 56 octets de sortie (flux de bits MSB-first) par plus-long-préfixe, on obtient `t1m3f1i3500000000000a8bbc8ed` (29 symboles). **Le flag est cette chaîne BRUTE, sans wrapper academy{}** - mes tentatives avec `academy{...}` ont toutes été refusees, alors que la chaîne nue est acceptee. Les 10 zeros centraux sont de vrais caractères, pas du padding.

## Flag

```
t1m3f1i3500000000000a8bbc8ed
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/36/solve.py)