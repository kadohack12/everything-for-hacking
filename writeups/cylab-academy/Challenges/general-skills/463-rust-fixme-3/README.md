---
title: "Rust fixme 3"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#463"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/463-rust-fixme-3.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Rust fixme 3

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/463-rust-fixme-3.md) — challenge **#463**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #463 · **Résolu le** : 2026-11-23

## Énoncé

> Have you heard of Rust? Fix the syntax errors in this Rust file to print the flag!
>
> Download the Rust code [here](https://challenge-files.cylabacademy.net/library/6df8b7779faf29e53f515922041d99bc26381a332ca090c291ba20577ac7cf92/fixme3.tar.gz).

## Résolution

Méthode : **correction Rust + compilation**.

Le source Rust est cassé expres. Corrections selon le niveau : `;` manquant après `let key`, `ret` -> `return`, `println!(":?")` -> `println!("{:?}", ...)`, `&String` -> `&mut String` (avec `let mut`), et decommenter le bloc `unsafe` autour de `std::slice::from_raw_parts`. Puis `cargo run`.

## Flag

```
academy{...}
```