---
title: "Investigative Reversing 1"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#27"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/27-investigative-reversing-1.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Investigative Reversing 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/27-investigative-reversing-1.md) — challenge **#27**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #27 · **Résolu le** : 2026-11-25

## Énoncé

> A binary and three images.

## Résolution

Méthode : **multi-artifact split**.

Même schema que IR0 (append en fin de PNG) mais le flag est **decoupe entre trois
images**, et l'ordre d'écriture est melange. Le desassemblage de `main` donne exactement :

| image | octets ecrits |
|---|---|
| `mystery.png` (fichier 1) | `flag[4]`, `flag[6..9]`, `flag[15..25]` |
| `mystery2.png` | `flag[0]+21`, une constante |
| `mystery3.png` | `flag[1]`, `flag[2]`, `flag[5]`, `flag[10..14]` |

Données effectivement trouvees après le chunk `IEND` :

```
mystery.png  -> ey{An1_1730fa2f   (16 o)
mystery2.png -> vh                (2 o)
mystery3.png -> cam0tha_          (8 o)
```

On vérifie la coherence : `flag[0]+21 = 'a'+21 = 'v'` ; `flag[1]='c'`, `flag[2]='a'`,
`flag[5]='m'`, `flag[7]='{'` — tout colle avec le préfixe `academy{`. L'index 3 n'est écrit
nulle part : c'est le `d` de `academy`, deduit du format.

Reconstruction : `academy{...}`.

**Lecon** : quand un flag est découpé en plusieurs artefacts, écrire le tableau
« indice -> fichier » avant de concaténer. Ici l'ordre alphabetique des fichiers donne
`cam0tha_vhey{...}` qui ne ressemble a rien.

## Flag

```
academy{...}
```

## Scripts

- [`solve.sh`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/27/solve.sh)