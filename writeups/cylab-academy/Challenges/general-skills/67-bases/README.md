---
title: "Bases"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#67"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/67-bases.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Bases

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/67-bases.md) — challenge **#67**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #67

## Énoncé

> What does this `bDNhcm5fdGgzX3IwcDM1` mean? I think it has something to do with bases.

**Entrée** : —

## Résolution

Chaîne en base64 (alphabet `A-Za-z0-9+/`, longueur multiple de 4 attendue). `base64.b64decode('bDNhcm5fdGgzX3IwcDM1')` → `l3arn_th3_r0p35`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

« bases » dans l'énoncé = base64/base32/hex. Reconnaître l'alphabet avant de décoder.