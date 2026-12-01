---
title: "Wireshark twoo twooo two twoo..."
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#110"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/110-wireshark-twoo-twooo-two-twoo.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Wireshark twoo twooo two twoo...

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/110-wireshark-twoo-twooo-two-twoo.md) — challenge **#110**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #110 · **Résolu le** : 2026-11-23

## Énoncé

> Can you find the flag?
> [shark2.pcapng](https://challenge-files.cylabacademy.net/library/539e234c40631ade42eca2ae91c7a24a8f1b7165b6f6ef60d2dc8c15415ae096/shark2.pcapng)

## Résolution

Méthode : **exfiltration DNS base64**.

Le pcap contient une **exfiltration DNS** : chaque requête vers `<base64>.reddshrimpandherring.com` transporte un fragment du flag. En ne gardant que les fragments dont le decodage est du texte propre et en les remettant dans l'ordre des frames, on obtient le flag. Les réponses HTTP `/flag` sont des leurres.

## Flag

```
academy{...}
```