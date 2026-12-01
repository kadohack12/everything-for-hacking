---
title: "riscy business"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#219"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/219-riscy-business.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# riscy business

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/219-riscy-business.md) — challenge **#219**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #219 · **Résolu le** : 2026-11-24

## Énoncé

> Try not to take too many riscs when finding the flag.

## Résolution

Méthode : **RC4 avec clé = les 8 premiers octets de l'entrée**.

Binaire **RISC-V** statique stripped, exécute avec `qemu-riscv64`. Le desassemblage montre une implementation **RC4** : KSA a 0x10086 (table de 256 octets, `remu`, swaps) puis PRGA a 0x100d2. Le `main` appelle la KSA avec `a1 = entree`, `a2 = 8` : **la clé RC4 est les 8 premiers octets de l'entrée**, donc `picoCTF{` puisque le flag commence par la. Le chiffre attendu est en `.rodata` a 0x10210 (52 octets, compare jusqu'a 0x10244). Déchiffrer avec la clé `picoCTF{` donne directement le flag.

## Flag

```
picoCTF{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/219/solve.py)