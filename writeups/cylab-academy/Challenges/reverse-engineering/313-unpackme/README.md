---
title: "unpackme"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#313"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/313-unpackme.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# unpackme

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/313-unpackme.md) — challenge **#313**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #313 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Reverse engineer this [binary](https://challenge-files.cylabacademy.net/library/1866752fd42f8e5c56036336e3260fc55ecc5a7e2b64539dd0bf48889eb9b03c/unpackme-upx).

## Résolution

Méthode : **UPX + cmp immediat**.

Binaire **UPX** : `upx -d unpackme-upx -o unpacked`. Il demande un nombre ; on trouve `cmp eax,0xb83cb` (754635) dans le desassemblage. Le lancer avec ce nombre donne le flag.

## Flag

```
academy{...}
```