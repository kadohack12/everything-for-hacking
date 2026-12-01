---
title: "Mr-Worldwide"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#40"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/40-mr-worldwide.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Mr-Worldwide

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/40-mr-worldwide.md) — challenge **#40**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #40 · **Résolu le** : 2026-11-23

## Énoncé

> A musician left us a [message](https://challenge-files.cylabacademy.net/library/1c5f1bab1a3c5a977353b740cb58a88381e3a9fd0ea26b4a3a1bfe5c2ffdb021/message.txt). What's it mean?

## Résolution

Méthode : **geolocalisation -> initiales**.

Le fichier contient 12 paires de coordonnées. Chacune correspond à une ville ; l'initiale de la ville donne une lettre. Sequence : Kyoto, Odesa, Dayton, Istanbul, Abu Dhabi, Kuala Lumpur, Addis Ababa, Loja, Amsterdam, Stamford, Kodiak, Alexandria -> `KODIAK_ALASKA`.

## Flag

```
academy{...}
```