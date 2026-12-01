---
title: "13"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#62"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/62-13.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# 13

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/62-13.md) — challenge **#62**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Cryptography · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

## Énoncé

> Cryptography can be easy, do you know what ROT13 is? `npnqrzl{...}`

**Challenge** : #62

## Résolution

ROT13 de `npnqrzl{...}` dans l'énoncé.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Le ROT13 est un décalage de 13 : `codecs.decode(s,'rot13')`.