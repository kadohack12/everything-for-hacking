---
title: "It is my Birthday 2"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#169"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/169-it-is-my-birthday-2.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# It is my Birthday 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/169-it-is-my-birthday-2.md) — challenge **#169**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #169 · **Résolu le** : 2026-11-25

## Énoncé

> invite.pdf + shattered-1/2.pdf (shattered.io)

## Résolution

Méthode : **collision SHA-1 a préfixe fixe + suffixe impose de 1000 octets**.

L'énoncé demande d'uploader **deux PDF valides, differents, mais de même SHA-1**, dont les **1000 derniers octets** sont identiques a ceux d'un `invite.pdf` fourni. Premier faux diagnostic : j'ai d'abord tente une collision **MD5** (paire `poeMD5_A/B.pdf` de corkami/collisions, vérifiée : même MD5 `b347b04f...`, contenus differents) — le service a repondu « You are not invited! ». Le writeup precise qu'il s'agit de **SHA-1** : le challenge repose sur SHAttered (Stevens et al.), première collision SHA-1 pratique entre deux PDF. Méthode : (1) récupérer `shattered-1.pdf` et `shattered-2.pdf` sur shattered.io (422 435 octets chacun, SHA-1 identique `38762cf7f55934b3...`, contenus differents — collision a préfixe fixe, donc tout suffixe commun conserve l'égalité des hashes) ; (2) récupérer l'`invite.pdf` (2 247 830 octets) ; (3) **concaténer a chacun des deux shattered les 1000 derniers octets de l'invite**. Resultat vérifie : SHA-1 `133f99dc4ac356ad...` identique pour les deux fichiers, contenus differents, et les 1000 derniers octets correspondent bien à l'invite (SHA-1 de la queue : `9bc110fe8b6b5561...`). L'upload renvoie alors le flag. Points clés : ne pas confondre MD5 et SHA-1 (le nom « Birthday » evoque la collision, pas l'algorithme) ; et la propriété de collision a préfixe fixe est ce qui permet d'ajouter un suffixe impose sans casser la collision.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/169/solve.py)