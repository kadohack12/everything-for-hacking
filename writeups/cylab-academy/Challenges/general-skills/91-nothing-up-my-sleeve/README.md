---
title: "Nothing Up My Sleeve"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#91"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/91-nothing-up-my-sleeve.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Nothing Up My Sleeve

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/91-nothing-up-my-sleeve.md) — challenge **#91**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #91 · **Résolu le** : 2026-11-24

## Énoncé

> Let's check that your internet connection is working. This flag is 'in-the-clear', I promise!
>
> Download [flag.txt](https://challenge-files.cylabacademy.net/library/7a2d73afcf61879089df15c526cb7c833947dd7fa6aeb074eeacf4eb6a5ce096/flag.txt)

## Résolution

Méthode : **telechargement direct**.

Le fichier `flag.txt` est servi en clair sur le CDN : il suffit de le telecharger.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/91/solve.py)