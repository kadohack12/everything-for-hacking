---
title: "john_pollard"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#6"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/6-john-pollard.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# john_pollard

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/6-john-pollard.md) — challenge **#6**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #6 · **Résolu le** : 2026-11-23

## Énoncé

> Sometimes RSA certificates are breakable
> Certificates: [certificates](https://challenge-files.cylabacademy.net/library/3eb471c919b06785e45c7aeefd03b3f17638a2d190e3bc31ee3b5cec01832ac8/cert)

## Résolution

Méthode : **factorisation RSA (Pollard rho)**.

Le certificat X.509 à un module RSA de **53 bits** seulement (`4966306421059967`). Pollard rho le factorise instantanement en `67867967 x 73176001` (deux premiers). Le flag est la paire de facteurs.

## Flag

```
academy{...}
```