---
title: "spelling-quiz"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#210"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/210-spelling-quiz.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# spelling-quiz

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/210-spelling-quiz.md) — challenge **#210**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #210 · **Résolu le** : 2026-11-23

## Énoncé

> I found the flag, but my brother wrote a program to encrypt all his text files. He has a spelling quiz study guide too, but I don't know if that helps.

## Résolution

Méthode : **substitution + vote majoritaire**.

`public.zip` contient `encrypt.py` (substitution monoalphabetique des a-z), `flag.txt` chiffre et `study-guide.txt` avec 272 543 mots chiffres. Chaque mot chiffre est compare aux mots anglais de même MOTIF (même longueur + même schema de repetitions). On ne garde que les mots a <= 3 candidats, on fait VOTER chaque paire lettre-chiffree -> lettre-claire, et la majorite donne les 26 correspondances.

## Flag

```
picoCTF{...}
```