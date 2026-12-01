---
title: "basic-mod2"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#254"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/254-basic-mod2.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# basic-mod2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/254-basic-mod2.md) — challenge **#254**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #254 · **Résolu le** : 2026-11-23

## Énoncé

> A new modular challenge!
> Download the message [here](https://challenge-files.cylabacademy.net/library/8493f8b1c07d84e858fa52d3dacdc63752275286da7a30b69fab36993eafb5ea/message.txt).
>
> Take each number mod 41 and find the modular inverse for the result. Then map
> to the following character set: 1-26 are the alphabet, 27-36 are the decimal
> digits, and 37 is an underscore.
>
> Wrap your decrypted message in the academy flag format
> (i.e. `academy{...}`)

## Résolution

Méthode : **mod 41 + inverse modulaire**.

Chaque nombre mod 41, puis on prend l'**inverse modulaire** (`pow(r,-1,41)`), puis mapping : 1-26 -> A-Z, 27-36 -> chiffres, 37 -> `_`. L'inverse est l'étape que tout le monde oublie.

## Flag

```
academy{...}
```