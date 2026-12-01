---
title: "binhexa"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#404"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/404-binhexa.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# binhexa

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/404-binhexa.md) — challenge **#404**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #404 · **Résolu le** : 2026-11-23

## Énoncé

> How well can you perfom basic binary operations?

## Résolution

Méthode : **opérations binaires interactives**.

Service nc : deux nombres binaires, 6 opérations. Pour les decalages la phrase dit **quel** nombre est décale. Après les 6 opérations, le service demande le resultat final **en hexadécimal** — une 7e réponse a ne pas oublier.

## Flag

```
academy{...}
```