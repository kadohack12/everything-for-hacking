---
title: "hashcrack"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#475"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/475-hashcrack.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# hashcrack

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/475-hashcrack.md) — challenge **#475**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #475 · **Résolu le** : 2026-11-23

## Énoncé

> A company stored a secret message on a server which got breached due to the admin using weakly hashed passwords. Can you gain access to the secret stored within the server?

## Résolution

Méthode : **craquage MD5/SHA1/SHA256**.

Le service demande de casser trois hashes successifs : MD5 `482c811da5d5b4bc6d497ffa98491e38` = `password123`, SHA-1 `b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3` = `letmein`, puis SHA-256 `916e8c4f...` = `qwerty098` (trouve dans rockyou.txt).

## Flag

```
academy{...}
```