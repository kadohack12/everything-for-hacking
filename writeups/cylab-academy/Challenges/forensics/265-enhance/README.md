---
title: "Enhance!"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#265"
date: 2026-11-22
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/265-enhance.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Enhance!

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/265-enhance.md) — challenge **#265**,
> résolu le 2026-11-22. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #265 · **Résolu le** : 2026-11-22

## Énoncé

> Download this image file and find the flag.

## Résolution

Méthode : **svg-tspan**.

Le fichier `drawing.flag.svg` est un SVG (XML). Le flag n'est pas dans les metadonnees mais dans le texte vectoriel : chaque caractère est un `<tspan>` sépare. Extraire tous les `<tspan>` et les concaténer dans l'ordre du document donne le flag.

## Flag

```
academy{...}
```