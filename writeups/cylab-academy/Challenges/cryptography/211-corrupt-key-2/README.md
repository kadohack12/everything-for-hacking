---
title: "corrupt-key-2"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#211"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/211-corrupt-key-2.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# corrupt-key-2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/211-corrupt-key-2.md) — challenge **#211**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #211 · **Résolu le** : 2026-11-25

## Énoncé

> fichiers picoMini (endpoints de l'instance)

## Résolution

Méthode : **exposition partielle de clé RSA : bits connus de p + n -> Howgrave-Graham/Coppersmith puis déchiffrement**.

La clé privee a été partiellement effacee (champs mis a zero). `openssl asn1parse` montre n et e intacts, d entierement nul, et p partiellement connu. On retrouve p par attaque de petits racines (Howgrave-Graham) sur les bits connus, puis q = n/p, d = e^-1 mod phi, et on déchiffre msg.enc. La version CyLab réutilise le flag de la version picoMini by redpwn.

## Flag

```
picoCTF{...}
```