---
title: "Flags"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#31"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/31-flags.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Flags

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/31-flags.md) — challenge **#31**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #31 · **Résolu le** : 2026-11-23

## Énoncé

> What do the [flags](https://challenge-files.cylabacademy.net/library/187296d0c352a8451662153842fc9794b9f247a1ac949978113ddfcb9a1bb76f/flag.png) mean?

## Résolution

Méthode : **drapeaux de signalisation maritime (ICS)**.

L'image contient 20 drapeaux du **Code International de Signaux** plus `{` et `}`. Les 7 premiers epellent PICOCTF (P=bleu a carré blanc, I=jaune a disque noir, C=rayures bleu-blanc-rouge, O=diagonale rouge/jaune, C, T=rouge-blanc-bleu vertical, F=blanc a losange rouge). La suite donne `F1AG5AND5TUFF`. **Particularite** : ce challenge conserve le format `PICOCTF{}` au lieu de `academy{}`.

## Flag

```
PICOCTF{...}
```