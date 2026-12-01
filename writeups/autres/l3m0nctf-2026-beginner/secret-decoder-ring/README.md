---
title: "Secret Decoder Ring"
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

# Secret Decoder Ring

| | |
|---|---|
| **Catégorie** | Cryptography |
| **Difficulté** | Very Easy |
| **Points** | 50 |
| **Tags** | Substitution ciphers, Caesar cipher, ROT13, Brute force |
| **Lien** | https://beginner.l3m0nctf.xyz/c/secret-decoder-ring |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Une bague décodeuse de boîte de céréales a brouillé notre drapeau. Remettez-le en ordre !
> Le texte chiffré fourni est :
>
> ```
> S3t0u{3i56ki3h159i883k2371437952il1635}
> ```

Le drapeau attendu fait 32 caractères hexadécimaux.

## 2. Concept : le chiffre de César

Le **chiffre de César** est une substitution mono-alphabétique : on choisit un
**décalage** (la clé) et on avance chaque lettre de ce nombre de positions dans
l'alphabet, avec un retour à `A` après `Z`.

- Chiffrement : `c = (p + k) mod 26`
- Déchiffrement : `p = (c - k) mod 26`

Les chiffres, espaces et symboles (`{`, `}`, `_`, etc.) **ne bougent pas** — c'est
un indice fort en CTF : un texte qui ressemble à `X3x0x{...}` est probablement un
drapeau dont seules les lettres ont été décalées.

Faiblesse : il n'existe que **25 clés possibles**. On peut donc toutes les essayer
(**brute force**) et garder le résultat lisible.

## 3. Résolution

### 3.1 Attaque à texte clair connu

Un drapeau commence toujours par `L3m0n{`. Le chiffré commence par `S3t0u{`.

On compare la première lettre :

```
S (18)  ->  L (11)      décalage = 18 - 11 = 7
```

Vérification sur la deuxième lettre : `t (19) - 7 = m (12)` → `m`, et sur la
troisième : `u (20) - 7 = n (13)` → `n`. La clé est donc **7** (décalage arrière).

### 3.2 Brute force (plus général)

On essaie les 26 décalages et on garde celui dont le résultat commence par `L3m0n{` :

```python
CIPHER = "S3t0u{3i56ki3h159i883k2371437952il1635}"

def caesar(text, shift):
    out = []
    for ch in text:
        if ch.isupper():
            out.append(chr((ord(ch) - ord('A') - shift) % 26 + ord('A')))
        elif ch.islower():
            out.append(chr((ord(ch) - ord('a') - shift) % 26 + ord('a')))
        else:
            out.append(ch)
    return "".join(out)

for shift in range(26):
    candidate = caesar(CIPHER, shift)
    if candidate.startswith("L3m0n{"):
        print(shift, candidate)
```

Sortie :

```
7 L3m0n{...}
```

Le script complet est dans `solve.py`.

### 3.3 Vérification du format

```
L3m0n{...}
         └────────── 32 hex ──────────┘
```

- 32 caractères ✔
- uniquement `0-9` et `a-f` ✔
- accolades correctes ✔

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- Le chiffre de César n'offre que 25 clés : le brute force est trivial.
- Un **préfixe connu** (`L3m0n{`) suffit à retrouver la clé instantanément
  (*known-plaintext attack*).
- Ce n'est **pas** de la sécurité : un chiffre de substitution se casse aussi par
  analyse de fréquence. Les systèmes réels utilisent AES ou des échanges de clés
  modernes.

## 6. Remédiation

Ne jamais utiliser un chiffre de César/ROT pour protéger une donnée. Pour un vrai
besoin de confidentialité, utiliser un algorithme éprouvé (AES-GCM, ChaCha20-Poly1305)
avec des clés aléatoires et une gestion de clés correcte.
