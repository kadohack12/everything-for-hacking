---
title: "strings it"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#37"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/37-strings-it.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# strings it

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/37-strings-it.md) — challenge **#37**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

## Énoncé

> Can you find the flag in [file](https://challenge-files.cylabacademy.net/library/badce1db694f2fe71ecd915ef2eeb78d799c90b1bc230960ce03ef0074573616/strings) without running it?

**Challenge** : #37

## Résolution

`strings -n 6` sur le binaire puis grep du motif de flag.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

`strings` révèle le texte lisible sans exécuter le binaire.