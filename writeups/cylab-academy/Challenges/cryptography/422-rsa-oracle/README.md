---
title: "rsa_oracle"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#422"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/422-rsa-oracle.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# rsa_oracle

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/422-rsa-oracle.md) — challenge **#422**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #422 · **Résolu le** : 2026-11-23

## Énoncé

> Can you abuse the oracle?
>
> An attacker was able to intercept communications between a bank and a fintech company. They managed to get the [message](https://challenge-files.cylabacademy.net/library/0d44678c5a09bacc6d0ff4226f7ed3e66bc9f62c37de7a58fc588bad8eb76f88/secret.enc) (ciphertext) and the [password](https://challenge-files.cylabacademy.net/library/0d44678c5a09bacc6d0ff4226f7ed3e66bc9f62c37de7a58fc588bad8eb76f88/password.enc) that was used to encrypt the message.

## Résolution

Méthode : **oracle RSA + blindage + openssl**.

L'oracle expose E (chiffrer) et D (déchiffrer) mais **refuse** le chiffre du mot de passe. Étape 1 : récupérer `n` en chiffrant `2` et `3` — l'oracle encode l'entrée en bytes (donc m=0x32 et 0x33), et `n = gcd(50^65537 - c2, 51^65537 - c3)`. Étape 2 : blindage multiplicatif `c' = c * 2^e mod n`, l'oracle rend `2m`, on divise. Étape 3 : le mot de passe obtenu déchiffre `secret.enc` (OpenSSL `Salted__`) avec `openssl enc -d -aes-256-cbc` **sans** `-pbkdf2`.

## Flag

```
academy{...}
```