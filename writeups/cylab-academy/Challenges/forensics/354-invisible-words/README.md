---
title: "Invisible WORDs"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#354"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/354-invisible-words.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Invisible WORDs

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/354-invisible-words.md) — challenge **#354**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #354 · **Résolu le** : 2026-11-24

## Énoncé

> Do you recognize this cyberpunk baddie? We don't either. AI art generators are
> all the rage nowadays, which makes it hard to get a reliable known cover image.
> But we know you'll figure it out. The suspect is believed to be trafficking in
> classics. That probably won't help crack the stego, but we hope it will give
> motivation to bring this criminal to justice!
> Download the image [here](https://challenge-files.cylabacademy.net/library/43bb511b308e00a17d1a3e2620926dc364ad802286313809599bc6bb95e178a1/output.bmp)

## Résolution

Méthode : **ZIP cache dans un BMP (2 octets sur 4)**.

Le BMP 960x540 32bpp contient un **ZIP** à l'offset 0x8c, mais chaque groupe de 4 octets n'en garde que 2 (les 2 autres sont du remplissage). On lit `data[i:i+2]` en sautant de 4 en 4 depuis 0x8c jusqu'a tomber sur `\xff\x00`, on écrit le ZIP, on l'ouvre : il contient `ZnJhbmtlbnN0ZWluLXRlc3QudHh0` (= base64 de `frankenstein-test.txt`, le texte de Frankenstein) qui contient le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/354/solve.py)