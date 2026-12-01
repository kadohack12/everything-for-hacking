---
title: "HashingJobApp"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#243"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/243-hashingjobapp.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# HashingJobApp

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/243-hashingjobapp.md) — challenge **#243**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #243 · **Résolu le** : 2026-11-23

## Énoncé

> If you want to hash with the best, beat this test!

## Résolution

Méthode : **service reseau : md5 interactif**.

Le service demande de hasher en MD5 une chaîne entre quotes, plusieurs fois de suite. Boucle : lire la chaîne, calculer `hashlib.md5().hexdigest()`, répondre.

## Flag

```
academy{...}
```