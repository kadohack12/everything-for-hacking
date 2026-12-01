---
title: "2warm"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#86"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/86-2warm.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# 2warm

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/86-2warm.md) — challenge **#86**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #86

## Énoncé

> Can you convert the number 42 (base 10) to binary (base 2)?

**Entrée** : —

## Résolution

`bin(42)` → `0b101010` → on retire le préfixe : **101010**.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Attention : le format attendu ne contient pas le préfixe `0b`.