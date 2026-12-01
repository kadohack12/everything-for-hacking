---
title: "packer"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#421"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/421-packer.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# packer

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/421-packer.md) — challenge **#421**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #421 · **Résolu le** : 2026-11-23

## Énoncé

> Reverse this linux executable?
>
> [binary](https://challenge-files.cylabacademy.net/library/41031ff5dea80688db22b2a9cf75b4e8cfee92b35d3e107a6cb324126c7cc312/out)

## Résolution

Méthode : **upx -d puis strings hex**.

Le binaire est **UPX** : `upx -d out -o out.unpacked` le depaquette. Dans le binaire decompresse, le message de succes contient le flag en **hexadécimal** : `61636164656d797b...` se decode directement.

## Flag

```
academy{...}
```