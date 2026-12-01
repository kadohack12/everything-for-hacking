---
title: "scrambled-bytes"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#206"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/206-scrambled-bytes.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# scrambled-bytes

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/206-scrambled-bytes.md) — challenge **#206**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #206 · **Résolu le** : 2026-11-24

## Énoncé

> I sent my secret flag over the wires, but the bytes got all mixed up!

## Résolution

Méthode : **seed PRNG + inversion de shuffle**.

`send.py` fait `random.seed(int(time()))`, **shuffle** le fichier, puis envoie chaque octet dans un paquet UDP : port source = `randrange(65536)`, charge = `octet ^ randrange(256)`. Le pcapng contient les paquets (dupliques 2x par la capture). On brute-force le seed autour de l'horodatage du premier paquet en comparant les ports source (6 suffisent), puis on rejoue le PRNG pour annuler le XOR et on **inverse le shuffle** (les swaps se rejouent en ordre inverse, avec `i = N-1-idx`). Le fichier reconstruit est un PNG contenant le flag.

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/206/solve.py)