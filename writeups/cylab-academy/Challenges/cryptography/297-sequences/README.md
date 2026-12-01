---
title: "Sequences"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#297"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/297-sequences.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Sequences

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/297-sequences.md) — challenge **#297**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #297 · **Résolu le** : 2026-11-24

## Énoncé

> I wrote this linear recurrence function, can you figure out how to make it run
> fast enough and get the flag?
> Download the code here [sequences.py](https://challenge-files.cylabacademy.net/library/45d82e383fd50225799f78790618dca400da46d59748762e022b12e4aafaebd3/sequences.py)
>
> Note that even an efficient solution might take several seconds to run. If your
> solution is taking several minutes, then you may need to reconsider your
> approach.

## Résolution

Méthode : **exponentiation matricielle**.

La fonction est une **recurrence lineaire d'ordre 4** ; calculer m(2e7) par memoisation explose la pile. On utilise la matrice compagnon 4x4 et l'exponentiation rapide modulo 10^10000 (O(log n) multiplications). Le MD5 du resultat valide la réponse, puis la clé SHA-256 déchiffre le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/297/solve.py)