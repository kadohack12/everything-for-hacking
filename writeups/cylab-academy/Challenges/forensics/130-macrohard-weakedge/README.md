---
title: "MacroHard WeakEdge"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#130"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/130-macrohard-weakedge.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# MacroHard WeakEdge

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/130-macrohard-weakedge.md) — challenge **#130**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #130 · **Résolu le** : 2026-11-23

## Énoncé

> I've hidden a flag in this file. Can you find it?
> [Forensics_is_fun.pptm](https://challenge-files.cylabacademy.net/library/ef35dfe613527d28fe872d94179b53bc1a0497ddecf57e51d160c910be3a8e8a/Forensics_is_fun.pptm)

## Résolution

Méthode : **fichier cache dans l'archive OOXML**.

Un `.pptm` est une archive ZIP. Le VBA (`ppt/vbaProject.bin`) contient un **leurre** (`not_flag` -> "sorry_but_this_isn't_it"). Le vrai flag est dans un fichier **non référence** par `[Content_Types].xml` : `ppt/slideMasters/hidden`, qui contient du base64 **avec des espaces** — il faut les retirer avant de decoder.

## Flag

```
academy{...}
```