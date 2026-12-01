---
title: "Easy Peasy"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#125"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/125-easy-peasy.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Easy Peasy

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/125-easy-peasy.md) — challenge **#125**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #125 · **Résolu le** : 2026-11-23

## Énoncé

> A one-time pad is unbreakable, but can you manage to recover the flag? (Wrap with academy{})

## Résolution

Méthode : **OTP a compteur : retour a zero du keystream**.

`otp.py` utilise une clé de 50000 octets et un compteur `key_location`. Après le flag (32 octets), le compteur demarre a 32. En envoyant **49968 octets** on force `stop = 50000` -> `stop % KEY_LEN = 0` : le compteur revient a zero. La requête suivante réutilise donc `kf[0:32]`, la portion qui a chiffre le flag. On chiffre un texte connu et on XOR. Vérification par ancrage : envoyer 8 octets, retrouver ce keystream dans une fenetre de 50000 octets confirme le décalage exact.

## Flag

```
academy{...}
```