---
title: "gogo"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#171"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/171-gogo.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# gogo

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/171-gogo.md) — challenge **#171**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #171 · **Résolu le** : 2026-11-25

## Énoncé

> enter_password (Go statique 32 bits) + service host:port

## Résolution

Méthode : **XOR de deux tableaux 32 octets + cassage MD5 de la seconde étape (ambush)**.

Binaire **Go statique 32 bits** avec ses symboles : `main.main`, `main.checkPassword`, `main.ambush`, `main.get_flag`. Étape 1 — `checkPassword` construit deux tableaux de 32 octets sur la pile puis les XOR : le premier est écrit en `mov BYTE [esp+8+n]` (ASCII `861836f13e3d627dfa375bdb8389214e`), le second en **dwords little-endian** (`0x5d47534a`, `0x54034541`, `0x0a5a025d`, `0x0d455753`, `0x555d0005`, `0x0e011054`, `0x4b575541`, `0x01465045`). Le XOR des deux donne le mot de passe **`reverseengineericanbarelyforward`**. Piege important : recopier le second tableau à la main conduit à des erreurs — il faut convertir chaque dword avec `to_bytes(4, 'little')`. Étape 2 — le binaire ne va pas directement au flag : `main.main` appelle `main.ambush`, qui affiche « This challenge is interrupted by psociety / What is the unhashed key? ». Le desassemblage d'`ambush` montre un appel à `crypto/md5.Sum` suivi de la comparaison avec la même chaîne `861836f13e3d627dfa375bdb8389214e` : c'est donc un **MD5 a casser**. `john --format=raw-md5 --wordlist=rockyou.txt` le resout immediatement en **`goldfish`**. Vérification locale avant d'attaquer le service : `printf 'reverseengineericanbarelyforward\ngoldfish\n' | ./enter_password` affiche `Flag is: academy{...}`, ce qui valide les deux entrées. `get_flag` lit alors `flag.txt` (visible dans les chaînes du binaire) et imprime le drapeau. Sur le service, le format de l'adresse dans l'énoncé est `host:port` sans `nc`, d'ou une regex adaptee.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/171/solve.py)