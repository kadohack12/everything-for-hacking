---
title: "Ready Gladiator 1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#369"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/369-ready-gladiator-1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Ready Gladiator 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/369-ready-gladiator-1.md) — challenge **#369**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #369 · **Résolu le** : 2026-11-23

## Énoncé

> Can you make a CoreWars warrior that wins?

## Résolution

Méthode : **Dwarf bomber**.

CoreWars contre l'Imp (`mov 0,1`). Le **Dwarf** (`add #4,3 / mov 2,@2 / jmp -2`) bombe la mémoire par pas de 4 et finit par toucher l'Imp : 24 victoires sur 100, suffisant pour valider le challenge.

## Flag

```
academy{...}
```