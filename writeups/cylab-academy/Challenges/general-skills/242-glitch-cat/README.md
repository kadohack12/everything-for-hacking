---
title: "Glitch Cat"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#242"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/242-glitch-cat.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Glitch Cat

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/242-glitch-cat.md) — challenge **#242**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #242 · **Résolu le** : 2026-11-23

## Énoncé

> Our flag printing service has started glitching!

## Résolution

Méthode : **eval de l'expression Python**.

Le service renvoie `'academy{...}'` : ce n'est pas le flag mais une **expression Python**. Il faut l'evaluer (avec `chr` disponible) pour obtenir le flag.

## Flag

```
academy{...}
```