---
title: "Wave a flag"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#170"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/170-wave-a-flag.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Wave a flag

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/170-wave-a-flag.md) — challenge **#170**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

**Challenge** : #170

## Énoncé

> Can you invoke help flags for a tool or binary? This program has extraordinarily helpful information...

**Fichier** : `warm (17 368 o, ELF)`

## Résolution

Binaire ELF téléchargé, `chmod +x`, puis recherche du flag dans la sortie (`--help`). Le flag est imprimé par le programme.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.