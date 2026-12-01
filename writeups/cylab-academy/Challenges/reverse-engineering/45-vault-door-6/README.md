---
title: "vault-door-6"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#45"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/45-vault-door-6.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# vault-door-6

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/45-vault-door-6.md) — challenge **#45**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #45 · **Résolu le** : 2026-11-23

## Énoncé

> This vault uses an XOR encryption scheme.
> The source code for this vault is here: [VaultDoor6.java](https://challenge-files.cylabacademy.net/library/f74bad5646880403f8b364bb3da986a55ce6205a7b95b5760599dda4cf8761cd/VaultDoor6.java)

## Résolution

Méthode : **XOR 0x55 sur chaque octet**.

Technique : XOR 0x55 sur chaque octet.

## Flag

```
academy{...}
```