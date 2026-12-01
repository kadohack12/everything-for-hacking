---
title: "Mind your Ps and Qs"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#162"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/162-mind-your-ps-and-qs.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Mind your Ps and Qs

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/162-mind-your-ps-and-qs.md) — challenge **#162**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #162 · **Résolu le** : 2026-11-23

## Énoncé

> In RSA, a small $$e$$ value can be problematic, but what about $$N$$? Can you decrypt this?
> [values](https://challenge-files.cylabacademy.net/library/4a3b1aca528881eece43ed483e527d3700c5e388eb5ab2291015dbd67a809f31/values)

## Résolution

Méthode : **RSA + factordb + inversion**.

RSA a petit N : factoriser n donne p et q, puis `d = e^-1 mod phi`, `m = c^d mod n`. Le clair obtenu est **inverse** (`ymedaca` -> `academy`) : toujours tester le reverse. Pollard rho/Fermat echouent ici, factordb.com donne la factorisation.

## Flag

```
academy{...}
```