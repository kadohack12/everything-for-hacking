---
title: "repetitions"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#371"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/371-repetitions.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# repetitions

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/371-repetitions.md) — challenge **#371**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #371 · **Résolu le** : 2026-11-23

## Énoncé

> Can you make sense of this file?
> Download the file [here](https://challenge-files.cylabacademy.net/library/3e04c9f11ecb43e2f1699c5ff08e1b555cf005f0e2114ad47a4607bfb5c8016f/enc_flag).

## Résolution

Méthode : **base64 iteratif**.

Le fichier contient du base64 encode plusieurs fois de suite : decoder en boucle jusqu'a obtenir le flag.

## Flag

```
academy{...}
```