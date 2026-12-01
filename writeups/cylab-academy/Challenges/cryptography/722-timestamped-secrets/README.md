---
title: "Timestamped Secrets"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#722"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/722-timestamped-secrets.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Timestamped Secrets

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/722-timestamped-secrets.md) — challenge **#722**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #722 · **Résolu le** : 2026-11-23

## Énoncé

> Someone encrypted a message using AES in ECB mode but they weren’t very careful with their key. Turns out it’s derived from something as simple as the current time!
> Can you uncover the key and decrypt the flag?
> Download the encrypted message: [message](https://challenge-files.cylabacademy.net/library/19f6ce60f219eddc3613ac4b301bea75a863ddca9e9230c50c8d72fe36ce2a21/message.txt)
> You may also find the encryption script helpful: [code](https://challenge-files.cylabacademy.net/library/19f6ce60f219eddc3613ac4b301bea75a863ddca9e9230c50c8d72fe36ce2a21/encryption.py)

## Résolution

Méthode : **bruteforce du timestamp**.

La clé AES est `sha256(str(int(time.time())))[:16]` et l'énoncé donne un timestamp approximatif. En balayant les timestamps autour de la valeur indiquee, celui qui donne un clair commencant par `academy{` est le bon (ici delta = 0).

## Flag

```
academy{...}
```