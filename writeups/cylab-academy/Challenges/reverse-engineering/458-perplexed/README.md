---
title: "perplexed"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#458"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/458-perplexed.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# perplexed

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/458-perplexed.md) — challenge **#458**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #458 · **Résolu le** : 2026-11-24

## Énoncé

> https://challenge-files.cylabacademy.net/library/.../perplexed

## Résolution

Méthode : **inversion d'une permutation de bits comparee octet par octet**.

Binaire 64 bits non-PIE, 16 Ko. `main` lit un mot de passe avec `fgets` puis appelle `check`. `check` exige `strlen(buffer) == 0x1b` (27) — comme `fgets` conserve le saut de ligne, cela veut dire 26 caractères utiles. Il construit ensuite un blob de 27 octets avec trois `movabs` (c3 8f 0e 4c bb 7c fb 61 | b9 9d fc 5a 5b df 69 d2 | d2 fe 1b ed f4 ed 67 f4), et compare **bit a bit** avec une double boucle : le blob utilise le masque `1 << (7-m)` et l'entrée `1 << (7-j)`, avec `j` qui s'incremente deux fois plus vite et se remet a 0 en même temps que l'indice d'entrée avance. C'est donc une **permutation de bits** : le blob n'est pas le mot de passe mais ses bits reordonnes. Deux détails trouves par l'experience : (1) j'avais d'abord inverse les deux masques, ce qui donnait des octets non imprimables ; (2) seuls **23 octets de blob** sont utilises (`cmp k,0x16`), donc les octets 23-26 du blob sont du remplissage inutilise (on y voyait `00 e8 df ff`, des restes de pile). En simulant exactement la boucle on retrouve `academy{...}`, et le 27e octet doit être `\n` (0x0a), ce que le brute-force local des 256 valeurs a confirme immediatement.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/458/solve.py)