---
title: "Chronohack"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#468"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/468-chronohack.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Chronohack

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/468-chronohack.md) — challenge **#468**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #468 · **Résolu le** : 2026-11-24

## Énoncé

> nc xebec.cylabacademy.net <port>

## Résolution

Méthode : **seed de PRNG base sur time.time()*1000 : brute force temporel**.

Le générateur fourni (`token_generator.py`, 45 lignes) fait `random.seed(int(time.time() * 1000))` puis 20 fois `random.choice(alphabet)` : le token est **entierement determine par l'horodatage en millisecondes** au demarrage du programme. Le service accepte 50 tentatives par connexion, donc chaque connexion permet de tester 50 seeds consecutifs. Deux points mesures par l'experience : (1) le token est regenere à chaque connexion (un nouveau processus est lance) — vérifie en consommant 50 tentatives puis en rouvrant une connexion, qui redemarre bien a zero ; (2) le décalage entre l'horloge locale et la date de demarrage du programme est de l'ordre de la centaine de millisecondes (trouve a **+100 ms**). Le facteur decisif a été le **pipelining** : envoyer les 50 candidats d'un seul coup et lire la réponse en bloc, au lieu d'attendre le prompt entre chaque essai — le scan complet de +/-10 s est passé de plusieurs heures a 2,5 minutes. Une fois le bon seed trouve, la réponse « Congratulations! » est suivie du contenu de /flag.txt.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/468/solve.py)