---
title: "Codebook"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#238"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/238-codebook.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Codebook

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/238-codebook.md) — challenge **#238**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #238 · **Résolu le** : 2026-11-23

## Énoncé

> Run the Python script `code.py` in the same directory as `codebook.txt`.
> - [Download code.py](https://challenge-files.cylabacademy.net/library/8734bd5ef924fd625fb3885845b5ad980f92f7afc51f1ec53a7c69d7b31f615c/code.py)
> - [Download codebook.txt](https://challenge-files.cylabacademy.net/library/8734bd5ef924fd625fb3885845b5ad980f92f7afc51f1ec53a7c69d7b31f615c/codebook.txt)

## Résolution

Méthode : **code.py + codebook.txt**.

`code.py` lit `codebook.txt` dans le même repertoire et reconstruit le flag.

## Flag

```
academy{...}
```