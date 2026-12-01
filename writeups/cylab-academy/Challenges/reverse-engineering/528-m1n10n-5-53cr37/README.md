---
title: "M1n10n'5_53cr37"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#528"
date: 2026-11-24
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/528-m1n10n-5-53cr37.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# M1n10n'5_53cr37

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/528-m1n10n-5-53cr37.md) — challenge **#528**,
> résolu le 2026-11-24. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #528 · **Résolu le** : 2026-11-24

## Énoncé

> https://challenge-files.cylabacademy.net/library/.../minions.apk

## Résolution

Méthode : **flag en Base32 dans une string resource Android**.

APK de 5,9 Mo (package `com.example.picoctfimage`). Recherche infructueuse du motif `academy{` en clair dans TOUTES les entrées du zip (dex, ressources, arsc) : le drapeau est encodé. Le code de l'app (`classes3.dex`) est trivial — une `MainActivity` qui fait `setContentView` et un listener d'insets — et la seule ressource graphique propre est `res/drawable/minion.jpg` (800x711, sans donnée après EOI ni commentaire JPEG, donc pas de stegano triviale). Le drapeau se trouve en realite dans `res/values/strings.xml`, dans une ressource au nom anodin `Banana` dont la valeur est du **Base32** : `MFRWCZDFNV4XWMLUL53TI43OG5PWQNDSMRPXK3TSGR3DG3BRNY4V65DIGNPW2MDCGFWDGX3DGBSDG7I=`, qui se decode en `academy{...}`. Méthode : `apktool d` pour decoder les ressources binaires (le manifest et les valeurs sont en XML binaire, illisibles directement), puis lecture de `res/values/strings.xml`. Lecon : dans une APK, penser aux string resources obfusquees (base32/base64) et pas seulement au dex.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/528/solve.py)