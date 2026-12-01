---
title: "la cifra de"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#3"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/3-la-cifra-de.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# la cifra de

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/3-la-cifra-de.md) — challenge **#3**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #3 · **Résolu le** : 2026-11-23

## Énoncé

> I found this cipher in an old book.

## Résolution

Méthode : **vigenere avec clé derivee du clair connu**.

Le message est chiffré en Vigenere. On connait un fragment de clair probable : `Brftsk ip Volpnexj` = `Blaise de Vigenere`. En calculant (chiffre - clair) mod 26 on obtient la sequence `a,g,f,l,a,g,f,l...` -> la clé est **`flag`** avec un décalage de 3 dans le message. Déchiffre, le texte parle de Bellaso et du chiffre de Vigenere, et le flag est à la fin.

## Flag

```
academy{...}
```