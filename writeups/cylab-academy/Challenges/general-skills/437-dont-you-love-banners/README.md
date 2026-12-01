---
title: "dont-you-love-banners"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#437"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/437-dont-you-love-banners.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# dont-you-love-banners

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/437-dont-you-love-banners.md) — challenge **#437**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #437 · **Résolu le** : 2026-11-23

## Énoncé

> Can you abuse the banner?

## Résolution

Méthode : **symlink sur le banner root**.

Le port SSH fuit le mot de passe dans sa banniere (`My_Passw@rd_@1234`). Le port applicatif demande ce mot de passe puis deux questions de culture hacker (DEF CON, John Draper) et donne un shell `player`. `ps aux` révèle : `socat TCP4-LISTEN:4221 system:'python3 /root/script.py'` exécute en **root** et lit `~/banner`. On remplace `~/banner` par un lien symbolique vers `/root/flag.txt` : à la connexion suivante, root affiche le flag.

## Flag

```
academy{...}
```