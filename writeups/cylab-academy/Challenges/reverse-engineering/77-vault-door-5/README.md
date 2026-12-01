---
title: "vault-door-5"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#77"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/77-vault-door-5.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# vault-door-5

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/77-vault-door-5.md) — challenge **#77**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #77 · **Résolu le** : 2026-11-23

## Énoncé

> In the last challenge, you mastered octal (base 8), decimal (base 10), and hexadecimal (base 16) numbers, but this vault door uses a different change of base as well as URL encoding!
> The source code for this vault is here: [VaultDoor5.java](https://challenge-files.cylabacademy.net/library/d085790fcd0c6bfae8d8e539ae372300b7da193466d0d499d4653621fc485a7c/VaultDoor5.java)

## Résolution

Méthode : **base64 puis URL-decode**.

Technique : base64 puis URL-decode.

## Flag

```
academy{...}
```