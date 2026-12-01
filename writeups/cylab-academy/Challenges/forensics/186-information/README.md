---
title: "information"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#186"
date: 2026-11-27
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/186-information.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# information

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/186-information.md) — challenge **#186**,
> résolu le 2026-11-27. Flags tronqués.

**Catégorie** : Forensics · **Difficulté** : Easy · **Épreuve** : picoCTF 2021

**Challenge** : #186

## Énoncé

> Files can always be changed in a secret way. Can you find the secret?

**Fichier** : `cat.jpg (878 136 o)`

## Résolution

`exiftool` sur l'image. Le champ **License** contient une chaîne base64 `YWNhZGVteXt0aGVfbTN0YWRhdGFfMXNfbW9kaWZpZWR9` → décodée, elle donne le flag. Le champ Copyright (« PicoCTF ») ne sert que d'indice.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

- Toujours `file` + lecture brute avant d'imaginer une technique.
- Le ROT13 et le base64 sont des **encodages**, pas du chiffrement : ils se décodent en une ligne.
- En forensics d'image, l'information utile est souvent dans les **métadonnées**, pas dans les pixels.