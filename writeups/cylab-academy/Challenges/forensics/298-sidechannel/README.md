---
title: "SideChannel"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#298"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/298-sidechannel.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# SideChannel

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/298-sidechannel.md) — challenge **#298**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #298 · **Résolu le** : 2026-11-24

## Énoncé

> nc xebec.cylabacademy.net 48223

## Résolution

Méthode : **attaque temporelle sur un PIN a 8 chiffres**.

`pin_checker` (ELF 32 bits) vérifie un PIN a 8 chiffres et **compare caractère par caractère avec un delai**, ce qui crée un oracle temporel. En local (pas de bruit reseau), on determine le PIN position par position : pour chacun des 8 chiffres, on essaie les 10 possibilites en gardant le préfixe déjà trouve et en completant par des zeros, on mesure le temps median de 3 executions, et on garde le chiffre le plus lent (le plus de caractères corrects = le plus de delais accumules). Temps mesures : 385 ms -> 523 -> 743 -> 1177 -> 1079 -> 1279 -> 1351 -> 1451 ms, PIN = **48390513**, que le binaire accepte (« Access granted »). Le PIN se rentre ensuite sur le serveur maitre, qui renvoie le flag.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/298/solve.py)