---
title: "college-rowing-team"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#212"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/212-college-rowing-team.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# college-rowing-team

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/212-college-rowing-team.md) — challenge **#212**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #212 · **Résolu le** : 2026-11-23

## Énoncé

> I just joined my college's rowing team! To make a good first impression, I started sending my teammates positive automated messages every day. I even send them flags from time to time!

## Résolution

Méthode : **petit exposant + racine cubique**.

`e = 3` et le message est court : `m^3 < n`, donc le chiffre est exactement `m^3` sans reduction modulaire. Une simple racine cubique entiere redonne le clair pour chacun des 12 messages.

## Flag

```
picoCTF{...}
```