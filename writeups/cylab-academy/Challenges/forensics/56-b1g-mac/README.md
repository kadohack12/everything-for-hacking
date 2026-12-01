---
title: "B1g_Mac"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#56"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/56-b1g-mac.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# B1g_Mac

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/56-b1g-mac.md) — challenge **#56**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #56 · **Résolu le** : 2026-11-24

## Énoncé

> https://challenge-files.cylabacademy.net/library/.../b1g_mac.zip

## Résolution

Méthode : **flag cachee dans les bits faibles des timestamps NTFS des champs extra ZIP**.

L'archive contient `main.exe` (PE32 inutile ici, il lit un flag.txt absent du depot) et `test/` avec 9 BMP et leurs 9 copies « - Copy ». Les BMP sont des **doublons stricts** (md5 identiques) : le contenu ne porte rien. Le nom du challenge est un jeu de mots sur **MAC = Modification, Access, Création**, les trois timestamps NTFS. Chaque entrée du ZIP possede un extra field id `0x000a` (NTFS) contenant le tag `0x0001` et trois FILETIME 64 bits (M, A, C). Les fichiers originaux ont des valeurs « propres » finissant par 000000, alors que les copies ont leurs bits faibles modifies : en prenant les **16 bits de poids faible du timestamp de Modification**, en big-endian, dans l'ordre alphabetique des 9 copies, on obtient exactement `academy{...}`. Les timestamps A et C donnent du bruit, ce qui confirme que seul M est utilisé. Aucun outil de steganographie n'etait nécessaire : tout se lit dans les metadonnees du ZIP avec le module `zipfile` de Python.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/56/solve.py)