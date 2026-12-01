---
title: "Layers of the Onion"
platform: "L3m0nCTF 2026"
category: "crypto"
difficulty: "Easy"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [l3m0nctf-2026, crypto, beginner]
status: published
---

# Layers of the Onion

| | |
|---|---|
| **Catégorie** | Cryptography |
| **Difficulté** | Easy |
| **Points** | 75 |
| **Tags** | Encoding vs encryption, Hex, Base64, Base32, Recognising alphabets |
| **Lien** | https://beginner.l3m0nctf.xyz/c/layers-of-the-onion |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Encodé, puis encodé encore, puis encodé encore. Pelez-le couche par couche.
>
> ```
> 536c4661567a4a4e5245395154566c4552553155516b6847556b644c546b4a585345457a
> 5645564e516c5a48566c5245515670435630645a5756525057564a545230565a5230744e
> 4d304a4e525452455554644a50513d3d
> ```

## 2. Concept : encodage ≠ chiffrement ≠ hachage

| | But | Clé ? | Réversible ? | Exemples |
|---|---|---|---|---|
| **Encodage** | Représenter autrement | Non | Oui, par tous | Base64, Hex, URL |
| **Chiffrement** | Garder secret | Oui | Seulement avec la clé | AES, RSA |
| **Hachage** | Empreinte | Non | Non (one-way) | SHA-256, MD5 |

Un encodage **n'apporte aucune sécurité** : c'est juste un format de transport.
Il suffit de reconnaître l'alphabet pour le retirer.

### Reconnaître une couche

| Si le texte… | C'est probablement | Exemple |
|---|---|---|
| uniquement `0-9 a-f`, longueur paire | **Hex** | `4c336d306e` |
| `A-Z a-z 0-9 + /`, finit parfois par `=` | **Base64** | `TDNtMG4=` |
| uniquement `A-Z 2-7`, souvent des `=` | **Base32** | `JQZW2MDO` |
| uniquement `0` et `1` | Binaire | `01001100` |
| contient `%20`, `%7B`… | URL encoding | `L3m0n%7B` |

## 3. Résolution

### 3.1 Couche 1 — Hex

La chaîne d'entrée ne contient que `0-9a-f` et sa longueur est paire : c'est de
l'hexadécimal (Base16). On décode chaque paire d'octets :

```python
bytes.fromhex(CIPHER_HEX)
```

Résultat (ASCII) :

```
SlFaVzJNRE9QTVlERU1UQkhGUkdLTkJXSEEzVEVNQlZHVlREQVpCV0dZWVRPWVJTR0VZR0tNM0JNRTREUTdJPQ==
```

### 3.2 Couche 2 — Base64

La nouvelle chaîne contient majuscules, minuscules, chiffres et finit par `==` :
c'est du Base64. On décode :

```python
base64.b64decode("SlFaVzJN...UTdJPQ==")
```

Résultat :

```
JQZW2MDOPMYDEMTBHFRGKNBWHA3TEMBVGVTDAZBWGYYTOYRSGEYGKM3BME4DQ7I=
```

### 3.3 Couche 3 — Base32

Cette chaîne n'utilise que des **majuscules** et les chiffres `2-7`, avec un `=` :
c'est du Base32. On décode :

```python
base64.b32decode("JQZW2MDOPMYDEMTBHFRGKNBWHA3TEMBVGVTDAZBWGYYTOYRSGEYGKM3BME4DQ7I=")
```

Résultat final :

```
L3m0n{...}
```

### 3.4 Script complet

Le script `solve.py` détecte automatiquement l'alphabet de chaque
couche. Point important : une chaîne Base32 est aussi composée de caractères
valides en Base64, donc il faut **tester les deux** et garder le décodage qui
produit du texte imprimable (sinon on obtient du binaire illisible).

Extrait :

```python
def candidates(data):
    text = data.decode("latin-1").strip()
    out = []
    if len(text) % 2 == 0 and all(c in string.hexdigits for c in text):
        out.append(bytes.fromhex(text))
    if all(c in string.ascii_letters + string.digits + "+/=" for c in text):
        out.append(base64.b64decode(text, validate=True))
    if all(c in "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567=" for c in text):
        out.append(base64.b32decode(text))
    return out
```

Exécution :

```
$ python3 solve.py
[0] hex  -> SlFaVzJNRE9QTVlERU1UQkhGUkdLTkJXSEEzVEVNQlZHVlREQVpCV0dZWVRP...
[1]      -> JQZW2MDOPMYDEMTBHFRGKNBWHA3TEMBVGVTDAZBWGYYTOYRSGEYGKM3BME4DQ7I=
[2]      -> L3m0n{...}

FLAG: L3m0n{...}
```

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- Un encodage n'est pas une protection.
- On identifie une couche par son **alphabet** et son **padding**.
- On retire les couches dans l'ordre, en vérifiant à chaque étape que le résultat
  est plausible (texte lisible).
- CyberChef permet de chaîner les opérations (*From Hex* → *From Base64* →
  *From Base32*) ou d'utiliser l'opération *Magic*.

## 6. Remédiation

Ne jamais « cacher » un secret uniquement avec Base64/Hex : c'est équivalent à du
texte clair. Pour de la confidentialité, chiffrer avec une clé (AES-GCM, etc.).
