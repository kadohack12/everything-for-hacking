---
title: "NANO-CORE // Projet Sentinel"
platform: "Défi personnel"
category: "reverse"
difficulty: "Insane"
os: "Linux"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [reverse, anti-analysis, anti-debug, ghidra, ida, elf, crypto]
status: published
---

# NANO-CORE // Projet Sentinel — reverse d'un binaire anti-analyse

Un ELF 64 bits `nanomite_vault`, strippé, présenté comme un processeur de guidage qui refuse
l'attachement de débogueurs classiques et dont la logique interne rejette toute trace linéaire.

```
$ file nanomite_vault
nanomite_vault: ELF 64-bit LSB executable, x86-64, stripped
$ ./nanomite_vault "AAAA"
[-] Access Denied.
```

## Déroulé

1. **Analyse dynamique** — tentative de débogage, et ce que le binaire fait quand il détecte
   `ptrace` ou un environnement d'analyse.
2. **Rétro-ingénierie statique** — Ghidra et IDA pour retrouver la fonction de vérification
   malgré l'absence de symboles.
3. **Algorithme cryptographique** — la routine de contrôle n'est pas une simple comparaison :
   elle transforme l'entrée avant de la valider.
4. **Résolution** — reconstruction de la transformation inverse et validation finale.

## Flag

`FLAG{...}`

## Writeup complet

Le détail des phases, les captures Ghidra et le script de résolution sont dans le PDF :
[`writeup_nanocore_projet_sentinel.pdf`](assets/writeup_nanocore_projet_sentinel.pdf).
