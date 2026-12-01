---
title: "credstuff"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#261"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/261-credstuff.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# credstuff

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/261-credstuff.md) — challenge **#261**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #261 · **Résolu le** : 2026-11-23

## Énoncé

> We found a leak of a blackmarket website's login credentials. Can you find the
> password of the user `cultiris` and successfully decrypt it?
> Download the leak [here](https://challenge-files.cylabacademy.net/library/7f760cee144ac7237469fd6bfab7c748d6f1d101ca47c101187ca7d8f5c721f0/leak.tar).
>
> The first user in `usernames.txt` corresponds to the first password in
> `passwords.txt`. The second user corresponds to the second password, and so on.

## Résolution

Méthode : **index parallele + ROT13**.

`leak.tar` contient `usernames.txt` et `passwords.txt` (505 lignes chacun, listes paralleles). On cherche `cultiris` à l'index i et on prend le mot de passe au même index : `npnqrzl{...}`, qui est du **ROT13** -> `academy{...}`.

## Flag

```
academy{...}
```