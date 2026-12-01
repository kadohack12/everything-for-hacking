---
title: "what's a net cat?"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#34"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/34-whats-a-net-cat.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# what's a net cat?

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/34-whats-a-net-cat.md) — challenge **#34**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #34

## Énoncé

> Using netcat (nc) is going to be pretty important. Can you connect to `chatelaine.cylabacademy.net` at port `20325` to get the flag?

**Entrée** : service TCP (endpoint fourni au démarrage)

## Résolution

`nc chatelaine.cylabacademy.net 20325` → le service renvoie directement le flag.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

`nc` est l'outil de base : `nc host port` puis lecture. Toujours fermer stdin (`< /dev/null`) en script.