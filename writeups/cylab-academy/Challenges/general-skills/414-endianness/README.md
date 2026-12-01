---
title: "endianness"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#414"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/414-endianness.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# endianness

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/414-endianness.md) — challenge **#414**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #414 · **Résolu le** : 2026-11-23

## Énoncé

> Know of little and big endian?
>
> [Source](https://challenge-files.cylabacademy.net/library/d0e5a23c583ee9bba2ad6da69bfd03b5b5204fd956cac139a9a587116e653240/flag.c)

## Résolution

Méthode : **conversion little/big endian**.

Service nc : il donne un mot de 5 lettres, demande sa representation **little endian** (octets en ordre inverse, hex) puis **big endian** (hex dans l'ordre). `''.join(f'{ord(c):02X}' for c in reversed(word))` puis sans `reversed`.

## Flag

```
academy{...}
```