---
title: "Bbbbloat"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#255"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/255-bbbbloat.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Bbbbloat

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/255-bbbbloat.md) — challenge **#255**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #255 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Reverse engineer this [binary](https://challenge-files.cylabacademy.net/library/797bac900bf1cc3c89e751bd6e171896ab95b4527c97f9a7879276bba5661f80/bbbbloat).

## Résolution

Méthode : **cmp immediat dans le desassemblage**.

Le binaire demande un nombre. En desassemblant après le `scanf`, on trouve `cmp eax,0x86187` : c'est le nombre favori (549255). Il imprime alors le flag.

## Flag

```
academy{...}
```