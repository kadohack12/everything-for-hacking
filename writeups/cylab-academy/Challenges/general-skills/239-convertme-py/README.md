---
title: "convertme.py"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#239"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/239-convertme.py.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# convertme.py

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/239-convertme.py.md) — challenge **#239**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2022

## Énoncé

> Run the Python script and convert the given number from decimal to binary to
> get the flag.
> [Download Python script](https://challenge-files.cylabacademy.net/library/d507213597114cdf0943d7f7c585eab624e16586a7cdcb88229fd24c143128a1/convertme.py)

**Challenge** : #239

## Résolution

Script exécuté en interactif : il demande la conversion d'un nombre aléatoire en binaire, réponse calculée avec `bin(n)[2:]`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Automatiser l'interactif : tubes binaires, sans quoi Windows traduit `\n` en `\r\n` et casse la saisie.