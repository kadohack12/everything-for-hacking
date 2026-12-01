---
title: "Virtual Machine 1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#386"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/386-virtual-machine-1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Virtual Machine 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/386-virtual-machine-1.md) — challenge **#386**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #386 · **Résolu le** : 2026-11-24

## Énoncé

> nc xebec.cylabacademy.net 12383

## Résolution

Méthode : **ratio compose d'engrenages (7*191*7)**.

Même principe que VM0 mais avec un **train d'engrenages bevel a 3 etages** : le ratio compose vaut 7 x 191 x 7 = **9359**. Le service demande « If the input to the machine is <n>, what is the output? » : il faut multiplier l'entier fourni par 9359 et renvoyer le resultat. Le modele `.dae` contient les pieces LEGO (3647=8 dents, 3648b=16, 3649/4019=24, 32270=12, plus les axes 3704/3707/32073/4519) ; la difficulte est de ne pas oublier l'etage intermediaire cache derriere le carter, sinon on multiplie deux ratios au lieu de trois.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/386/solve.py)