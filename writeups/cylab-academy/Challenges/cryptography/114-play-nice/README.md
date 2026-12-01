---
title: "Play Nice"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#114"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/114-play-nice.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Play Nice

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/114-play-nice.md) — challenge **#114**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #114 · **Résolu le** : 2026-11-25

## Énoncé

> nc chatelaine.cylabacademy.net <port>

## Résolution

Méthode : **chiffre de Playfair 6x6 : déchiffrement avec la clé publiée en clair**.

Le service imprime en clair l'**alphabet** (36 caractères, carré 6x6) qui sert de clé, puis le **message chiffre**, et demande le clair. Le code `playfair.py` fourni montre l'algorithme exact : carré 6x6 construit dans l'ordre de l'alphabet, et `encrypt_pair` décale de +1 en ligne si même ligne, de +1 en colonne si même colonne, sinon échange les colonnes. Le déchiffrement est donc le même algorithme avec **-1** à la place de +1 (et l'échange de colonnes inchangé). Détail utile : si la longueur du message est impaire, le chiffrement ajoute `{` en fin de texte — il faut donc retirer ce caractère du clair reconstruit avant de répondre. Le service répond « Congratulations! Here's the flag: ... » avec un flag **sans format standard** (une simple chaîne hexadécimale), conformément à l'énoncé.

## Flag

```
8fc275985377ab6a0d9aa40eeaa7dd29
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/114/solve.py)