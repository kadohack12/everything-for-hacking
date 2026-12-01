---
title: "Wireshark doo dooo do doo..."
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#115"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/115-wireshark-doo-dooo-do-doo.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Wireshark doo dooo do doo...

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/115-wireshark-doo-dooo-do-doo.md) — challenge **#115**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #115 · **Résolu le** : 2026-11-23

## Énoncé

> Can you find the flag?
> [shark1.pcapng](https://challenge-files.cylabacademy.net/library/e43f1616b24c48529987bf5cce4c1c835cabce4dee3c80db64593dc0ef11d8d5/shark1.pcapng)

## Résolution

Méthode : **ROT13 dans un objet HTTP**.

Le pcap contient un objet HTTP `/` dont le corps est du texte en **ROT13** : `Gur synt vf npnqrzl{...}` se decode en `The flag is academy{...}`.

## Flag

```
academy{...}
```