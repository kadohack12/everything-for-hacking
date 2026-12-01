---
title: "Bitlocker-1"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#453"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/453-bitlocker-1.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Bitlocker-1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/453-bitlocker-1.md) — challenge **#453**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #453 · **Résolu le** : 2026-11-25

## Énoncé

> bitlocker-1.dd (100 Mo)

## Résolution

Méthode : **BitLocker : cassage du mot de passe (john+rockyou) puis cryptsetup bitlk**.

Image disque BitLocker de 100 Mo. `cryptsetup bitlkDump` lit les metadonnees sans mot de passe : version 2, AES-128-CBC, description « DESKTOP-EKVR84B New Volume », deux keyslots (0 = recovery passphrase, 1 = passphrase utilisateur) et un FVEK. L'énoncé dit que Jacky utilise « a simple password » : `bitlocker2john -i bitlocker-1.dd` extrait les hachages, et `john --wordlist=rockyou.txt` les casse en quelques minutes — le mot de passe est **jacqueline** (valable pour les deux slots). Ensuite `cryptsetup open --type bitlk --key-file=pw.txt bitlocker-1.dd bl1` crée /dev/mapper/bl1, un `mount -o ro` donne acces à la partition NTFS et `flag.txt` contient le drapeau. Note : cryptsetup >= 2.3 gere BitLocker nativement, dislocker n'est pas nécessaire. Fichier récupère depuis le dossier Telechargements de l'utilisateur pour eviter un telechargement de 100 Mo.

## Flag

```
academy{...}
```