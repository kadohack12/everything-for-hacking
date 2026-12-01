---
title: "Shop"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#134"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/134-shop.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Shop

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/134-shop.md) — challenge **#134**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #134 · **Résolu le** : 2026-11-23

## Énoncé

> Best Stuff - Cheap Stuff, Buy Buy Buy...

## Résolution

Méthode : **quantite negative**.

Boutique : on a 40 coins, le flag coute 100. En achetant une **quantite negative** d'un item a 10 coins, l'argent augmente au lieu de diminuer (40 - 10*(-10) = 140). On peut alors acheter le flag, affiche en liste d'octets ASCII.

## Flag

```
academy{...}
```