---
title: "XOR Hero"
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

# XOR Hero

| | |
|---|---|
| **Catégorie** | Cryptography |
| **Difficulté** | Easy |
| **Points** | 100 |
| **Tags** | Binary & hex, XOR truth table, Single-byte XOR, Known-plaintext attack |
| **Lien** | https://beginner.l3m0nctf.xyz/c/xor-hero |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Chaque octet du drapeau a été XORé avec **un seul octet secret**. Retrouvez-le.
>
> Chiffré (hex) :
>
> ```
> 1669376a34216b393e623c3f63696e686c6a386e6e6b6e6a3f3c69636c3b6a6e3e3c3b3e386827
> ```

## 2. Concept : XOR

**XOR** (« ou exclusif », `^` ou ⊕) compare deux bits : **différents → 1, identiques → 0**.

| A | B | A ⊕ B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Propriétés fondamentales :

- `A ⊕ 0 = A`
- `A ⊕ A = 0`
- `A ⊕ B = B ⊕ A`

D'où :

```
(plain ⊕ key) ⊕ key = plain ⊕ (key ⊕ key) = plain ⊕ 0 = plain
```

**XOR est sa propre réciproque** : la même clé chiffre et déchiffre.

### Single-byte XOR et attaque à texte clair connu

Si `cipher = plain ⊕ key`, alors :

```
key = cipher ⊕ plain
```

Un seul octet de plaintext connu suffit donc à retrouver la clé. Et en CTF, on
sait que le drapeau commence par `L3m0n{` !

## 3. Résolution

### 3.1 Récupérer la clé

Premier octet du chiffré : `0x16` (`22`).
Premier caractère attendu : `L` = `0x4c` (`76`).

```
key = 0x16 ⊕ 0x4c = 0x5a
```

Vérification sur le deuxième octet :

```
0x69 ⊕ 0x5a = 0x33 = '3'   ✔
```

La clé est **`0x5a`** (le caractère `Z`).

### 3.2 Déchiffrer

```python
cipher = bytes.fromhex("1669376a34216b393e623c3f63696e686c6a386e6e6b6e6a3f3c69636c3b6a6e3e3c3b3e386827")
key = cipher[0] ^ ord("L")          # 0x5a
plain = bytes(b ^ key for b in cipher)
print(plain.decode())
```

Sortie :

```
L3m0n{...}
```

### 3.3 Alternative : brute force

256 clés seulement. On essaie toutes et on garde celles qui commencent par `L3m0n{` :

```python
for k in range(256):
    p = bytes(b ^ k for b in cipher)
    if p.startswith(b"L3m0n{"):
        print(hex(k), p.decode())
```

Le script complet est dans `solve.py`.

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

- XOR est involutif : `(x ⊕ k) ⊕ k = x`.
- Une clé d'un octet n'offre que 256 possibilités → cassable instantanément.
- Connaître ne serait-ce qu'un octet de clair suffit pour retrouver la clé
  (*known-plaintext attack*).
- Le **one-time pad** (clé aléatoire aussi longue que le message, utilisée une
  seule fois) est théoriquement incassable ; mais réutiliser la clé ou la
  raccourcir détruit la sécurité.

## 6. Remédiation

Ne pas utiliser XOR avec une clé courte/répétée. Utiliser un chiffrement
authentifié moderne (AES-GCM, ChaCha20-Poly1305) avec des clés aléatoires et une
gestion de clés rigoureuse.
