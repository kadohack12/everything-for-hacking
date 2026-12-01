---
title: "transposition-trial"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#312"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/312-transposition-trial.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# transposition-trial

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/312-transposition-trial.md) — challenge **#312**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #312 · **Résolu le** : 2026-11-23

## Énoncé

> Our data got corrupted on the way here. Luckily, nothing got replaced, but every block of 3 got scrambled around! The first word seems to be three letters long, maybe you can use that to recover the rest of the message.
> Download the corrupted message [here](https://challenge-files.cylabacademy.net/library/575d166ae8e15aa3d7119731bdfb61feb9682e987d146d02fa3b47dde75d596a/message.txt).

## Résolution

Méthode : **transposition par blocs de 3**.

Le texte est corrompu par blocs de 3 caractères permutes. Les 6 permutations possibles sont testees ; `(2,0,1)` donne le texte lisible `The flag is academy{...}`.

## Flag

```
academy{...}
```