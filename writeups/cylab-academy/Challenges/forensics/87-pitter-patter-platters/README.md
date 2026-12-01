---
title: "Pitter, Patter, Platters"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#87"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/87-pitter-patter-platters.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Pitter, Patter, Platters

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/87-pitter-patter-platters.md) — challenge **#87**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #87 · **Résolu le** : 2026-11-25

## Énoncé

> suspicious.dd.sda1 (32 Mo, ext3)

## Résolution

Méthode : **flag dans le slack space, encode UTF-16LE et inverse**.

Image disque ext3 (Tiny Core Linux, 32 Mo). `fls -r -p` montre un fichier **`suspicious-file.txt`** à la racine (inode 12) qui ne contient que « Nothing to see here! But you may want to look here --> ». C'est un leurre qui pointe en fait vers le **slack space** : le fichier fait 55 octets mais occupe un bloc de 1024 (`istat` donne le bloc direct **2049**). En lisant le bloc entier à l'offset `2049*1024` et en prenant les octets après le 55e, on trouve une chaîne **UTF-16LE inversee** (`}` puis `e\x00` puis `1\x00` ...). Decodee puis retournee, elle donne `academy{...}`. Pieges : le decodage UTF-16 sur une longueur impaire produit un caractère de remplacement en tete après inversion (il faut tronquer à un nombre pair d'octets), et le fichier leurre ne contient pas le flag — seul le slack le porte.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/87/solve.py)