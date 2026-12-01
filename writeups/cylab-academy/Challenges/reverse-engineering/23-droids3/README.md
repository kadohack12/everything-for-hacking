---
title: "droids3"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#23"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/23-droids3.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# droids3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/23-droids3.md) — challenge **#23**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #23 · **Résolu le** : 2026-11-24

## Énoncé

> Find the pass, get the flag. Check out this [file](https://challenge-files.cylabacademy.net/library/c8a2cd6f04055f131f993078858e1815c3ce64b0e22ed7ed7245dc9a64981270/three.apk).

## Résolution

Méthode : **deobfuscation native : XOR répétitif dans sumac()**.

APK decompile avec apktool ; `FlagstaffHill.cilantro(String)` est natif et renvoie `sumac()` (le flag) si `dill(input)` est vrai. `sumac` fait `unscramble(str2, 26, strdup(str1), strlen(str1))` ou `unscramble` est un **XOR repetitif** : `out[i] ^= key[i % keylen]`. Clé a 0x1a0d = `againmissing`, données a 0x1a85 (26 octets) -> `academy{...}`. Le mot de passe attendu cote app est `don't wanna`. La lib est compilee pour Bionic (exige la version symbole `LIBC`), donc le `dlopen` sous glibc échoue : il faut decoder statiquement (neutraliser `.gnu.version`/`vn_cnt` ne suffit pas).

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/23/solve.py)