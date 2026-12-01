---
title: "tunn3l v1s10n"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#112"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/112-tunn3l-v1s10n.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# tunn3l v1s10n

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/112-tunn3l-v1s10n.md) — challenge **#112**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #112 · **Résolu le** : 2026-11-23

## Énoncé

> We found this file. Recover the flag.
> [tunn3l_v1s10n](https://challenge-files.cylabacademy.net/library/3b5add918cb4cf98fa62ef4e05eb8c55c6c9ae547a939c6be992ee3aa656ee69/tunn3l_v1s10n)

## Résolution

Méthode : **reparation d'entete BMP (hauteur)**.

`file` voit le fichier comme `data`. L'entete BMP est corrompu : `bfOffBits=0xd0ba` (53434) et `biSize=53434` au lieu de 54 et 40. Après correction, l'image s'affiche mais en 1134x**306** avec le texte `notaflag(sorry)` : c'est un leurre. Les données du fichier couvrent en realite **850 lignes** ((taille-54)/(1134*3)). Corriger `biHeight` a 850 révèle le haut de l'image, ou est écrit `academy{...}`.

## Flag

```
academy{...}
```