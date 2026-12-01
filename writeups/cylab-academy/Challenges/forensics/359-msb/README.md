---
title: "MSB"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#359"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/359-msb.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# MSB

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/359-msb.md) — challenge **#359**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #359 · **Résolu le** : 2026-11-23

## Énoncé

> This image passes LSB statistical analysis, but we can't help but think there
> must be something to the visual artifacts present in this image...
> Download the image [here](https://challenge-files.cylabacademy.net/library/b47c6e61d0dbb00a5e3a35f7d14836fff2863cd3f4c14057fe1bbc48c2d2fee9/Ninja-and-Prince-Genji-Ukiyoe-Utagawa-Kunisada.flag.png)

## Résolution

Méthode : **stegano dans les MSB des canaux RGB**.

Le flag est cache dans le **bit de poids fort** (bit 7) des canaux R, G, B de l'image. En concatenant ces bits et en les regroupant par octets, on lit directement le flag. Les bits de poids faible ne donnent rien.

## Flag

```
academy{...}
```