---
title: "WhitePages"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#51"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/51-whitepages.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# WhitePages

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/51-whitepages.md) — challenge **#51**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #51 · **Résolu le** : 2026-11-23

## Énoncé

> I stopped using YellowPages and moved onto WhitePages... but [the page they gave me](https://challenge-files.cylabacademy.net/library/164023ae7e53a7b325e50a82f7cd942427fd0f38084d555c162501500fc475c3/whitepages.txt) is all blank!

## Résolution

Méthode : **stegano par espaces Unicode**.

Le fichier ne contient que deux caractères : l'espace normal (U+0020) et l'espace em (U+2003). En les convertissant en bits (em = 0, espace = 1, MSB d'abord) on reconstitue un texte ASCII qui contient le flag.

## Flag

```
academy{...}
```