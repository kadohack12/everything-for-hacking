---
title: "Tab, Tab, Attack"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#176"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/176-tab-tab-attack.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Tab, Tab, Attack

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/176-tab-tab-attack.md) — challenge **#176**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

**Challenge** : #176

## Énoncé

> Using tab-complete, navigate through the filesystem to find the flag.

**Fichier** : `Addadshashanammu.zip (4 868 o)`

## Résolution

Décompression du zip, parcours de l'arborescence imbriquée, lecture du binaire final : le flag est en clair dedans.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.