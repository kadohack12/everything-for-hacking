---
title: "useless"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#384"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/384-useless.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# useless

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/384-useless.md) — challenge **#384**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #384 · **Résolu le** : 2026-11-23

## Énoncé

> There's an interesting script in the user's home directory

## Résolution

Méthode : **man page**.

SSH sur la machine, `ls` montre un script `useless` (calculatrice). Le flag est dans sa **page de manuel** : `man useless`.

## Flag

```
academy{...}
```