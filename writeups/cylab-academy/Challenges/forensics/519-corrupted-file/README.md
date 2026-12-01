---
title: "Corrupted file"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#519"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/519-corrupted-file.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Corrupted file

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/519-corrupted-file.md) — challenge **#519**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #519

## Énoncé

> This file seems broken... or is it? Maybe a couple of bytes could make all the difference. Can you figure out how to bring it back to life?
> Download the file [here](https://challenge-files.cylabacademy.net/library/217bef66dcb5fd0797e1c0f064b705a73600a8be2e1ebadeab51df5be013109d/file).

## Résolution

Les 2 premiers octets du fichier sont `\x` (littéral) au lieu de `FF D8` (magic JPEG). Remplacement → image lisible.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un fichier « corrompu » se répare en restaurant sa signature (`FF D8`, `%PDF`, `PK`).