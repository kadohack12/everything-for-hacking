---
title: "Neuron Meet 0"
platform: "CyLab Academy"
category: "artificial-intelligence"
difficulty: "—"
os: "—"
challenge: "#771"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/artificial-intelligence/771-neuron-meet-0.md"
tags: [cylab-academy, artificial-intelligence, picoctf]
status: published
---

# Neuron Meet 0

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/artificial-intelligence/771-neuron-meet-0.md) — challenge **#771**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Artificial Intelligence · **Challenge** : #771 · **Résolu le** : 2026-11-23

## Énoncé

> Probe a 1D perceptron over the network. Send it numbers and watch whether the neuron fires or not. Use those responses to figure out the decision boundary, then line up the last eight outputs to read the ASCII for `p` (`01110000`) and you'll earn the flag.

## Résolution

Méthode : **bissection du seuil + sequence ASCII**.

Un perceptron 1D répond `w*x + b >= 0`. En bissectant sur [-10, 10] on trouve le seuil, puis on choisit 8 valeurs distinctes (pas de repetition consecutive) pour produire la sequence `01110000` = ASCII 'p'.

## Flag

```
academy{...}
```