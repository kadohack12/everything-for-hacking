---
title: "SansAlpha"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#436"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/436-sansalpha.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# SansAlpha

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/436-sansalpha.md) — challenge **#436**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #436 · **Résolu le** : 2026-11-24

## Énoncé

> The Multiverse is within your grasp! Unfortunately, the server that contains
> the secrets of the multiverse is in a universe where keyboards only have
> numbers and (most) symbols.

## Résolution

Méthode : **shell sans lettres : globbing + expansion**.

Le shell n'accepte que les symboles. Techniques : `*` exécute le premier fichier avec les autres en arguments (ce qui renseigne `$_`, le dernier argument = `on-calastran.txt`) ; `$-` donne les options du shell (lettres disponibles) ; l'expansion `${_:3:2}${_:8:1}` extrait `ca` + `t` de `on-calastran.txt` -> commande `cat`. Payload final : `*` puis `*; ${_:3:2}${_:8:1} */????.???` qui fait `cat blargh/flag.txt`.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/436/solve.py)