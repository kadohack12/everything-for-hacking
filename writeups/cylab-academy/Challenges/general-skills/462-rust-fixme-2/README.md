---
title: "Rust fixme 2"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#462"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/462-rust-fixme-2.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Rust fixme 2

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/462-rust-fixme-2.md) — challenge **#462**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #462 · **Résolu le** : 2026-11-23

## Énoncé

> The Rust saga continues? I ask you, can I borrow that, pleeeeeaaaasseeeee?
>
> Download the Rust code [here](https://challenge-files.cylabacademy.net/library/048c73621a97b98cde18eae5a9495279f2396cb64c65235bb310e7ad26d726ac/fixme2.tar.gz).

## Résolution

Méthode : **correction Rust + compilation**.

Le source Rust est cassé expres. Corrections : `;` manquant, `ret` -> `return`, `println!(":?")` -> `println!("{:?}", ...)`, `&String` -> `&mut String` avec `let mut`, decommenter `unsafe`. Compilation via `PATH=/usr/bin:/bin RUSTC=/usr/bin/rustc cargo run` (le shim rustup casse sinon).

## Flag

```
academy{...}
```