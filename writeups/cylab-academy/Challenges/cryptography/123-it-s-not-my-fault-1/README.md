---
title: "It's Not My Fault 1"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#123"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/123-it-s-not-my-fault-1.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# It's Not My Fault 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/123-it-s-not-my-fault-1.md) — challenge **#123**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #123 · **Résolu le** : 2026-11-25

## Énoncé

> fichier du challenge

## Résolution

Méthode : **attaque par reseau (lattice) sur un RSA avec exposant petit et message court**.

RSA avec un exposant d'chiffrement faible et un message court : le chiffre peut être vu comme une combinaison lineaire de petits multiples du message. La résolution classique est une reduction de reseau (LLL) sur le treillis construit à partir de (e, n) et des chiffres. Technique : attaque par reseau (lattice) sur un RSA avec exposant petit et message court.

## Flag

```
academy{...}
```