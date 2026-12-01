---
title: "Serpentine"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#251"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/251-serpentine.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Serpentine

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/251-serpentine.md) — challenge **#251**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #251 · **Résolu le** : 2026-11-23

## Énoncé

> Find the flag in the Python script!
> [Download Python script](https://challenge-files.cylabacademy.net/library/5cb6e7ec1292ddc3129e08a71c9e79b3cf1aac310ad9656a27b904aac92651cf/serpentine.py)

## Résolution

Méthode : **str_xor avec clé enkidu**.

Le script definit `flag_enc` comme une concaténation de `chr(0x..)`. La fonction `print_flag()` fait `str_xor(flag_enc, 'enkidu')` : XOR caractère par caractère avec la clé répétée. On peut l'evaluer et déchiffrer sans lancer le menu interactif.

## Flag

```
academy{...}
```