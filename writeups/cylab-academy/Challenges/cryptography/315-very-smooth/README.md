---
title: "Very Smooth"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#315"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/315-very-smooth.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Very Smooth

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/315-very-smooth.md) — challenge **#315**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #315 · **Résolu le** : 2026-11-23

## Énoncé

> Forget safe primes... Here, we like to live life dangerously... >:)
> - [gen.py](https://challenge-files.cylabacademy.net/library/196f6e0d60a026ece6c2713a163cac263c8492aaa0173803ff2a9aace97870d4/gen.py)
> - [output.txt](https://challenge-files.cylabacademy.net/library/196f6e0d60a026ece6c2713a163cac263c8492aaa0173803ff2a9aace97870d4/output.txt)

## Résolution

Méthode : **Pollard p-1**.

`p-1` est compose de facteurs premiers de **16 bits** alors que `q-1` utilise des facteurs de 17 bits. Un Pollard p-1 avec borne B = 2^16 couvre p-1 mais pas q-1 : `gcd(2^M - 1, n)` donne p.

## Flag

```
academy{...}
```