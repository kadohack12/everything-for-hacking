---
title: "Python Wrangling"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#166"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/166-python-wrangling.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Python Wrangling

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/166-python-wrangling.md) — challenge **#166**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #166 · **Résolu le** : 2026-11-23

## Énoncé

> Python scripts are invoked kind of like programs in the Terminal...
> Can you run [ende.py](https://challenge-files.cylabacademy.net/library/9524fad56d411feaebef2bff00dedd811236de9859d90c446ac88ffac47e0192/ende.py) using [password.txt](https://challenge-files.cylabacademy.net/library/9524fad56d411feaebef2bff00dedd811236de9859d90c446ac88ffac47e0192/password.txt) to get [flag.txt.en](https://challenge-files.cylabacademy.net/library/9524fad56d411feaebef2bff00dedd811236de9859d90c446ac88ffac47e0192/flag.txt.en)?

## Résolution

Méthode : **exécution de script + mot de passe**.

`ende.py` prend `-d <fichier>` puis lit le mot de passe sur **stdin**. `echo $(cat password.txt) | python3 ende.py -d flag.txt.en`. Piege : passer le fichier en premier argument sans `-d` -> `Unrecognized first argument`.

## Flag

```
academy{...}
```