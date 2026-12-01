---
title: "PW Crack 3"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#247"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/247-pw-crack-3.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# PW Crack 3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/247-pw-crack-3.md) — challenge **#247**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #247 · **Résolu le** : 2026-11-23

## Énoncé

> Can you crack the password to get the flag?
> Download the password checker [here](https://challenge-files.cylabacademy.net/library/2b741086a592ccabd501acc798dfc974c0193e71c166b3addef3f87a6e572943/level3.py) and you'll
> need the encrypted [flag](https://challenge-files.cylabacademy.net/library/2b741086a592ccabd501acc798dfc974c0193e71c166b3addef3f87a6e572943/level3.flag.txt.enc) and the
> [hash](https://challenge-files.cylabacademy.net/library/2b741086a592ccabd501acc798dfc974c0193e71c166b3addef3f87a6e572943/level3.hash.bin) in the same directory too.
>
> There are 7 potential passwords with 1 being correct. You can find these by
> examining the password checker script.

## Résolution

Méthode : **crack MD5 + XOR**.

Le script compare `md5(password)` à `level3.hash.bin`. En testant les candidats on trouve `a9de`, puis on déchiffre le `.enc` par XOR avec ce mot de passe (clé répétée).

## Flag

```
academy{...}
```