---
title: "Warmed Up"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#58"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/58-warmed-up.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Warmed Up

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/58-warmed-up.md) — challenge **#58**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #58

## Énoncé

> What is 0x3D (base 16) in decimal (base 10)?

**Entrée** : —

## Résolution

Conversion directe : `int('3D', 16)` → **61**. Le hint confirme le format `academy{...}`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Les conversions de base sont la porte d'entrée : hex → décimal, décimal → binaire, hex → ASCII.