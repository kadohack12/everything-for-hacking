---
title: "Vigenere"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#316"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/316-vigenere.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Vigenere

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/316-vigenere.md) — challenge **#316**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #316 · **Résolu le** : 2026-11-23

## Énoncé

> Can you decrypt this message?
> Decrypt this [message](https://challenge-files.cylabacademy.net/library/848831bc0df5e68fe8f320c91c47f635bce35a7c8236c696f9478bfaf39cfd10/cipher.txt) using this key "CYLAB".

## Résolution

Méthode : **vigenere clé CYLAB**.

Le fichier `cipher.txt` contient `caldfow{...}` et l'énoncé donne la clé **CYLAB**. Déchiffrement de Vigenere : `p = (c - k) mod 26` sur les lettres seulement, la clé se répète en ignorant la ponctuation.

## Flag

```
academy{...}
```