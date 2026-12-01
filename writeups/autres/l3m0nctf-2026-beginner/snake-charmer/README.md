---
title: "Snake Charmer"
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

# Snake Charmer

| | |
|---|---|
| **Catégorie** | Reverse Engineering |
| **Difficulté** | Easy |
| **Points** | 75 |
| **Tags** | Reading code, String slicing, ord/chr, Reversing operations |
| **Lien** | https://beginner.l3m0nctf.xyz/c/snake-charmer |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Un script Python garde le drapeau avec quelques astuces. Défaites-les une par une.
> Le mot de passe **est** le drapeau.

Fichier fourni : `snake_charmer.py` (présent dans ce dossier).

## 2. Concept : inverser une recette

Un *checker* transforme l'entrée en plusieurs étapes puis la compare à un secret.
Pour retrouver l'entrée, on part du secret et on applique les **inverses dans
l'ordre inverse** (« enlever ses chaussures avant ses chaussettes »).

| Opération | Python | Inverse |
|---|---|---|
| Inverser une chaîne | `s[::-1]` | `s[::-1]` |
| Ajouter un nombre | `n + 3` | `n - 3` |
| XOR | `n ^ 0x21` | `n ^ 0x21` |
| Majuscules | `s.upper()` | `s.lower()` (si l'original était en minuscules) |
| Caractère → nombre | `ord('A')` → 65 | `chr(65)` → `'A'` |

## 3. Analyse du script

```python
SECRET = [161, 25, 72, 72, 27, 21, 29, 21, 70, 69, 20, 73, 72, 72, 18, 72,
          72, 21, 27, 29, 73, 18, 71, 29, 23, 24, 18, 24, 18, 20, 22, 20,
          20, 95, 80, 18, 81, 23, 110]

def charm(password):
    step1 = password[::-1]                    # 1. inverse la chaîne
    step2 = [ord(c) + 3 for c in step1]       # 2. +3 sur le code ASCII
    step3 = [n ^ 0x21 for n in step2]         # 3. XOR 0x21
    return step3 == SECRET
```

Les trois transformations, dans l'ordre :

1. `password[::-1]` — inverse la chaîne.
2. `ord(c) + 3` — ajoute 3 au code ASCII de chaque caractère.
3. `n ^ 0x21` — XOR avec `0x21`.

## 4. Résolution

On remonte dans l'ordre **3 → 2 → 1** :

```python
SECRET = [161, 25, 72, 72, 27, 21, 29, 21, 70, 69, 20, 73, 72, 72, 18, 72,
          72, 21, 27, 29, 73, 18, 71, 29, 23, 24, 18, 24, 18, 20, 22, 20,
          20, 95, 80, 18, 81, 23, 110]

# 3. inverse du XOR
u3 = [n ^ 0x21 for n in SECRET]

# 2. inverse du +3
u2 = [n - 3 for n in u3]

# 1. inverse du reverse, puis nombres -> caractères
password = "".join(chr(n) for n in u2[::-1])
print(password)
```

Sortie :

```
L3m0n{...}
```

### Vérification

On réexécute le checker d'origine sur le candidat :

```python
import snake_charmer
print(snake_charmer.charm("L3m0n{...}"))
# True
```

Le script complet est dans `solve.py` :

```
$ python3 solve.py
password: L3m0n{...}
check   : True
```

## 5. Drapeau

```
L3m0n{...}
```

## 6. Ce qu'il faut retenir

- Toujours **lire** le code avant de l'exécuter.
- Lister les transformations dans l'ordre, puis appliquer leurs inverses dans
  l'ordre inverse.
- Toujours **vérifier** le résultat en réexécutant le checker : si ce n'est pas
  `True`, une étape est fausse.
- `ord`/`chr`, le slicing `[::-1]` et XOR sont les briques de base des crackmes.

## 7. Remédiation

Un simple script de vérification côté client n'est pas une protection : la
recette et le secret sont livrés à l'utilisateur. Pour authentifier, comparer un
**hash** côté serveur (bcrypt/Argon2) ou vérifier une signature, et ne jamais
embarquer le secret dans le programme client.
