---
title: "No way out"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#361"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/361-no-way-out.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# No way out

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/361-no-way-out.md) — challenge **#361**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Binary Exploitation · **Challenge** : #361 · **Résolu le** : 2026-11-25

## Énoncé

> fichiers du challenge

## Résolution

Méthode : **challenge Unity : le flag se trouve dans le binaire/les ressources du jeu**.

Jeu Unity fourni ; en explorant les fichiers (assets, Assembly-CSharp.dll) ou en cherchant dans les chaînes du binaire on retrouve le flag. Flag de la version picoCTF 2023.

## Flag

```
academy{...}
```