---
title: "Eavesdrop"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#264"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/264-eavesdrop.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Eavesdrop

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/264-eavesdrop.md) — challenge **#264**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #264 · **Résolu le** : 2026-11-23

## Énoncé

> Download this packet capture and find the flag.
> - [Download packet capture](https://challenge-files.cylabacademy.net/library/c977944192b56a1ea682a56c80d1b9622b72b63a3750b24b7a597d9726edbc9d/capture.flag.pcap)

## Résolution

Méthode : **pcap -> mot de passe -> openssl des3**.

Le pcap contient une conversation en clair ou un utilisateur donne la commande `openssl des3 -d -salt -in file.des3 -out file.txt -k supersecretpassword123`. Le fichier `file.des3` se trouve dans un autre flux TCP (signature `Salted__`) : on l'extrait et on le déchiffre avec ce mot de passe.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

Un pcap se lit par flux (`-z follow,tcp,ascii`), pas paquet par paquet.