---
title: "morse-code"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#280"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/280-morse-code.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# morse-code

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/280-morse-code.md) — challenge **#280**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #280 · **Résolu le** : 2026-11-23

## Énoncé

> Morse code is well known. Can you decrypt this?
> Download the file [here](https://challenge-files.cylabacademy.net/library/3728bfa4e8314fddd6b7e9f3fae9cb453b459a0bd4b3a29a9224701152f0cd89/morse_chal.wav).
>
> Wrap your answer with academy{}, put underscores in place of pauses, and use all uppercase.

## Résolution

Méthode : **morse audio (enveloppe d'energie)**.

Le fichier est un WAV de 28,9 s. `multimon-ng -a MORSE_CW` donne un resultat bruite ; un decodeur maison (RMS par fenetre de 5 ms, seuil a 15% du max, durees normalisees) donne `WH47 H47H 90D W20U9H7`, du leetspeak pour "WHAT HATH GOD WROUGHT".

## Flag

```
academy{...}
```