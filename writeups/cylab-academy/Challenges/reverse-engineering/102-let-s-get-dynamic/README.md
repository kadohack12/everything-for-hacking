---
title: "Let's get dynamic"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#102"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/102-let-s-get-dynamic.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Let's get dynamic

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/102-let-s-get-dynamic.md) — challenge **#102**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #102 · **Résolu le** : 2026-11-24

## Énoncé

> Can you tell what this file is reading?
> [chall.S](https://challenge-files.cylabacademy.net/library/171de0fab6f277eec75d4451f49dfe9ef7ce7fba671058c58bb0d455a3a4086c/chall.S)

## Résolution

Méthode : **reconstruction du flag à l'exécution**.

Le binaire stocke **deux tableaux de 48 octets** (6 qwords chacun) et calcule pour chaque indice `flag[i] = A[i] ^ B[i] ^ i ^ 19`. Il suffit d'extraire les constantes `movabsq` et d'appliquer la formule.

## Flag

```
academy{...}
```