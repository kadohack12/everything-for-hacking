---
title: "Compress and Attack"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#127"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/127-compress-and-attack.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Compress and Attack

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/127-compress-and-attack.md) — challenge **#127**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #127 · **Résolu le** : 2026-11-23

## Énoncé

> Your goal is to find the flag.

## Résolution

Méthode : **oracle de compression (CRIME)**.

Le service compresse (`zlib`) le flag concatene a notre entrée puis chiffre en AES-CTR, et renvoie la taille. C'est un **oracle de compression** : plus notre entrée partage de préfixe avec le flag, plus le resultat compresse est court. En testant chaque caractère et en gardant celui qui minimise la longueur, on reconstruit le flag lettre par lettre.

## Flag

```
academy{...}
```