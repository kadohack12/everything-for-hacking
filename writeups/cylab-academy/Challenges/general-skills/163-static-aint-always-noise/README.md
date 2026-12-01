---
title: "Static ain't always noise"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#163"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/163-static-aint-always-noise.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Static ain't always noise

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/163-static-aint-always-noise.md) — challenge **#163**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

## Énoncé

> Can you look at the data in this binary? The bash script might help!
> [static](https://challenge-files.cylabacademy.net/library/62b13fdfc80476be04e35a972b82367cf77538d9327931635d3bb6283a40f86c/static), [ltdis.sh](https://challenge-files.cylabacademy.net/library/62b13fdfc80476be04e35a972b82367cf77538d9327931635d3bb6283a40f86c/ltdis.sh)

**Challenge** : #163

## Résolution

Binaire `static` + script `ltdis.sh` : `strings` sur le binaire remonte le flag.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un binaire « statique » garde ses chaînes en clair.