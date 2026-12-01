---
title: "Smart_Overflow"
platform: "CyLab Academy"
category: "blockchain"
difficulty: "—"
os: "—"
challenge: "#760"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/blockchain/760-smart-overflow.md"
tags: [cylab-academy, blockchain, picoctf]
status: published
---

# Smart_Overflow

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/blockchain/760-smart-overflow.md) — challenge **#760**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Blockchain · **Challenge** : #760 · **Résolu le** : 2026-11-24

## Énoncé

> eth node xebec.cylabacademy.net:<port>

## Résolution

Méthode : **integer overflow uint256 sur le solde (Solidity 0.6)**.

Contrat `IntOverflowBank` en **Solidity `^0.6.12`** : avant 0.8, les opérations sur `uint256` ne sont pas verifiees et **debordent silencieusement**. La fonction `deposit(uint256 amount)` fait `balances[msg.sender] += amount` puis teste `if (!revealed && balances[msg.sender] < amount)` pour révéler le flag, ce qui est impossible normalement. On exploite le wrap : `deposit(1)` met le solde a 1, puis `deposit(2^256 - 1)` calcule `1 + (2^256-1) = 0` modulo 2^256, donc le solde devient 0, or `0 < 2^256-1` est vrai -> `revealed = true`. `getFlag()` renvoie alors le secret. Deux transactions suffisent, sans ether (le montant est un parametre, pas une valeur envoyee). Signature maison avec `ethlight.py` (keccak + RLP + ECDSA secp256k1, EIP-155) car le noeud n'expose aucun compte deverrouille.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/760/solve.py)
- [`_z_760info.json`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/760/_z_760info.json)