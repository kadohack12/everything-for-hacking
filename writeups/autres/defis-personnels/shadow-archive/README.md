---
title: "Opération Shadow Archive"
platform: "Défi personnel"
category: "misc"
difficulty: "Medium"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [osint, web-recon, forensics, stegano, crypto, reverse, fullchain]
status: published
---

# Opération Shadow Archive — chaîne OSINT → web → forensics → reverse

Scénario de SOC (Thomas Morin Studio / SOC Delarue) : une pièce jointe interceptée contient un
indice de sous-domaine, et le flag se trouve au bout d'une chaîne de six étapes.

## Déroulé

1. **OSINT** — la convention « prenom-nom » appliquée au photographe cité donne
   `thomas-morin.page.gd`.
2. **Web recon** — un lien caché dans le footer (classe `.sig`, `opacity: 0`) mène à
   `/_w1p_archives/`.
3. **Crypto classique** — un César (ROT-3) combiné aux données du portfolio donne le mot de passe
   d'une archive ZIP.
4. **Forensics** — l'archive est un polyglotte PDF/ZIP : il faut la découper avant de l'ouvrir.
5. **Scripting** — décodage Base32, avec correction d'un bug de rotation dans `unpack.py`.
6. **Reverse Go** — analyse d'un binaire ELF Go strippé pour extraire le jeton d'accès final.

## Flag

`FLAG{...}`

## Writeup complet

Le détail de chaque étape et les captures sont dans le PDF :
[`writeup-shadow-archive.pdf`](assets/writeup-shadow-archive.pdf).
