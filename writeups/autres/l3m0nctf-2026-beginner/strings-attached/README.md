---
title: "Strings Attached"
platform: "L3m0nCTF 2026"
category: "reverse"
difficulty: "Easy"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [l3m0nctf-2026, reverse, beginner]
status: published
---

# Strings Attached

| | |
|---|---|
| **Catégorie** | Reverse Engineering |
| **Difficulté** | Very Easy |
| **Points** | 50 |
| **Tags** | Executables (ELF/PE), Magic bytes, Printable strings, grep |
| **Lien** | https://beginner.l3m0nctf.xyz/c/strings-attached |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Ce programme ne vous dira pas le mot de passe… mais il le transporte partout avec lui.
> Le mot de passe **est** le drapeau.

Binaire fourni : `strings_attached` (ELF Linux) / `strings_attached.exe` (Windows).

## 2. Concept : les chaînes dans un binaire

Un programme compilé contient du code machine, mais aussi **toutes les chaînes
littérales** qu'il utilise : messages, chemins, URL… et parfois un mot de passe
codé en dur. Elles sont généralement stockées dans la section `.rodata`
(données en lecture seule).

La commande **`strings`** parcourt un fichier et affiche toute suite d'au moins
4 caractères imprimables. C'est **le premier réflexe** en rétro-ingénierie.

### Formats exécutables et « magic bytes »

| OS | Format | Premiers octets |
|---|---|---|
| Linux | ELF | `7F 45 4C 46` (`.ELF`) |
| Windows | PE | `4D 5A` (`MZ`) |
| macOS | Mach-O | `CF FA ED FE` |

## 3. Résolution

### 3.1 Identifier le fichier

```bash
$ file strings_attached
strings_attached: ELF 64-bit LSB executable, x86-64, version 1 (SYSV),
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2,
BuildID[sha1]=ec052590737789a0f849cf97c78ef5a96fdf205b,
for GNU/Linux 3.2.0, not stripped
```

Le binaire est **non strippé** (les noms de fonctions sont conservés), ce qui
facilitera une analyse plus poussée si besoin.

### 3.2 Extraire les chaînes

```bash
$ strings -a strings_attached | grep -i "L3m0n"
L3m0n{...}
```

Le drapeau était stocké **en clair** dans le binaire.

### 3.3 Variante

```bash
strings strings_attached | less
strings strings_attached | grep -iE "flag|pass|L3m0n|secret"
```

Le script `solve.py` automatise l'extraction et le filtrage :

```
$ python3 solve.py
L3m0n{...}
```

### 3.4 Vérification du format

```
L3m0n{...}
         └────────── 32 hex ──────────┘
```

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- `strings` est l'outil n°1 pour un premier coup d'œil sur un binaire.
- `grep` permet de filtrer les milliers de lignes.
- Un binaire « non strippé » garde les noms de fonctions, utile pour la suite.
- Sur Windows : WSL/Git Bash, Sysinternals `strings64.exe`, ou un éditeur hexadécimal.

## 6. Remédiation

**Ne jamais mettre un secret en dur dans un binaire** (mot de passe, clé API,
token). Un simple `strings` ou un éditeur hexadécimal le révèle. Les secrets
doivent être stockés côté serveur, chiffrés, ou fournis par variable
d'environnement/coffre-fort de secrets, jamais dans le code livré au client.
