---
title: "Very very very Hidden"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#141"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/141-very-very-very-hidden.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Very very very Hidden

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/141-very-very-very-hidden.md) — challenge **#141**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #141 · **Résolu le** : 2026-11-25

## Énoncé

> try_me.pcap (9,7 Mo)

## Résolution

Méthode : **Invoke-PSImage : script PowerShell dans les 4 bits de poids faible, puis XOR**.

Le pcap contient du TLS et du HTTP en clair ; `tshark --export-objects http` en extrait `duck.png`, `evil_duck.png`, `favicon.ico` et `NothingSus`. Les deux images font exactement 1223x812 mais `evil_duck.png` pese presque le double (2,5 Mo contre 1,3 Mo) : c'est le signal d'un **payload embarque** (Invoke-PSImage), pas d'une différence visuelle — la soustraction des deux images ne montre que le fantome de la photo et `steghide`/`zsteg` echouent tous deux. Le format Invoke-PSImage stocke **4 bits par pixel** : nibble haut dans le canal BLEU, nibble bas dans le canal VERT, ce qui se lit par `((B & 0xF) << 4) | (G & 0xF)` ligne par ligne. On obtient un script PowerShell de 396 octets qui declare deux chaînes et fait `$bytes[$i] -bxor $data1[$i]` avant d'écrire `flag.txt`. Le XOR octet a octet des deux chaînes (49 caractères chacune) donne directement le drapeau. Vérification utile : l'ordre GB donne du bruit, seul BG fonctionne ; et `zsteg` échoue car il ne teste qu'un bit par canal alors qu'ici c'est un nibble.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/141/solve.py)