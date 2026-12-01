---
title: "Scan Surprise"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#444"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/444-scan-surprise.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Scan Surprise

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/444-scan-surprise.md) — challenge **#444**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #444

## Énoncé

> I've gotten bored of handing out flags as text. Wouldn't it be cool if they were an image instead?
>
> You can download the challenge files here:
>
> - [challenge.zip](https://challenge-files.cylabacademy.net/library/55c0e897129786cdc2c3f7c8f08e346866d9c187f20adf8b2f22a0ed2fe76e37/challenge.zip)

## Résolution

`challenge.zip` contient `flag.png` (99×99). `zbarimg` décode le QR.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

`zbarimg` est l'outil de référence pour les QR.