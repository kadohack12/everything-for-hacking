---
title: "Mob psycho"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#420"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/420-mob-psycho.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Mob psycho

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/420-mob-psycho.md) — challenge **#420**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #420 · **Résolu le** : 2026-11-23

## Énoncé

> Can you handle APKs?
>
> Download the android apk [here](https://challenge-files.cylabacademy.net/library/1a512a3cd1665abd303e0ce89b954eb939e750f97b7e6ec2f176efddebbe9e86/mobpsycho.apk).

## Résolution

Méthode : **unzip APK + hex**.

L'APK contient `res/color/flag.txt` dont le contenu est une chaîne **hexadécimale**. Un simple `bytes.fromhex()` donne le flag.

## Flag

```
academy{...}
```