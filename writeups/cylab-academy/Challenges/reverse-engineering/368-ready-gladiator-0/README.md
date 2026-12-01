---
title: "Ready Gladiator 0"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#368"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/368-ready-gladiator-0.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Ready Gladiator 0

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/368-ready-gladiator-0.md) — challenge **#368**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #368 · **Résolu le** : 2026-11-23

## Énoncé

> Can you make a CoreWars warrior that always loses, no ties?

## Résolution

Méthode : **warrior suicide**.

CoreWars : l'adversaire est l'Imp. Pour perdre a coup sur sans match nul, on soumet un warrior `dat 0,0` qui se detruit à la première instruction. Le serveur attend le code puis `end`.

## Flag

```
academy{...}
```