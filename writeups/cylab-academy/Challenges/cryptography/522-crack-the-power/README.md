---
title: "Crack the Power"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#522"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/522-crack-the-power.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Crack the Power

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/522-crack-the-power.md) — challenge **#522**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #522 · **Résolu le** : 2026-11-23

## Énoncé

> We received an encrypted message. The modulus is built from primes large enough that factoring them isn’t an option, at least not today. See if you can make sense of the numbers and reveal the flag.
> Download the [message](https://challenge-files.cylabacademy.net/library/045cb85019ff34b1046bdea29511114f0f635e533109dc1b88bb3bc42b39658d/message.txt).

## Résolution

Méthode : **racine e-ieme exacte**.

`e = 20` et le message est court : `m^20` reste **plus petit que n**, donc on peut prendre la racine 20-ieme entiere de `c` directement, sans factoriser n.

## Flag

```
academy{...}
```