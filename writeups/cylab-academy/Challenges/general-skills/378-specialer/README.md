---
title: "Specialer"
platform: "CyLab Academy"
category: "general-skills"
difficulty: "—"
os: "—"
challenge: "#378"
date: 2026-11-23
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/378-specialer.md"
tags: [cylab-academy, general-skills, picoctf]
status: published
---

# Specialer

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/general-skills/378-specialer.md) — challenge **#378**,
> résolu le 2026-11-23. Flags tronqués.

**Catégorie** : Général Skills · **Challenge** : #378 · **Résolu le** : 2026-11-23

## Énoncé

> Reception of Special has been cool to say the least. That's why we made an
> exclusive version of Special, called Secure Comprehensive Interface for
> Affecting Linux Empirically Rad, or just 'Specialer'. With Specialer, we really
> tried to remove the distractions from using a shell. Yes, we took out spell
> checker because of everybody's complaining. But we think you will be excited
> about our new, reduced feature set for keeping you focused on what needs it the
> most. Please start an instance to test your very own copy of Specialer.

## Résolution

Méthode : **shell sans commandes : globbing + $(<file)**.

Le shell n'a ni `ls` ni `cat` (chroot minimal : /bin/bash seulement). On liste avec le **globbing** (`echo *`, `echo abra/*`) et on lit avec la substitution de fichier `echo $(<ala/kazam.txt)`.

## Flag

```
academy{...}
```