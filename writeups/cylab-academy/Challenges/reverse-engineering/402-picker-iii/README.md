---
title: "Picker III"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#402"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/402-picker-iii.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Picker III

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/402-picker-iii.md) — challenge **#402**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #402 · **Résolu le** : 2026-11-23

## Énoncé

> Can you figure out how this program works to get the flag?

## Résolution

Méthode : **reecriture de func_table**.

`write_variable` fait `exec('global '+var_name+'; '+var_name+' = '+value)` sans vérifier le nom. On écrit `func_table` avec une valeur de 128 caractères dont le premier champ est `win` : `'w'+'in'+' '*29+'A'*96`. Ensuite l'option 1 appelle `call_func(0)` -> `eval('win()')`.

## Flag

```
academy{...}
```