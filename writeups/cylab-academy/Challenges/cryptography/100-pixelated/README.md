---
title: "Pixelated"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#100"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/100-pixelated.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Pixelated

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/100-pixelated.md) — challenge **#100**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #100 · **Résolu le** : 2026-11-23

## Énoncé

> I have these 2 images, can you make a flag out of them?
> [scrambled1.png](https://challenge-files.cylabacademy.net/library/fa686cfe375627b0131e670a19ec4775a873562ee3006dae8a40796e3e2b5e3c/scrambled1.png) [scrambled2.png](https://challenge-files.cylabacademy.net/library/fa686cfe375627b0131e670a19ec4775a873562ee3006dae8a40796e3e2b5e3c/scrambled2.png)

## Résolution

Méthode : **addition pixel à pixel**.

Deux PNG 256x256. Le flag apparait en **additionnant** les pixels (`(a+b) % 256`) : le texte est reparti entre les deux images de sorte que la somme reconstitue les caractères noirs sur fond blanc.

## Flag

```
academy{...}
```