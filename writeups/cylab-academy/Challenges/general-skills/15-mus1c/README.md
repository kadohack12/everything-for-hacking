---
title: "mus1c"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#15"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/15-mus1c.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# mus1c

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/15-mus1c.md) — challenge **#15**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #15 · **Résolu le** : 2026-11-23

## Énoncé

> I wrote you a [song](https://challenge-files.cylabacademy.net/library/d67c9614df4e4d89b88fd6b36560c74a0644cd3ecc3b9c82af762568eb7c875d/mus1c-lyrics.txt). Put it in the academy{} flag format.

## Résolution

Méthode : **programme Rockstar -> ASCII**.

Les paroles sont un programme **Rockstar** : exécute, il emet une suite de nombres ASCII qui se lisent `rrrocknrn0113r`.

## Flag

```
academy{...}
```