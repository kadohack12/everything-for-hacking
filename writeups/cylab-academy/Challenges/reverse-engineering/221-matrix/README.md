---
title: "MATRIX"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#221"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/221-matrix.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# MATRIX

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/221-matrix.md) — challenge **#221**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #221 · **Résolu le** : 2026-11-24

## Énoncé

> nc mars.cylabacademy.net 31259

## Résolution

Méthode : **VM custom + BFS labyrinthe**.

Le binaire est une **VM a pile** faite main : un dispatch sur un octet d'opcode, avec deux piles (principale + alt), des sauts conditionnels, et GETCHAR/PUTCHAR. Le bytecode embarque un **labyrinthe** : `#` murs, `^` gagne de la vie, `v` en perd, `$` sortie, et 5 checkpoints vérifient que le compteur de vie >= 5. Le chemin le plus court geometriquement échoue car il saute les `^`. Chemin valide de 63 coups : `rrrrrlrlrlrlrllddddddlddrrddrrrrdddrruuuruuuuuuurrddddddddlddrd`. Le flag n'est pas dans le binaire : il est lu depuis `flag.txt` sur le serveur, donc il faut l'envoyer à l'instance nc.

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/221/solve.py)