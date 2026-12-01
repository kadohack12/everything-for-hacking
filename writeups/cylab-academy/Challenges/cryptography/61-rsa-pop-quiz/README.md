---
title: "rsa-pop-quiz"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#61"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/61-rsa-pop-quiz.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# rsa-pop-quiz

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/61-rsa-pop-quiz.md) — challenge **#61**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #61 · **Résolu le** : 2026-11-23

## Énoncé

> Class, take your seats! It's PRIME-time for a quiz...

## Résolution

Méthode : **quiz RSA interactif**.

Service nc qui pose 8 questions RSA. Il faut répondre Y/N puis la valeur : `n = p*q`, `totient = (p-1)(q-1)`, `d = e^-1 mod phi`, `c = m^e mod n`, `m = c^d mod n` (factorisation triviale). Réponses N quand l'énoncé ne donne pas assez d'information (ex: p à partir de n et e seuls). A la fin, le service dit de convertir la dernière réponse en hex puis ASCII.

## Flag

```
academy{...}
```