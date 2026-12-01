---
title: "vault-door-8"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#10"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/10-vault-door-8.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# vault-door-8

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/10-vault-door-8.md) — challenge **#10**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #10 · **Résolu le** : 2026-11-23

## Énoncé

> Apparently Dr. Evil's minions knew that our agency was making copies of their source code, because they intentionally sabotaged this source code in order to make it harder for our agents to analyze and crack into! The result is a quite mess, but I trust that my best special agent will find a way to solve it.
> The source code for this vault is here: [VaultDoor8.java](https://challenge-files.cylabacademy.net/library/7458aae14b313b063eb8860c39ccdf231fd41598e29637bbc1fce50a0009a7fa/VaultDoor8.java)

## Résolution

Méthode : **inversion des swaps de bits**.

Technique : inversion des swaps de bits.

## Flag

```
academy{...}
```