---
title: "WebNet0"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#32"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/32-webnet0.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# WebNet0

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/32-webnet0.md) — challenge **#32**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #32 · **Résolu le** : 2026-11-24

## Énoncé

> We found this [packet capture](https://challenge-files.cylabacademy.net/library/2d15538465c5948f0f0626d0cdd271f74363c00aa99d694730fe98331946ab88/webnet0-capture.pcap) and [key](https://challenge-files.cylabacademy.net/library/2d15538465c5948f0f0626d0cdd271f74363c00aa99d694730fe98331946ab88/picopico.key). Recover the flag.

## Résolution

Méthode : **TLS RSA decrypte (ssldump)**.

Technique : TLS RSA decrypte (ssldump).

## Flag

```
academy{...}
```