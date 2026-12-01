---
title: "Ready Gladiator 2"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#370"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/370-ready-gladiator-2.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Ready Gladiator 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/370-ready-gladiator-2.md) — challenge **#370**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #370 · **Résolu le** : 2026-11-25

## Énoncé

> nc xebec.cylabacademy.net <port>

## Résolution

Méthode : **CoreWars : warrior Gnat qui bat l'Imp 100/100**.

Le service lance un combat **CoreWars** (RedCode) : il faut fournir un warrior qui bat « The Imp » (`mov 0, 1`) sur 100 rounds. Le warrior soumis est lu sur stdin jusqu'à `end`. Après avoir teste sans succes des strategies naives, le writeup donne la solution fiable : **Gnat** (`gnat  mov -1, <-2` puis `jmp gnat, <-3`), un warrior qui se recopie en décalage et finit par ecraser l'Imp. Resultat vérifie : « Rounds: 100 / Warrior 1 wins: 100 / Warrior 2 wins: 0 / Ties: 0 », puis le flag. Envoi : `nc <host> <port> < gnat.red`. Détail : le fichier doit finir par `end`, sinon le service attend encore.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/370/solve.py)