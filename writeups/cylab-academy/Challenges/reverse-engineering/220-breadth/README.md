---
title: "breadth"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#220"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/220-breadth.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# breadth

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/220-breadth.md) — challenge **#220**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #220 · **Résolu le** : 2026-11-24

## Énoncé

> Surely this is what people mean when they say "horizontal scaling," right?
> TOP SECRET INFO:
> Our operatives managed to exfiltrate an in-development version of this
> challenge, where the function with the real flag had a mistake in it. Can
> you help us get the flag?

## Résolution

Méthode : **diff de deux binaires (v1/v2)**.

`breadth.v1` et `breadth.v2` font 2605312 octets et ne different que de **36 octets**. Un build-id, un octet dans une chaîne de version, et surtout 14 octets de code dans `fcnkKTQpF` (0x95040) : v1 fait `mov eax,0xd037803a; cmp rdx,rax` (comparaison toujours fausse) alors que v2 fait `cmp rax,0x41bc73e`, la valeur qu'il vient de stocker. La version `v2` passe donc le test et `puts` affiche le flag. Le binaire contient des centaines de faux flags `picoCTF{...}` : il faut lire celui référence par le `puts` de la fonction corrigee (offset fichier 0x155ef8), pas chercher avec `strings`.

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/220/solve.py)