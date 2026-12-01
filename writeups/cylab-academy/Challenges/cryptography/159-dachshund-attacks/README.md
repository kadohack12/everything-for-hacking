---
title: "Dachshund Attacks"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#159"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/159-dachshund-attacks.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Dachshund Attacks

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/159-dachshund-attacks.md) — challenge **#159**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #159 · **Résolu le** : 2026-11-23

## Énoncé

> What if $$d$$ is too small?

## Résolution

Méthode : **attaque de Wiener sur petit d**.

`d` est trop petit pour RSA : on developpe `e/n` en **fraction continue** et on teste chaque convergente `k/d`. Si `(e*d-1) % k == 0`, alors `phi = (e*d-1)/k`, `p+q = n - phi + 1`, et le discriminant `isqrt((p+q)^2 - 4n)` donne p et q. **Piege** : le service génère un nouveau triplet a CHAQUE connexion — il faut lire e, n et c dans la même session, sinon on déchiffre du bruit.

## Flag

```
academy{...}
```