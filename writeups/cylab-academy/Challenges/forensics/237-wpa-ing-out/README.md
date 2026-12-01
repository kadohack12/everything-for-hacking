---
title: "WPA-ing Out"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#237"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/237-wpa-ing-out.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# WPA-ing Out

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/237-wpa-ing-out.md) — challenge **#237**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #237

## Énoncé

> I thought that my password was super-secret, but it turns out that passwords passed over the AIR can be CRACKED, especially if I used the same wireless network password as one in the rockyou.txt credential dump.
> Use this '[pcap file](https://challenge-files.cylabacademy.net/library/14d2e2f2da78ce901cceaff734ed2bca4555097ceb52f486e7836a799b411adc/wpa-ing_out.pcap)' and the rockyou wordlist. The flag should be entered in the academy{...} format.

## Résolution

`aircrack-ng -w rockyou.txt wpa-ing_out.pcap` : le handshake craque avec `mickeymouse`.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un pcap 802.11 + rockyou se craque en quelques secondes si le mot de passe est faible.