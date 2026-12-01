---
title: "Access_Control"
platform: "CyLab Academy"
category: "blockchain"
difficulty: "—"
os: "—"
challenge: "#723"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/blockchain/723-access-control.md"
tags: [cylab-academy, blockchain, picoctf]
status: published
---

# Access_Control

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/blockchain/723-access-control.md) — challenge **#723**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Blockchain · **Challenge** : #723 · **Résolu le** : 2026-11-24

## Énoncé

> eth node xebec.cylabacademy.net:<port>

## Résolution

Méthode : **fonction changeOwner sans contrôle d'acces**.

Contrat Solidity 0.8 avec une fonction `changeOwner(address)` declaree **`public` sans aucun contrôle d'acces** (pas de `onlyOwner`) : n'importe qui peut s'attribuer la propriété, puis appeler `solve()` qui exige `msg.sender == owner` et declenche `FlagRevealed`. Deux transactions suffisent : `changeOwner(<mon adresse>)` puis `solve()`, et `getFlag()` renvoie le secret. Point technique : le noeud n'expose pas de compte deverrouille, il fallait donc signer soi-même. J'ai écrit `ethlight.py` : keccak-256 (pycryptodome), RLP, et ECDSA secp256k1 en Python pur, avec signature legacy EIP-155 (`v = recid + 35 + 2*chainId`, normalisation low-s et bascule du recid). Vérification : l'adresse derivee de la clé privee correspond exactement a celle du joueur, ce qui valide l'implementation avant d'envoyer quoi que ce soit.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/723/solve.py)