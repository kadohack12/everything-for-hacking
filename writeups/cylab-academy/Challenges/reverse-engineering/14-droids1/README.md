---
title: "droids1"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#14"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/14-droids1.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# droids1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/14-droids1.md) — challenge **#14**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #14 · **Résolu le** : 2026-11-24

## Énoncé

> Find the pass, get the flag. Check out this [file](https://challenge-files.cylabacademy.net/library/9660a88d9399f1bdcd2a86ab0cef32c7be0e82a0bbf002f68623ef7c7495f062/one.apk).

## Résolution

Méthode : **XOR répétitif clé=mot de passe dans la lib native**.

Le mot de passe est la ressource `password` = **`opossum`**. `fenugreek(input)` appelle `nutmeg(input)` (validation) puis `anise(input)`, qui fait `unscramble(data@0x1a3e, 0x1e, strdup(input), strlen(input))` : **la clé du XOR est l'input lui-même**. Avec `opossum` on obtient `academy{...}`.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/14/solve.py)