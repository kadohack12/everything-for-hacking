---
title: "Hidden in plainsight"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#524"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/524-hidden-in-plainsight.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Hidden in plainsight

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/524-hidden-in-plainsight.md) — challenge **#524**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #524

## Énoncé

> You’re given a seemingly ordinary JPG image. Something is tucked away out of sight inside the file. Your task is to discover the hidden payload and extract the flag.
> Download the jpg image [here](https://challenge-files.cylabacademy.net/library/714093cf55b6f82d117c53a2a1d44f4956e0ccc7655b1fe2efee99e12b314f53/img.jpg).

## Résolution

Le commentaire EXIF contient `c3RlZ2hpZGU6…` → base64 → `steghide:cEF6endvcmQ=` → base64 → mot de passe `pAzzword` → `steghide extract` donne le flag.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Les métadonnées peuvent porter le *mot de passe* du stégo, pas le flag.