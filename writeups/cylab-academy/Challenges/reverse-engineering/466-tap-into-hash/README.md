---
title: "Tap into Hash"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#466"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/466-tap-into-hash.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Tap into Hash

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/466-tap-into-hash.md) — challenge **#466**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #466 · **Résolu le** : 2026-11-23

## Énoncé

> Can you make sense of this source code file and write a function that will decode the given encrypted file content?
> Find the encrypted file [here](https://challenge-files.cylabacademy.net/library/e6633c386f37056f8c7173364a60cd48236fb1e99e10556725ec2c0c39614e02/enc_flag). It might be good to analyze [source file](https://challenge-files.cylabacademy.net/library/e6633c386f37056f8c7173364a60cd48236fb1e99e10556725ec2c0c39614e02/block_chain.py) to get the flag.

## Résolution

Méthode : **déchiffrement XOR du blockchain**.

`block_chain.py` chiffre une chaîne de hashes de blocs par XOR repetitif avec `sha256(key)[:16]`, après y avoir insere le flag au milieu. Le fichier `enc_flag` donne la clé et le chiffre : un XOR avec `sha256(key)[:16]` puis depadding PKCS#7 révèle le flag au milieu de la chaîne de hashes.

## Flag

```
academy{...}
```