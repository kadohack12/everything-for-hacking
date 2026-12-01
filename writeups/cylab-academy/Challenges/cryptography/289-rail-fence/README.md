---
title: "rail-fence"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#289"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/289-rail-fence.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# rail-fence

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/289-rail-fence.md) — challenge **#289**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #289 · **Résolu le** : 2026-11-23

## Énoncé

> A type of transposition cipher is the rail fence cipher, which is described
> [here](https://en.wikipedia.org/wiki/Rail_fence_cipher). Here is one such
> cipher encrypted using the rail fence with 4 rails. Can you decrypt it?
> Download the message [here](https://challenge-files.cylabacademy.net/library/d6cea3d41550d2d3e365dd3a7ea99fe9b44fe5fa437d1c921b5134a2070894a5/message.txt).
>
> The decoded message names a phrase. Put that phrase, and nothing else, in the
> academy flag format: `academy{...}`.

## Résolution

Méthode : **rail fence 4 rails**.

Transposition rail fence a 4 rails. On reconstruit le motif en zigzag (0,1,2,3,2,1,0,...), on repartit le texte chiffre par lignes selon le nombre de caractères de chaque rail, puis on relit dans l'ordre du motif.

## Flag

```
academy{...}
```