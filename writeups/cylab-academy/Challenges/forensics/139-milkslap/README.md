---
title: "Milkslap"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#139"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/139-milkslap.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Milkslap

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/139-milkslap.md) — challenge **#139**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #139 · **Résolu le** : 2026-11-23

## Énoncé

> 🥛

## Résolution

Méthode : **LSB du canal bleu**.

Le sprite `concat_v.png` (1280x47520) contient le flag dans les **LSB du canal bleu**, des le premier pixel : `zsteg` plante sur une image aussi haute, il faut extraire les bits manuellement avec PIL + numpy.

## Flag

```
academy{...}
```