---
title: "PW Crack 4"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#248"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/248-pw-crack-4.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# PW Crack 4

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/248-pw-crack-4.md) — challenge **#248**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #248 · **Résolu le** : 2026-11-23

## Énoncé

> Can you crack the password to get the flag?
> Download the password checker [here](https://challenge-files.cylabacademy.net/library/b1fecac0629eeb07add3a4371c6449060a0abbbbd461b98cd2b383f66d32fbb0/level4.py) and you'll
> need the encrypted [flag](https://challenge-files.cylabacademy.net/library/b1fecac0629eeb07add3a4371c6449060a0abbbbd461b98cd2b383f66d32fbb0/level4.flag.txt.enc) and the
> [hash](https://challenge-files.cylabacademy.net/library/b1fecac0629eeb07add3a4371c6449060a0abbbbd461b98cd2b383f66d32fbb0/level4.hash.bin) in the same directory too.
>
> There are 100 potential passwords with only 1 being correct. You can find these
> by examining the password checker script.

## Résolution

Méthode : **crack MD5 + XOR**.

Le script compare `md5(password)` à `level4.hash.bin`. En testant les candidats on trouve `ea43`, puis on déchiffre le `.enc` par XOR avec ce mot de passe (clé répétée).

## Flag

```
academy{...}
```