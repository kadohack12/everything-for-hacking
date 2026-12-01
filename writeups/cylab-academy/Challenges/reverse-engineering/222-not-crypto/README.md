---
title: "not crypto"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#222"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/222-not-crypto.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# not crypto

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/222-not-crypto.md) — challenge **#222**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #222 · **Résolu le** : 2026-11-24

## Énoncé

> there's crypto in here but the challenge is not crypto... 🤔

## Résolution

Méthode : **hook LD_PRELOAD sur memcmp**.

Le binaire chiffre l'input (AES) puis compare avec `memcmp` au flag déchiffre present en mémoire. Pas besoin de casser l'AES : on intercepte `memcmp` avec un `LD_PRELOAD` qui logue les deux buffers. `n=64` et le premier argument est le flag en clair. `gdb -nx` seul tombait sur les memcmp du loader dynamique (comparaisons de version `GLIBC_2.2.5`), d'ou l'interet du hook qui ne filtre que les comparaisons >= 16 octets.

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.sh`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/222/solve.sh)