---
title: "Safe Opener"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#294"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/294-safe-opener.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Safe Opener

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/294-safe-opener.md) — challenge **#294**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #294 · **Résolu le** : 2026-11-23

## Énoncé

> Can you open this safe?
> I forgot the key to my safe but this [program](https://challenge-files.cylabacademy.net/library/607b4b8ff5398b4844e4c669686ada9e9535afb5440487266e4895f768af4683/SafeOpener.java)
> is supposed to help me with retrieving the lost key. Can you help me unlock my
> safe?
>
> Put the password you recover into the academy flag format like:
>
> `academy{...}`

## Résolution

Méthode : **base64 dans la source Java**.

Technique : base64 dans la source Java.

## Flag

```
academy{...}
```