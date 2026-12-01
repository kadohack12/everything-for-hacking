---
title: "Collaborative Development"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#410"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/410-collaborative-development.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Collaborative Development

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/410-collaborative-development.md) — challenge **#410**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #410 · **Résolu le** : 2026-11-23

## Énoncé

> My team has been working very hard on new features for our flag printing program! I wonder how they'll work together?
>
> You can download the challenge files here:
>
> - [challenge.zip](https://challenge-files.cylabacademy.net/library/39ef02ffbc2e61ad2188b7eef96c2cbf21f71c9512f32ed708e06d6a9c56fd4b/challenge.zip)

## Résolution

Méthode : **branches git**.

Le depot a trois branches `feature/part-1/2/3`. Chacune contient un morceau du flag dans `flag.py`. `git checkout -f <branche>` (le -f est nécessaire, des modifs locales bloquent le checkout) puis concaténer les trois.

## Flag

```
academy{...}
```