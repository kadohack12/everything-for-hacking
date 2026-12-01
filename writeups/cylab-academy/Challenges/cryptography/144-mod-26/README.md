---
title: "Mod 26"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#144"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/144-mod-26.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Mod 26

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/144-mod-26.md) — challenge **#144**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Cryptography · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

**Challenge** : #144

## Énoncé

> Cryptography can be easy, do you know what ROT13 is?

**Fichier** : `values.txt (55 o)`

## Résolution

Le fichier contient un texte chiffré en ROT13. Application de `codecs.decode(s, 'rot13')` → flag lisible directement.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.