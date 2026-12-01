---
title: "reverse_cipher"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#79"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/79-reverse-cipher.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# reverse_cipher

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/79-reverse-cipher.md) — challenge **#79**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #79 · **Résolu le** : 2026-11-24

## Énoncé

> We have recovered a [binary](https://challenge-files.cylabacademy.net/library/4de47cc73b1c6e4976e058249b7181cfe15c64e28b5a4a0a54edefdf6608f118/rev) and a [text file](https://challenge-files.cylabacademy.net/library/4de47cc73b1c6e4976e058249b7181cfe15c64e28b5a4a0a54edefdf6608f118/rev_this). Can you reverse the flag.

## Résolution

Méthode : **inversion de transformation**.

Le binaire lit `flag.txt` et écrit `rev_this` : les 8 premiers caractères sont inchangés, puis pour i de 8 a 22 les positions **paires sont incrementees de 5** et les **impaires decrementees de 2** ; le dernier caractère est inchangé. On inverse simplement l'opération.

## Flag

```
academy{...}
```