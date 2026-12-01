---
title: "Quantum Scrambler"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#479"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/479-quantum-scrambler.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Quantum Scrambler

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/479-quantum-scrambler.md) — challenge **#479**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #479 · **Résolu le** : 2026-11-23

## Énoncé

> We invented a new cypher that uses "quantum entanglement" to encode the flag. Do
> you have what it takes to decode it?

## Résolution

Méthode : **inversion tracee du scramble**.

`scramble(L)` fait `A[i-2] += A.pop(i-1)` puis `A[i-1].append(A[:i-2])` : les slices ajoutees creent des copies imbriquees qui font exploser la taille. Pour inverser, il faut tracer chaque opération pendant un scramble factice de même longueur (les longueurs ne dependent pas des valeurs), puis rejouer les opérations à l'envers : retirer le slice ajoute, puis re-inserer les n elements poppes à la position i-1.

## Flag

```
academy{...}
```