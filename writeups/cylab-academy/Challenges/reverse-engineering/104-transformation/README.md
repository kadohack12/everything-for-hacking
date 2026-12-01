---
title: "Transformation"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#104"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/104-transformation.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Transformation

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/104-transformation.md) — challenge **#104**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #104 · **Résolu le** : 2026-11-23

## Énoncé

> I wonder what this really is...
> [enc](https://challenge-files.cylabacademy.net/library/a66c4924e86aac8724fa7824ba587586d87c47254dc421afc3abeef71a039120/enc)
>
> ```
> ''.join([chr((ord(flag[i]) << 8) + ord(flag[i + 1])) for i in range(0, len(flag), 2)])
> ```

## Résolution

Méthode : **decodage 16 bits**.

Le fichier `enc` contient un caractère par paire d'octets du flag : `chr((ord(flag[i]) << 8) + ord(flag[i+1]))`. Pour decoder, on lit le fichier en **UTF-8** et on sépare chaque code en deux octets (octet haut, octet bas).

## Flag

```
academy{...}
```