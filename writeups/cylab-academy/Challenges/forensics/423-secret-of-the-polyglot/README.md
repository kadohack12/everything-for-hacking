---
title: "Secret of the Polyglot"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#423"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/423-secret-of-the-polyglot.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Secret of the Polyglot

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/423-secret-of-the-polyglot.md) — challenge **#423**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #423

## Énoncé

> The Network Operations Center (NOC) of your local institution picked up a
> suspicious file, they're getting conflicting information on what type of file
> it is. They've brought you in as an external expert to examine the file. Can
> you extract all the information from this strange file?
>
> Download the suspicious file [here](https://challenge-files.cylabacademy.net/library/70f90e64dbbf4b6c6da7c0cd024663e66eb3fecf36dde7c7947c96debe14885a/flag2of2-final.pdf).

## Résolution

Le fichier est un PNG (police 200×40) qui contient aussi un PDF. OCR du PNG (`tesseract`) donne `academy{...}`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un polyglotte se lit avec **deux** lecteurs différents.