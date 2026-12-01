---
title: "YaraRules0x100"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#483"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/483-yararules0x100.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# YaraRules0x100

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/483-yararules0x100.md) — challenge **#483**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #483 · **Résolu le** : 2026-11-24

## Énoncé

> socat - TCP:xebec.cylabacademy.net:<port>

## Résolution

Méthode : **regle YARA soumise à un checker de 64 testcases (faux négatifs + faux positifs)**.

Le zip (mot de passe `picoctf`) contient `suspicious.exe`, un PE32 **compresse UPX** : `strings` ne donne rien tant qu'on ne le decompresse pas avec `upx -d` (26 624 -> 40 960 octets). Le binaire est un faux malware avec anti-debug, et l'énoncé demande d'écrire des regles YARA puis de les soumettre à un service (`socat - TCP:host:port`). Le protocole : envoyer le contenu de la regle puis fermer l'écriture (EOF) ; le serveur teste la regle sur **64 cas** et rapporte separement les faux négatifs et les faux positifs. Pieges : un simple `condition: true` échoue en faux positif, et fermer la connexion trop vite après l'envoi fait répondre « Your rulefile was empty » (il faut un court delai avant le shutdown). La regle gagnante combine le magic `{4D 5A}`, la chaîne distinctive `YaraRules0x100`, `UPX`/`NtQuery`, et le motif large `debugger process`. Logique : exiger le magic PE plus un marqueur unique evite les faux positifs, tandis que la branche `$str5` couvre les variantes recompressees.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/483/solve.py)