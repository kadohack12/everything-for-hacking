---
title: "Guess My Cheese (Part 1)"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#473"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/473-guess-my-cheese-part-1.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Guess My Cheese (Part 1)

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/473-guess-my-cheese-part-1.md) — challenge **#473**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #473 · **Résolu le** : 2026-11-24

## Énoncé

> nc chatelaine.cylabacademy.net <port>

## Résolution

Méthode : **chiffrement affine + oracle d'encryption (CHEDDAR) -> 312 clés**.

Le service affiche un fromage secret chiffre et propose deux commandes : `g` (deviner) et `e` (chiffrer). C'est un **chiffrement affine** E(x) = (a*x + b) mod 26 sur A-Z, avec une clé **aléatoire par session** et seulement 3 tentatives. Le piege : l'oracle n'accepte que de VRAIS noms de fromages (envoyer `aaaaaaaaaa` consomme une tentative pour rien) et il ignore silencieusement tout caractère hors A-Z. Il faut donc envoyer un fromage connu, par exemple **CHEDDAR**, ce qui donne une paire clair/chiffre ; deux lettres suffisent pour résoudre le système (2a+b et 7a+b modulo 26). On peut aussi brute-forcer les 312 clés (12 valeurs de a inversibles x 26 valeurs de b) : c'est instantane et sans risque d'erreur de calcul. Avec (a,b) on déchiffre le fromage secret par D(y) = a^-1 * (y - b) mod 26, puis on l'envoie via `g`. Les noms sont volontairement exotiques (« they might look different from cheeses you're used to ») : ici le secret etait `TOMAI`, et la soumission a fonctionne en majuscules.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/473/solve.py)