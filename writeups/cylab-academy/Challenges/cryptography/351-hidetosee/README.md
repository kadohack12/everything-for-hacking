---
title: "HideToSee"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#351"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/351-hidetosee.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# HideToSee

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/351-hidetosee.md) — challenge **#351**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #351 · **Résolu le** : 2026-11-23

## Énoncé

> How about some hide and seek heh?
> Look at this image [here](https://challenge-files.cylabacademy.net/library/8033762450472ffeea8ef74c4098556d749abc1f4e836b849798e18e9554e5e5/atbash.jpg).

## Résolution

Méthode : **steghide + atbash**.

`steghide extract -sf atbash.jpg` (sans mot de passe) extrait `encrypted.txt` qui contient `zxzwvnb{zgyzhs_xizxp_zz003u7z}` : du **Atbash** (a<->z). Decode -> `academy{...}`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

steghide exige une passphrase : elle est souvent dans les metadonnees.