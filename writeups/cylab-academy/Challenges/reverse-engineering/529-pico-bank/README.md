---
title: "Pico Bank"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#529"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/529-pico-bank.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Pico Bank

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/529-pico-bank.md) — challenge **#529**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #529 · **Résolu le** : 2026-11-25

## Énoncé

> Audit de l'application mobile Pico Bank ; les identifiants d'un utilisateur ont fuite.

## Résolution

Méthode : **android apk reversing**.

Le site de l'instance sert un APK (`/download/pico-bank.apk`) et une API
(`POST /verify-otp`).

### 1. Decompiler l'APK

`apktool d` (ou `jadx`) donne les classes `Login`, `OTP`, `MainActivity`, `Transaction`.
Les ressources contiennent déjà un secret :

```xml
<string name="otp_value">9673</string>
```

### 2. Le flag est coupe en deux

`POST /verify-otp` avec `{"otp": "9673"}` répond :

```json
{"success":true, "message":"OTP verified successfully",
 "flag":"s3cur3d_m0b1l3_l0g1n_7f1dd571}",
 "hint":"The other part of the flag is hidden in the app"}
```

La seconde moitie vient du serveur ; la première est dans l'app.

### 3. Decoder les montants binaires

`MainActivity` construit 26 `Transaction(description, date, montant, bool)`. Les montants sont
des **nombres binaires** :

```
$ 1100001 -> 97  -> a
$ 1100011 -> 99  -> c
...
$ 1111011 -> 123 -> {
$ 1011111 -> 95  -> _
```

Piege : le compilateur DEX **réutilise les registres**. Certaines transactions n'ont pas de
`const-string` de montant juste avant, elles referencent un registre encore rempli plus haut
(`v9`, `v10`, `v11`, `v12`). Il faut donc simuler l'affectation registre par registre en
parcourant le smali lineairement :

```python
reg = {}
for ln in lines:
    m = const-string (vN), "..."   -> reg[vN] = value
    m = invoke-direct {v4, vA, vB, vC, vD}, Transaction-><init>
        desc, date, amount = reg[vA], reg[vB], reg[vC]
```

En triant par date **decroissante** :

```
academy{1_l13d_4b0ut_b31ng_
```

On colle les deux moities :

```
academy{...}
```

### A retenir

- Un APK expose ses constantes : `strings.xml` pour l'OTP, smali pour les montants.
- Quand un `invoke` référence un registre sans `const-string` proche, c'est une **réutilisation
  de registre** : il faut tracer le flux, pas seulement grepper les chaînes.
- Ici la difficulte n'etait pas l'endpoint (`/verify-otp` est evident) mais l'**ordre** des
  transactions : trier par date decroissante donne un texte lisible, l'ordre du fichier smali
  ne suffit pas.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/529/solve.py)
- [`_z_529base.txt`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/529/_z_529base.txt)