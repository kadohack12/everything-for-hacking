---
title: "Snapshot Secrets"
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

# Snapshot Secrets

| | |
|---|---|
| **Catégorie** | Digital Forensics |
| **Difficulté** | Very Easy |
| **Points** | 50 |
| **Tags** | File metadata, EXIF, Privacy leaks |
| **Lien** | https://beginner.l3m0nctf.xyz/c/snapshot-secrets |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> C'est juste une mignonne carte postale… ou est-ce le cas ? Les photos se souviennent de plus que vous ne le pensez.
> Quelqu'un a glissé une note secrète dedans. Trouvez-la.

Fichier fourni : `postcard.jpg` (présent dans ce dossier).

## 2. Concept : les métadonnées et EXIF

Un fichier, c'est plus que ce qu'il affiche. Les **métadonnées** sont des données sur les données : qui a créé le fichier, avec quel appareil, quand, et parfois où (GPS).

Pour les photos, le format standard est **EXIF** (*Exchangeable Image File Format*). Les appareils et téléphones le remplissent automatiquement :

| Champ | Exemple |
|---|---|
| Make / Model | Marque et modèle de l'appareil |
| DateTimeOriginal | Date/heure de prise de vue |
| Artist, Copyright | Auteur / propriétaire |
| ImageDescription, UserComment | Notes libres — **de bonnes cachettes !** |
| GPSLatitude / GPSLongitude | Position géographique |

## 3. Résolution

### 3.1 Vérifier le type de fichier

```bash
$ file postcard.jpg
postcard.jpg: JPEG image data, JFIF standard 1.01, ... Exif Standard: [TIFF image data, ...]
```

C'est bien un JPEG avec des données EXIF.

### 3.2 Lire les métadonnées

```bash
$ exiftool postcard.jpg
...
User Comment                    : secret note: L3m0n{...}
...
```

Le drapeau est caché dans le champ **`User Comment`** :

```
secret note: L3m0n{...}
```

Le script `solve.py` automatise l'extraction avec `exiftool` et le filtrage par regexp :

```
$ python3 solve.py
L3m0n{...}
```

### 3.3 Alternatives sans exiftool

- **Windows :** clic droit → Propriétés → onglet Détails.
- **En ligne :** exif.tools, metadata2go (uniquement sur des fichiers CTF, jamais des photos privées).
- **Rapide :** `strings postcard.jpg | grep -i flag` (le texte EXIF est souvent lisible en clair au début du fichier).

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

- Une image (ou tout fichier) transporte plus que son contenu visible.
- `exiftool` est l'outil de référence pour lire/écrire les métadonnées.
- Les téléphones enregistrent par défaut les coordonnées GPS : publier une photo peut révéler votre domicile. C'est une **fuite de vie privée** classique.
- La plupart des réseaux sociaux retirent les EXIF à l'envoi, mais l'email et le partage de fichiers ne le font pas toujours.

## 6. Remédiation

- Supprimez les métadonnées avant de publier une photo sensible (`exiftool -all= image.jpg`).
- Désactivez la géolocalisation dans l'appareil photo si vous ne voulez pas qu'elle soit enregistrée.
- Ne stockez jamais de secret (mot de passe, drapeau, clé) dans les métadonnées : n'importe qui peut les lire avec `strings` ou `exiftool`.
