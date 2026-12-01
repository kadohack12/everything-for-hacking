---
title: "GDB Test Drive"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#273"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/273-gdb-test-drive.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# GDB Test Drive

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/273-gdb-test-drive.md) — challenge **#273**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #273 · **Résolu le** : 2026-11-23

## Énoncé

> Can you get the flag?
> Download this [binary](https://challenge-files.cylabacademy.net/library/37a3037cc617e25371d3529e74304830bd22988c8c2f2b39e4355fc6781ac402/gdbme).
>
> Here's the test drive instructions:
> - `$ chmod +x gdbme`
> - `$ gdb gdbme`
> - `(gdb) layout asm`
> - `(gdb) break *(main+99)`
> - `(gdb) run`
> - `(gdb) jump *(main+104)`

## Résolution

Méthode : **saut par-dessus le sleep**.

Le binaire fait un `sleep` avant d'afficher le flag. On casse à `main+99`, on lance, puis `jump *(main+104)` saute le sleep ; `continue` affiche le flag.

## Flag

```
academy{...}
```