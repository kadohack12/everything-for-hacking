---
title: "WinAntiDbg0x100"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#429"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/429-winantidbg0x100.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# WinAntiDbg0x100

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/429-winantidbg0x100.md) — challenge **#429**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #429 · **Résolu le** : 2026-11-25

## Énoncé

> WinAntiDbg0x100.exe (zip, mdp academy)

## Résolution

Méthode : **anti-debug Windows : patch de IsDebuggerPresent + debogueur ctypes maison**.

Executable Windows 32 bits protège par zip, mot de passe **`academy`** (donne dans la description complète de l'instance — pas le classique `infected`). Le programme refuse de demarrer sans debogueur : « To start the challenge, you'll need to first launch this program using a debugger! ». J'ai donc écrit un **mini-debogueur en Python/ctypes** : `CreateProcessW` avec `DEBUG_ONLY_THIS_PROCESS`, boucle `WaitForDebugEvent` / `ContinueDebugEvent`, et lecture des `OutputDebugString` via `ReadProcessMemory`. **Piege majeur :** dans `DEBUG_EVENT`, l'union commence à l'offset **16** en 64 bits (alignement), pas 12 — avec 12 on lit des pointeurs fantomes (`0xa382c800000000`) et des longueurs nulles. Le debogueur révèle alors : « Level 1 … talent for growing a 'patch' of roses! » puis « The debugger was detected ». Les contournements par écriture mémoire echouent : `PEB.BeingDebugged` (PEB+2) ne suffit pas, ajouter `NtGlobalFlag` (PEB+0xBC) coupe toute sortie, et patcher les flags du tas (`heap+0x70/0x74`) **tue le processus**. La bonne solution est de **patcher le binaire** : `pefile` donne l'IAT de `IsDebuggerPresent` (0x403014) et deux sites d'appel `ff 15 14 30 40 00` aux offsets **0x9fc** et **0x119e**, remplaces par `31 c0 90 90 90 90` (`xor eax,eax` + nops) : le test renvoie 0 et le drapeau s'affiche.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/429/solve.py)