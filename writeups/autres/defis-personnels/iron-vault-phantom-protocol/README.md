---
title: "IronVault: Phantom Protocol"
platform: "Défi personnel"
category: "reverse"
difficulty: "Hard"
os: "Linux"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [fullchain, crypto, reverse, lcg, aes, rust, elf]
status: published
---

# IronVault: Phantom Protocol — chaîne complète crypto + reverse

Un challenge en trois phases : casser un générateur pseudo-aléatoire pour déchiffrer un message,
récupérer la clé qui protège un binaire, puis inverser l'algorithme de vérification du binaire.

L'archive fournie contient `encrypt_zap.py`, `session.log` (fuite de deux états du PRNG),
`Z4P.enc` (AES-128-CBC) et `iron_vault.enc` (binaire ELF chiffré en AES-256-CBC).

## Déroulé

1. **Cryptanalyse** — le script utilise un LCG maison (`m = 2**32`, `a = 1664525`,
   `c = 1013904223`). Deux états fuités dans `session.log` suffisent à retrouver la graine, donc à
   régénérer le flux et à déchiffrer `Z4P.enc`.
2. **Déverrouillage** — la clé AES-256 est extraite du message déchiffré, ce qui ouvre
   `iron_vault.enc` et donne un binaire ELF.
3. **Reverse** — le binaire est en Rust, avec un anti-debug à contourner et un algorithme ARX
   sur 256 bits à inverser pour produire l'entrée attendue.

## Flag

`FLAG{...}`

## Writeup complet

Le détail des trois phases, les scripts et les captures sont dans le PDF :
[`writeup_iron_vault_phantom_protocol.pdf`](assets/writeup_iron_vault_phantom_protocol.pdf).
