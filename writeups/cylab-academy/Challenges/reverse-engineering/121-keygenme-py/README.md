---
title: "keygenme-py"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#121"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/121-keygenme-py.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# keygenme-py

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/121-keygenme-py.md) — challenge **#121**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #121 · **Résolu le** : 2026-11-23

## Énoncé

> [keygenme-trial.py](https://challenge-files.cylabacademy.net/library/f4454c2722efb6225e1ebabff8e0d802c592aef27e436433863773badc76a1f7/keygenme-trial.py)

## Résolution

Méthode : **sha256 tronque**.

Le flag est `academy{...}`. `check_key` compare chaque caractère dynamique à `sha256("MILLER").hexdigest()[i]` avec les indices 4,5,3,6,2,7,1,8 dans cet ordre. On recalcule le hash et on assemble.

## Flag

```
academy{...}
```