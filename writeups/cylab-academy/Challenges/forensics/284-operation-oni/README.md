---
title: "Opération Oni"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#284"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/284-operation-oni.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Opération Oni

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/284-operation-oni.md) — challenge **#284**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #284 · **Résolu le** : 2026-11-24

## Énoncé

> Download this disk image, find the key and log into the remote machine.
>
> Note: if you are using the webshell, download and extract the disk image into
> `/tmp` not your home directory.

## Résolution

Méthode : **clé SSH dans l'image disque**.

Image a deux partitions. Dans la 2e (offset 206848), `/root/.ash_history` montre un `ssh-keygen` et `/root/.ssh/id_ed25519` (inode 2345) contient la clé privee. Il faut la copier hors de `/mnt/c` et `chmod 600` pour que ssh l'accepte.

## Flag

```
academy{...}
```