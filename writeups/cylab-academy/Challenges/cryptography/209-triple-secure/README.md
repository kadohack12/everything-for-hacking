---
title: "triple-secure"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#209"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/209-triple-secure.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# triple-secure

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/209-triple-secure.md) — challenge **#209**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #209 · **Résolu le** : 2026-11-23

## Énoncé

> To get the flag, you must break RSA not once, but three times!

## Résolution

Méthode : **gcd des modules partages**.

Trois modules RSA partagent leurs facteurs deux a deux : `n1 = pq`, `n2 = pr`, `n3 = qr`. Un simple `gcd(n1, n2)` donne p, etc. On inverse ensuite les trois chiffrements successifs (dans l'ordre inverse) avec les phi correspondants.

## Flag

```
picoCTF{...}
```