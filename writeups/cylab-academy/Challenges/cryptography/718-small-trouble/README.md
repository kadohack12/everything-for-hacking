---
title: "Small Trouble"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#718"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/718-small-trouble.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Small Trouble

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/718-small-trouble.md) — challenge **#718**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #718 · **Résolu le** : 2026-11-23

## Énoncé

> Everything seems secure; strong numbers, familiar parameters but something small might ruin it all. Can you recover the message?
> Download the [message](https://challenge-files.cylabacademy.net/library/f38c357a8331785ca63ae8e6e36d20e6f8160839a03dc3bdb28e6dcaee33e15f/message.txt). And source [code](https://challenge-files.cylabacademy.net/library/f38c357a8331785ca63ae8e6e36d20e6f8160839a03dc3bdb28e6dcaee33e15f/encryption.py)

## Résolution

Méthode : **d petit -> Wiener**.

`d = getPrime(256)` avec des premiers de 1048 bits : `d < n^0.25`, donc l'**attaque de Wiener** s'applique (fraction continue de e/n, test des convergentes).

## Flag

```
academy{...}
```