---
title: "Timeline 1"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#721"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/721-timeline-1.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Timeline 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/721-timeline-1.md) — challenge **#721**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #721 · **Résolu le** : 2026-11-25

## Énoncé

> timeline-1-partition4.img.gz (image ext4, 489 Mo decompres)

## Résolution

Méthode : **bodyfile fls -m + filtre taille/timestamps -> /etc/chat, base64**.

Image disque ext4 (489 Mo après gunzip de `timeline-1-partition4.img.gz`). L'énoncé demande de retrouver le flag et de l'envelopper dans `academy{}`. Le writeup donnait l'indice decisif : chercher un fichier de **49 octets**, crée et **jamais modifie**, en fin de **timeline MAC**. Méthode : `fls -r -m / t721.img` produit un bodyfile au format `MD5|nom|inode|mode|uid|gid|taille|atime|mtime|ctime|crtime`, ce qui permet de trier par taille ET par date en une passe. Un `awk -F'|' '$7 == 49'` ne laisse que quatre entrées : deux liens symboliques de certificats (taille 49 par coincidence, mais type `l/l`) et surtout **`/etc/chat`** (inode 32716), dont les quatre horodatages sont identiques et valent **1764625807**, la valeur la plus recente de toute l'image (les suivants sont a 1764625325 et 1762891277). C'est exactement le motif « crée, jamais touche, en fin de timeline ». `icat t721.img 32716` extrait 49 octets : `NTczNDE3aDEzcl83aDRuXzdoM18xNDU3XzU4NTI3YmIyMjIK`, du **base64**, qui se decode en `573417h13r_7h4n_7h3_1457_58527bb222` (leet : « greater than the last… »). Le flag est ce texte enveloppe dans `academy{}`. Points clés : la commande `-m` (bodyfile) est bien plus efficace que le listing visuel pour croiser taille et timestamps ; et il faut filtrer sur le **type** en plus de la taille, puisque des symlinks font aussi 49 octets.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/721/solve.py)