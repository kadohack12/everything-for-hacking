---
title: "caesar"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#64"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/64-caesar.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# caesar

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/64-caesar.md) — challenge **#64**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #64 · **Résolu le** : 2026-11-23

## Énoncé

> Decrypt this message.
> Message: [message](https://challenge-files.cylabacademy.net/library/eb4325fac37933de66857090e6c78c226267394ccaf5c079ff593e3e33b4b95a/data.enc)

## Résolution

Méthode : **caesar : brute force + score**.

Le fichier contient Déjà la forme `academy{...}` — mais l'interieur est le texte chiffre. Il faut decaler l'interieur : 26 essais, score par mots anglais (`the`, `caesar`, ...). Shift 19 donne `crossingtherubicon`.

## Flag

```
academy{...}
```