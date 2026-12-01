---
title: "PW Crack 2"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#246"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/246-pw-crack-2.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# PW Crack 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/246-pw-crack-2.md) — challenge **#246**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2022

## Énoncé

> Can you crack the password to get the flag?
> Download the password checker [here](https://challenge-files.cylabacademy.net/library/227623e9501e3a811cdf5b1c7a2079f75b2e9ab243364a38830e0a4a2943ce2e/level2.py) and you'll
> need the encrypted [flag](https://challenge-files.cylabacademy.net/library/227623e9501e3a811cdf5b1c7a2079f75b2e9ab243364a38830e0a4a2943ce2e/level2.flag.txt.enc) in the same directory
> too.

**Challenge** : #246

## Résolution

Le mot de passe est construit par concaténation : `chr(0x34)+chr(0x65)+chr(0x63)+chr(0x39)` = `4ec9`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Désobfusquer une expression `chr()` se fait en l'évaluant.