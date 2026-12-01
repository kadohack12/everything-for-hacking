---
title: "Nice netcat..."
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#156"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/156-nice-netcat....md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Nice netcat...

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/156-nice-netcat....md) — challenge **#156**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Général Skills · **Difficulté** : Easy · **Épreuve** : picoCTF 2019

**Challenge** : #156

## Énoncé

> There is a nice program that you can talk to by using this command in a shell: `$ nc chatelaine.cylabacademy.net 47552`, but it doesn't speak English...

**Entrée** : service TCP (endpoint fourni au démarrage)

## Résolution

Connexion `nc`, le service envoie 39 nombres. Conversion ASCII (`chr(n)` pour chaque valeur) → le flag apparaît. Premier nombre 97 = 'a'.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

« doesn't speak English » = les octets sont en décimal. `chr()` sur toute la liste, pas un par un.