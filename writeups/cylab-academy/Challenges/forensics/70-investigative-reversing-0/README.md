---
title: "Investigative Reversing 0"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#70"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/70-investigative-reversing-0.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Investigative Reversing 0

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/70-investigative-reversing-0.md) — challenge **#70**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #70 · **Résolu le** : 2026-11-25

## Énoncé

> We recovered a binary and an image. There should be a flag somewhere.

## Résolution

Méthode : **append transform**.

Le binaire n'est **pas strippe** : `main` se lit directement. Il ouvre `flag.txt` en
lecture et `mystery.png` en **mode `a` (append)** — attention au piege : le fichier ouvert
« en image » est en fait ouvert en ajout, donc le flag est écrit **à la fin du PNG**.

Transformation appliquee avant écriture (26 octets) :

| indices | opération |
|---|---|
| 0..5 | tel quel |
| 6..14 | `+5` |
| 15 | `-3` |
| 16..25 | tel quel |

Il suffit donc de lire les 26 derniers octets du PNG et d'inverser :

```
tail   = 61636164656d7e806b357a73696436715f3932346166333064 7d
decode = academy{...}
```

### Le vrai enseignement

Les notes des sessions precedentes disaient ce challenge « refuse par le serveur » : c'etait
faux. Le serveur refuse les flags **publics** (ceux des writeups), parce que CyLab a
**regenere** le suffixe (`f0und_1t_<8 hex>`). L'artefact distribue contient le flag de
l'instance : il faut le decoder soi-même, jamais recopier un writeup.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/70/solve.py)