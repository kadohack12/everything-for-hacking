---
title: "Investigative Reversing 2"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#13"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/13-investigative-reversing-2.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Investigative Reversing 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/13-investigative-reversing-2.md) — challenge **#13**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #13 · **Résolu le** : 2026-11-25

## Énoncé

> A binary and an encoded BMP.

## Résolution

Méthode : **lsb stego**.

Le binaire copie les **2000 premiers octets** (`0x7d0`) du BMP, puis encode le flag,
puis recopie le reste. L'encodage est un **LSB par octet** via `codedChar` :

```c
char codedChar(int idx, char value, char pixel) {
    if (idx) value >>= idx;      // bit idx du caractere
    value &= 1;
    pixel &= 0xfe;
    return pixel | value;        // LSB du pixel = bit idx du caractere
}
```

8 octets par caractère, `j = 0..7`, et le caractère stocke est `flag[i] - 5`.
Decodage :

```python
for i in range(len(flag)):
    v = 0
    for j in range(8):
        v |= (bmp[2000 + i*8 + j] & 1) << j
    flag += chr((5 + v) & 0xff)
```

Resultat : `academy{...}` (50 caractères).
Les octets au-dela du `}` sont du bruit de pile (le buffer de 50 octets n'est pas
initialise) : couper au premier `}`.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/13/solve.py)