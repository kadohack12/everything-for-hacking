---
title: "SafeOpener"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#375"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/375-safeopener.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# SafeOpener

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/375-safeopener.md) — challenge **#375**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #375 · **Résolu le** : 2026-11-23

## Énoncé

> What can you do with this file?
> I forgot the key to my safe but this [file](https://challenge-files.cylabacademy.net/library/867399a60e44754a85257c7eb1afa26731c73afa90daafcd4779710c9fa4a05e/SafeOpener.class) is supposed to help me with retrieving the lost key. Can you help me unlock my safe?

## Résolution

Méthode : **javap/strings sur .class**.

Technique : javap/strings sur .class.

## Flag

```
academy{...}
```