---
title: "Identity Crisis"
platform: "L3m0nCTF 2026"
category: "forensics"
difficulty: "Easy"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [l3m0nctf-2026, forensics, beginner]
status: published
---

# Identity Crisis

| | |
|---|---|
| **Catégorie** | Digital Forensics |
| **Difficulté** | Easy |
| **Points** | 75 |
| **Tags** | File signatures, Magic bytes, Hex editing, Extensions lie |
| **Lien** | https://beginner.l3m0nctf.xyz/c/identity-crisis |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Un fichier appelé `identity_crisis.dat` est apparu au poste. Aucun programme ne peut l'ouvrir.
> Quelqu'un a griffonné les premiers octets, sa « carte d'identité ». Votre travail est de découvrir ce qu'il est vraiment et de lui rendre son identité.

Fichier fourni : `identity_crisis.dat` (présent dans ce dossier).

## 2. Concept : les extensions mentent, les magic bytes disent la vérité

L'extension (`.jpg`, `.txt`, `.exe`) n'est qu'un **étiquette**. Le véritable type d'un fichier est écrit *à l'intérieur*, dans ses premiers octets appelés **magic bytes** (file signature).

| Format | Magic bytes (hex) | Texte |
|---|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` | `.PNG....` |
| JPEG | `FF D8 FF` | `ÿØÿ` |
| GIF | `47 49 46 38` | `GIF8` |
| PDF | `25 50 44 46` | `%PDF` |
| ZIP (DOCX, XLSX, APK, JAR…) | `50 4B 03 04` | `PK..` |
| ELF (Linux) | `7F 45 4C 46` | `.ELF` |
| EXE (Windows) | `4D 5A` | `MZ` |

## 3. Résolution

### 3.1 `file` ne sait pas

```bash
$ file identity_crisis.dat
identity_crisis.dat: data
```

`file` répond `data` : il ne reconnaît aucune signature connue au début du fichier.

### 3.2 Regarder les premiers octets

```bash
$ xxd identity_crisis.dat | head -3
00000000: 0000 0000 0d0a 1a0a 0000 000d 4948 4452  ............IHDR
00000010: 0000 0384 0000 012c 0802 0000 0014 fcea  .......,........
```

Les 4 premiers octets sont `00 00 00 00` — effacés. Mais à l'octet 4, on voit `0D 0A 1A 0A` puis le texte `IHDR`, qui sont respectivement la suite de la signature PNG et le premier chunk d'un PNG.

C'est donc un **PNG dont les 4 premiers octets ont été wipeés**.

### 3.3 Réparer le header

Il faut remettre les 4 octets de la signature PNG `89 50 4E 47` aux positions 0–3, **sans insérer d'octets** (ça décalerait tout le fichier).

En Python (`solve.py`) :

```python
data = bytearray(open("identity_crisis.dat", "rb").read())
data[0:4] = bytes.fromhex("89504E47")  # .PNG
open("identity_fixed.png", "wb").write(data)
```

Vérification :

```bash
$ file identity_fixed.png
identity_fixed.png: PNG image data, 900 x 300, 8-bit/color RGB, non-interlaced
```

Le fichier est de nouveau un PNG valide.

### 3.4 Lire le drapeau

Ouvert, l'image affiche :

```
I remember who I am now! Thank you!

L3m0n{...}

- your friendly PNG
```

Le drapeau est écrit directement sur l'image.

### 3.5 Vérification du format

```
L3m0n{...}
         └────────── 32 hex ──────────┘
```

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- L'extension d'un fichier ne prouve rien.
- Les magic bytes permettent d'identifier le vrai format, même si l'extension est fausse ou absente.
- Quand `file` dit `data`, regardez les premiers octets avec `xxd` et cherchez des signatures connues.
- Pour réparer un header, on **écrase** les octets fautifs, on n'insère rien.
- Les formats laissent aussi des empreintes dans le reste du fichier (`IHDR`, `IDAT`, `IEND` pour PNG ; `strings` peut les révéler).

## 6. Remédiation / bonne pratique forensic

- Ne vous fiez jamais à l'extension pour identifier un fichier.
- Pour le *file carving* (récupération de fichiers effacés sur un disque), on scanne le disque à la recherche de magic bytes.
- Les malwares usurpent souvent les extensions (`facture.pdf.exe`) ; vérifier la vraie signature permet de les détecter.
