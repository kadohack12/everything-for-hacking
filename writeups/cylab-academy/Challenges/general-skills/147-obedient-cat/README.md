---
title: "Obedient Cat"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#147"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/147-obedient-cat.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Obedient Cat

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/147-obedient-cat.md) — challenge **#147**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

**Challenge** : #147

## Énoncé

> This file has a flag in plain sight (aka "in-the-clear").

**Fichier** : `flag (34 o)`

## Résolution

Téléchargement du fichier `flag` puis lecture brute : le flag est le contenu même du fichier.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.