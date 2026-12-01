---
title: "bloat.py"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#256"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/256-bloat-py.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# bloat.py

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/256-bloat-py.md) — challenge **#256**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #256 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Run this [Python program](https://challenge-files.cylabacademy.net/library/ec210162639a40cca7b4d644dccdc74d1917ae7395bb122e28e02bf01e957279/bloat.flag.py) in the same directory
> as this [encrypted flag](https://challenge-files.cylabacademy.net/library/ec210162639a40cca7b4d644dccdc74d1917ae7395bb122e28e02bf01e957279/flag.txt.enc).

## Résolution

Méthode : **obfuscation par indices**.

Le script est obfusque : chaque caractère est `a[indice]` dans un alphabet de 95 caractères. Le mot de passe compare est `happychance`. On l'envoie au programme, qui XOR `flag.txt.enc` avec ce mot de passe.

## Flag

```
academy{...}
```