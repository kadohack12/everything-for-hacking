---
title: "Picker I"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#400"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/400-picker-i.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Picker I

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/400-picker-i.md) — challenge **#400**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #400 · **Résolu le** : 2026-11-23

## Énoncé

> This service can provide you with a random number, but can it do anything else?

## Résolution

Méthode : **eval(user_input+'()')**.

Le programme fait `eval(user_input + '()')`. Il suffit de taper `win` pour appeler la fonction qui affiche le flag (en hex, a decoder).

## Flag

```
academy{...}
```