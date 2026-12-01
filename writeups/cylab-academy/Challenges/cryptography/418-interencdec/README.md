---
title: "interencdec"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#418"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/418-interencdec.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# interencdec

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/418-interencdec.md) — challenge **#418**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #418 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the real meaning from this file.
>
> Download the file [here](https://challenge-files.cylabacademy.net/library/ff83d237e254069296a4d13eb3ff6a79b5a906b779d8ff391f6dd9ceecad43ae/enc_flag).

## Résolution

Méthode : **base64 x2 puis caesar**.

Chaîne en couches : base64 -> base64 -> texte `hjhkltf{jhlzhy_k3jy9wa3k_82243097}` -> Caesar **-7** -> flag. Piege d'ordre : il faut decoder le base64 AVANT de tester le rot13, sinon on déchiffre du bruit.

## Flag

```
academy{...}
```