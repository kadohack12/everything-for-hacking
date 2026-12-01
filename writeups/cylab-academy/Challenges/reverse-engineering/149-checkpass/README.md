---
title: "Checkpass"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#149"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/149-checkpass.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Checkpass

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/149-checkpass.md) — challenge **#149**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #149 · **Résolu le** : 2026-11-25

## Énoncé

> What is the password? Flag format: academy{...}

## Résolution

Méthode : **spn inversion**.

Binaire **Rust** strippe (358 Ko, imports `_Unwind*`, `pthread_*`). Le `main` est
retrouvable par la chaîne `Invalid password` : le point d'entrée `_start` passe le vrai `main`
à `lang_start`, et le code utile est juste a cote du message d'erreur.

### Ce que fait la vérification

```asm
cmp qword [rax+0x28], 0x29      ; longueur == 41
movabs rax, 0x7b796d6564616361  ; "academy{"
cmp [rbx], rax                  ; 8 premiers octets
cmp byte [rbx+0x28], 0x7d       ; dernier octet == '}'
```

puis les 32 octets intermediaires passent par **4 tours d'un reseau substitution-permutation**
(`0x168c0` appelle 4 fois `0x16940`), et le resultat est compare octet par octet à une table
de 32 octets en `.rodata` à `0x9f70` :

```
1f9950d7b8223acbcf12aecbd9209948057b7b22cd0d46f9cfe6120105cbf97b
```

### Le GPU du problème : ce n'etait pas un `std::sort`

Les notes precedentes parlaient d'un comparateur via `std::sort` : c'est faux, et c'est ce qui
bloquait. Le comparateur est lineaire, chaque octet de sortie ne depend que d'**un** octet
d'entrée. Chaque tour est exactement :

```
Rr(x)[i] = S_r( x[ P_r[i] ] )
```

- `S_r` : la r-box du tour, 256 octets à `0x8470 + 256*r` (4 tables, toutes bijectives) ;
- `P_r` : une permutation de 32 indices, 32 `u64` à `0x9fb0 + 256*r`.

Le contrôle final compare `R3(R2(R1(R0(x))))[i]` à `TABLE[i]`. On inverse en une passe, de la
sortie vers l'entrée :

```python
y2[P3[i]] = invS3(TABLE[i])
y1[P2[k]] = invS2(y2[k])
y0[P1[k]] = invS1(y1[k])
x [P0[k]] = invS0(y0[k])
flag = b"academy{...}"
```

Le binaire répond `Success`. 30 lignes de Python contre une session de debugger.

### A retenir

- Un binaire Rust strippe se retrouve **par ses chaînes** : `Invalid password` donne le `main`.
- Quand une table de 32 octets « random » traine en `.rodata` a cote d'une assertion, c'est la
  cible de la comparaison : chercher la fonction qui la consomme.
- Vérifier qu'une S-box est **bijective** (`len(set(s)) == 256`) valide le modele en une ligne.
- Une permutation + substitution se defait analytiquement. Avant de sortir gdb, lire la
  structure des tables : 1024 octets de S-box + 4 x 256 octets de permutation, c'est un
  chiffre par blocs jouet, pas un puzzle opaque.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/149/solve.py)