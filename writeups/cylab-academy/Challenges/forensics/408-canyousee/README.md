---
title: "CanYouSee"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#408"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/408-canyousee.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# CanYouSee

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/408-canyousee.md) — challenge **#408**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #408

## Énoncé

> How about some hide and seek?
>
> Download this file [here](https://challenge-files.cylabacademy.net/library/26d33b97d1745fc99c1cf94e3783a3dc963b8b667ca6960ebfce48aa9909251c/unknown.zip).

## Résolution

`exiftool` : le champ XMP **Attribution URL** contient du base64 → décodé.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

XMP est aussi un champ de métadonnées, pas seulement EXIF.