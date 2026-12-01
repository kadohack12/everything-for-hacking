---
title: "Rust fixme 1"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#461"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/461-rust-fixme-1.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Rust fixme 1

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/461-rust-fixme-1.md) — challenge **#461**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #461 · **Résolu le** : 2026-11-23

## Énoncé

> Have you heard of Rust? Fix the syntax errors in this Rust file to print the flag!
>
> Download the Rust code [here](https://challenge-files.cylabacademy.net/library/b9cfc84c442958b8ac848ddc0692bed9ef01a15877b8d37f36afbe68b5849acc/fixme1.tar.gz).

## Résolution

Méthode : **correction Rust + compilation**.

Le source Rust est cassé expres. Corrections : `;` manquant, `ret` -> `return`, `println!(":?")` -> `println!("{:?}", ...)`, `&String` -> `&mut String` avec `let mut`, decommenter `unsafe`. Compilation via `PATH=/usr/bin:/bin RUSTC=/usr/bin/rustc cargo run` (le shim rustup casse sinon).

## Flag

```
academy{...}
```