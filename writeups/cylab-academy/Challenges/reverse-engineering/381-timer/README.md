---
title: "timer"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#381"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/381-timer.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# timer

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/381-timer.md) — challenge **#381**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #381 · **Résolu le** : 2026-11-23

## Énoncé

> You will find the flag after analysing this apk
> Download [here](https://challenge-files.cylabacademy.net/library/b31248aec6287cbe220d0dbfa55e216b87e6175b3561d441062bfdd018f3cacc/timer.apk).

## Résolution

Méthode : **unzip APK + grep dex**.

L'APK contient plusieurs `classes*.dex`. Un simple `grep -a 'academy{'` sur le contenu decompresse trouve le flag en clair dans `classes3.dex`.

## Flag

```
academy{...}
```