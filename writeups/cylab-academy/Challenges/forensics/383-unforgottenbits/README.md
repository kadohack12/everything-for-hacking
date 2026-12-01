---
title: "UnforgottenBits"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#383"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/383-unforgottenbits.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# UnforgottenBits

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/383-unforgottenbits.md) — challenge **#383**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #383 · **Résolu le** : 2026-11-25

## Énoncé

> disk.flag.img (1 Go) + 4 BMP de la galerie

## Résolution

Méthode : **steghide (mot de passe LoL) + AES-256-CBC avec sel/clé/IV spécifiques**.

Image disque de 1 Go (`disk.flag.img`) a analyser. Le writeup donne la chaîne complète, que j'ai reexecutee pas à pas. Étape 1 : extraire les 4 images de la galerie (`home/yone/gallery/{1,2,3,7}.bmp`) avec `fls`/`icat` de sleuthkit. Étape 2 : un log IRC (`irclogs/01/04/#avidreader13.log`) révèle la méthode — **steghide** avec le mot de passe `akalibardzyratrundle`, puis **AES-256-CBC**. Les images 1, 2 et 3 se decodent bien et donnent des ebooks Gutenberg (Les Miserables, Dracula, Frankenstein) : ce sont des leurres, `grep` n'y trouve aucun flag. L'image **7.bmp** refuse ce mot de passe. Étape 3 : le writeup explique que le mot de passe de 7.bmp est compose de **champions de League of Legends** (indice : les notes `1.txt`/`2.txt`/`3.txt` contiennent `chizazerite`, `guldulheen`, et surtout `yasuoaatrox...`), a casser avec `stegcracker`. Le mot de passe est **`yasuoaatroxashecassiopeia`**. Étape 4 : les 560 octets extraits se déchiffrent avec `openssl enc -aes-256-cbc -d -S 2350e88cbeaf16c9 -K a9f86b...36da -iv 908458e4...119f` (sel, clé et IV differents de ceux des trois autres images, encore un piege) et donnent une liste de clients ressemblant à une bibliotheque, avec la ligne `academy{...}`. Lecons : (1) plusieurs jeux de parametres de chiffrement cohabitent, il faut traiter chaque image separement ; (2) trois des quatre images sont des leurres plausibles ; (3) le vrai secret passe par un mot de passe thematique a casser, pas par une analyse forensique directe.

## Flag

```
academy{...}
```

## Ce qu'il faut retenir

steghide exige une passphrase : elle est souvent dans les metadonnees.

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/383/solve.py)