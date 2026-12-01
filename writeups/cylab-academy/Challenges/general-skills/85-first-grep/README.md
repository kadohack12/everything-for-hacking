---
title: "First Grep"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#85"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/85-first-grep.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# First Grep

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/85-first-grep.md) — challenge **#85**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #85

## Énoncé

> Can you find the flag in the file?

**Fichier** : `file (14 546 o)`

## Résolution

`grep -a` du motif de flag dans le fichier (le fichier n'est pas du texte pur, d'où `-a`).

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.