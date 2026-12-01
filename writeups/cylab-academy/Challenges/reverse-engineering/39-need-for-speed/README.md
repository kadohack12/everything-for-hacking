---
title: "Need For Speed"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#39"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/39-need-for-speed.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# Need For Speed

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/39-need-for-speed.md) — challenge **#39**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #39 · **Résolu le** : 2026-11-25

## Énoncé

> need-for-speed (ELF 64 bits PIE)

## Résolution

Méthode : **patch alarm(1) + remplacement de calculate_key par la constante retournee**.

Binaire ELF 64 bits PIE de 16,5 Ko, sans service : le flag est **dans le binaire** et il faut le faire calculer. Exécution : `Keep this thing over 50 mph!` / `Creating key...` / `Not fast enough. BOOM!`. Le desassemblage montre le mécanisme anti-debug : `set_timer()` installe un handler SIGALRM via `__sysv_signal(14, alarm_handler)` puis appelle **`alarm(1)`** — une seconde pour créer la clé. Deux étapes : (1) **patcher l'appel `alarm`** à l'offset 0x1314 (5 octets `e8 97 fd ff ff` -> `90 90 90 90 90`), ce qui empêche le BOOM mais laisse un calcul très long ; (2) comprendre que ce calcul est en fait **deterministe** : `calculate_key` fait `k = 0xe7af057b`, puis 8 fois `k = 0xcf5e0af6; do k--; while (k != 0xe7af057b)` — soit ~3,9 milliards d'iterations par tour à cause du rebouclage uint32, mais le resultat final est **toujours 0xe7af057b**. Il suffit donc de remplacer la fonction par `mov eax, 0xe7af057b; ret` (patch a 0x1265 : `55 48 89 e5 b8 7b 05 af e7 5d c3` puis NOP jusqu'a 0x129c). Le programme affiche alors immediatement `Finished` / `Printing flag:` et le flag. Lecon : quand une boucle « lente » à une sortie constante, la patcher est plus rapide que l'attendre — et l'anti-debug par alarme se contourne en deux octets de NOP.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/39/solve.py)