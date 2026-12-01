---
title: "Tapping"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#21"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/21-tapping.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Tapping

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/21-tapping.md) — challenge **#21**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #21 · **Résolu le** : 2026-11-23

## Énoncé

> Theres tapping coming in from the wires.

## Résolution

Méthode : **morse**.

Le service envoie du morse. La table doit couvrir A-Z **et 0-9** (les chiffres sont en morse long). Les accolades sont envoyees telles quelles.

## Flag

```
academy{...}
```