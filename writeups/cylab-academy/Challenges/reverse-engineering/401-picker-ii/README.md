---
title: "Picker II"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#401"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/401-picker-ii.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Picker II

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/401-picker-ii.md) — challenge **#401**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #401 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out how this program works to get the flag?

## Résolution

Méthode : **contournement du filtre par concaténation**.

Le filtre `if 'win' in user_input` bloque le littoral. On passe `globals()['w'+'in']` : la chaîne 'win' n'apparait jamais dans l'entrée, mais l'evaluation produit bien `win()`.

## Flag

```
academy{...}
```