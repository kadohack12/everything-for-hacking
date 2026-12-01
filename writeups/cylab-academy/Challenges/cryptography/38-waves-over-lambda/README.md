---
title: "waves over lambda"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#38"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/38-waves-over-lambda.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# waves over lambda

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/38-waves-over-lambda.md) — challenge **#38**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #38 · **Résolu le** : 2026-11-24

## Énoncé

> We made a lot of substitutions to encrypt this. Can you decrypt it?

## Résolution

Méthode : **cryptanalyse par substitution**.

Le service envoie un texte chiffre par substitution monoalphabetique (clé differente à chaque connexion). La première ligne, une fois decodee, donne « congrats here is your flag - ... ». Le flag n'est pas au format habituel.

## Flag

```
frequency_is_c_over_lambda_rhvrfbtyhv
```