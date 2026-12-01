---
title: "PW Crack 1"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#245"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/245-pw-crack-1.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# PW Crack 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/245-pw-crack-1.md) — challenge **#245**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2022

## Énoncé

> Can you crack the password to get the flag?
> Download the password checker [here](https://challenge-files.cylabacademy.net/library/8bd8366ce732391ec41228eae748ee97bdcbba4e83438e196e6d8b4ecda2c224/level1.py) and you'll
> need the encrypted [flag](https://challenge-files.cylabacademy.net/library/8bd8366ce732391ec41228eae748ee97bdcbba4e83438e196e6d8b4ecda2c224/level1.flag.txt.enc) in the same
> directory too.

**Challenge** : #245

## Résolution

Lecture de `level1.py` : le mot de passe `8713` est en clair dans le test. Exécution avec ce mot de passe.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Le vérificateur contient le secret : lire le source avant de brute-forcer.