---
title: "Trivial Flag Transfer Protocol"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#103"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/103-trivial-flag-transfer-protocol.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Trivial Flag Transfer Protocol

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/103-trivial-flag-transfer-protocol.md) — challenge **#103**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #103 · **Résolu le** : 2026-11-23

## Énoncé

> Figure out how they moved the flag.
> [tftp.pcapng](https://challenge-files.cylabacademy.net/library/c867f9c01ef11f33b38ca48b413b5b9b3067891682c49225c0cc97c32bcb4082/tftp.pcapng)

## Résolution

Méthode : **export TFTP + ROT13 + steghide**.

Le pcap contient du **TFTP**. `tshark --export-objects tftp` sort `plan`, `program.deb` (steghide) et trois BMP. `plan` est en **ROT13** : "I USED THE PROGRAM AND HID IT WITH-DUEDILIGENCE". `steghide extract -sf picture3.bmp -p DUEDILIGENCE` donne le flag. Piege : le pcap fait 52 Mo, un telechargement tronque a 14 Mo ne contient pas picture2/3.

## Flag

```
academy{...}
```