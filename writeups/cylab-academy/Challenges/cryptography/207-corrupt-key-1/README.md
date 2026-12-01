---
title: "corrupt-key-1"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#207"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/207-corrupt-key-1.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# corrupt-key-1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/207-corrupt-key-1.md) — challenge **#207**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #207 · **Résolu le** : 2026-11-25

## Énoncé

> fichiers picoMini (endpoints de l'instance)

## Résolution

Méthode : **récupération de clé RSA : n et e intacts, d nul, p partiellement efface -> FactorDB / Coppersmith**.

`openssl asn1parse` sur private.key révèle n (1024 bits) et e=65537 intacts, d entierement a zero et p dont la moitie basse est effacee. En extrayant n on peut le factoriser (FactorDB) ou retrouver p par Coppersmith sur les bits connus, puis reconstruire d et déchiffrer msg.enc (128 octets).

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/207/solve.py)