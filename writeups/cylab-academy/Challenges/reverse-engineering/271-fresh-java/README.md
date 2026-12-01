---
title: "Fresh Java"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#271"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/271-fresh-java.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Fresh Java

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/271-fresh-java.md) — challenge **#271**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #271 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Reverse engineer this [Java program](https://challenge-files.cylabacademy.net/library/8a49236ebd176634e844de1f01d33adf9d0185836ef578fd72b168e513a4eabc/KeygenMe.class).

## Résolution

Méthode : **charAt extraits du bytecode**.

`javap -c -p KeygenMe.class` montre une suite de comparaisons `charAt(N) == bipush <valeur>`. On extrait les paires (indice, code ASCII) et on reconstruit la clé de 34 caractères.

## Flag

```
academy{...}
```