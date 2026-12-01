---
title: "Glory of the Garden"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#44"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/44-glory-of-the-garden.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Glory of the Garden

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/44-glory-of-the-garden.md) — challenge **#44**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

## Énoncé

> This file contains more than it seems.
> Get the flag from [garden.jpg](https://challenge-files.cylabacademy.net/library/3c60c5a7f7a8067606c51d4b4b3c7913fae709b11e2f2c7adbc0a0b4cda452ff/garden.jpg).

**Challenge** : #44

## Résolution

`strings -n 8` sur `garden.jpg` : le flag est en clair après les données JPEG.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Les fichiers image ont souvent des données après l'EOI du JPEG.