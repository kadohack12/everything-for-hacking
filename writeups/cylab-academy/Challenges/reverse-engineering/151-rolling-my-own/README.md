---
title: "Rolling My Own"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#151"
date: 2026-11-26
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/151-rolling-my-own.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Rolling My Own

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/151-rolling-my-own.md) — challenge **#151**,
> résolu le 2026-11-26. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #151 · **Résolu le** : 2026-11-26

## Énoncé

> A password checker that stores no password: the password is hashed and the hash bytes are executed as machine code.

## Résolution

Méthode : **md5 shellcode reversing**.

## Le principe

Le binaire (ELF PIE, 14 472 o) ne compare jamais le mot de passe. Il :

1. lit `Password: ` ;
2. construit un buffer, le decoupe en **chunks de 12 octets**, MD5 chacun ;
3. prend **4 octets à un offset precis de chaque digest** (offsets 8, 2, 7, 1) ;
4. concatene ces 4 tranches -> **16 octets** dans un buffer `mmap` + `mprotect` RWX ;
5. appelle ce buffer comme du code ;
6. si l'appel rend la main, ouvre `flag.txt` et l'affiche.

Un mauvais mot de passe produit des octets aléatoires : le CPU deraille et segfault.

## Le point que les writeups ratent

La description habituelle dit « mot de passe + sel de 8 octets ». C'est faux. En cassant sur
`MD5_Update` et en dumpant les 12 octets hashes :

```
CHUNK0 : 'D' '1' 'v' '1' | G p L a M j E W
CHUNK1 : 'A' 'A' 'A' 'A' | p V O j n n m k
CHUNK2 : 'A' 'A' 'A' 'A' | R G i l e d p 6
CHUNK3 : 'A' 'A' 'A' 'A' | M v c e z l s
```

Le buffer est **4 caractères du mot de passe + 8 octets constants propres au groupe**, répète :
il y a donc une table de 10 sels de 8 octets, un par groupe de 4 caractères. Seuls les
**16 premiers caractères** du mot de passe influencent les 16 octets exécutés.

Les tranches sont : `chunk0[8:12]`, `chunk1[2:6]`, `chunk2[7:11]`, `chunk3[1:5]`.

## Résolution

Le hint donne le debut du mot de passe (`D1v1`), donc les 4 premiers octets du shellcode sont
fixes :

```
4889fe   mov rsi, rdi
```

Avec `D1v1` + `AAAA`x3, le payload complet est
`48 89 fe 48 74 68 59 ae f3 50 80 4c 58 f8 ee 18`, et le dernier octet `18` precede `ee`
(`out dx, al`, instruction privilegiee) -> crash. Il faut donc chercher les groupes suivants
pour que la concaténation se decode **exactement** jusqu'à l'offset 16 et finisse par un `ret`.

Recherche : 4 caractères par groupe, alphabet imprimable, avec **capstone** comme oracle
(les instructions peuvent chevaucher les frontieres de groupe : des l'offset 3, `48 xx xx`
consomme deux octets du groupe suivant). Ecarter les instructions privilegiees (`out`, `in`,
`hlt`, `syscall`...) et les sauts, qui quittent le buffer.

Le mot de passe complet est **`D1v1d3AndC0nqu3r`** — 16 caractères, exactement ce que l'analyse
predisait.

```
$ nc <host> <port>
Password: D1v1d3AndC0nqu3r
academy{...}
```

## A retenir

- Un « sel » n'est pas forcement unique : ici il est **par position**, ce qui fait croire à un
  sel unique quand on ne regarde que le premier chunk.
- Chercher un mot de passe qui rend un hash executable se ramene à un problème d'**assemblage
  d'instructions**, pas de cryptographie : un desassembleur (capstone) suffit comme oracle.
- Les frontieres de groupe ne sont pas des frontieres d'instruction : le decodage doit être
  global, depuis l'offset 0.

## Flag

```
academy{...}
```

## Scripts

- [`solve.sh`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/151/solve.sh)