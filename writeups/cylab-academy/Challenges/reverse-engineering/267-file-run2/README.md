---
title: "file-run2"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#267"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/267-file-run2.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# file-run2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/267-file-run2.md) — challenge **#267**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #267 · **Résolu le** : 2026-11-23

## Énoncé

> Another program, but this time, it seems to want some input. What happens if
> you try to run it on the command line with input "Hello!"?
> Download the program [here](https://challenge-files.cylabacademy.net/library/91e81bb7648674261d1bde25fe941741961c7363343913199c60928f9179788e/run).

## Résolution

Méthode : **exécution avec argument**.

Le programme exige exactement un argument : `./run Hello!` affiche le flag.

## Flag

```
academy{...}
```