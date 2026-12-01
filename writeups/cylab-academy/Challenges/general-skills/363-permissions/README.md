---
title: "Permissions"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#363"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/363-permissions.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Permissions

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/363-permissions.md) — challenge **#363**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #363 · **Résolu le** : 2026-11-23

## Énoncé

> Can you read files in the root file?

## Résolution

Méthode : **sudo vi -> shell root**.

SSH en `picoplayer`, puis `sudo -l` montre `(ALL) /usr/bin/vi`. Escalade classique via l'editeur : `sudo vi -c ':!cat /challenge/metadata.json' -c ':q!' /dev/null`. Le fichier `metadata.json` contient le flag.

## Flag

```
academy{...}
```