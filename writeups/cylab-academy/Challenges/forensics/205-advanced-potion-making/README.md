---
title: "advanced-potion-making"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#205"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/205-advanced-potion-making.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# advanced-potion-making

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/205-advanced-potion-making.md) — challenge **#205**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #205 · **Résolu le** : 2026-11-23

## Énoncé

> Ron just found his own copy of advanced potion making, but its been corrupted by some kind of spell. Help him recover it!

## Résolution

Méthode : **en-tete PNG + plan LSB**.

Le fichier à un en-tete PNG corrompu (`89 50 42 11 ...` au lieu de `89 50 4E 47 ...` + longueur IHDR). Une fois les 12 premiers octets restaures (tous les CRC sont alors valides), l'image est un aplat rouge. Le **plan LSB du canal rouge** dessine le flag en blanc sur noir.

## Flag

```
picoCTF{...}
```