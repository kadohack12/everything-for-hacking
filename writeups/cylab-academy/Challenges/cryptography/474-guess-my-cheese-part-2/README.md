---
title: "Guess My Cheese (Part 2)"
platform: "CyLab Academy"
category: "cryptography"
difficulty: "—"
os: "—"
challenge: "#474"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/474-guess-my-cheese-part-2.md"
tags: [cylab-academy, cryptography, picoctf]
status: published
---

# Guess My Cheese (Part 2)

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/cryptography/474-guess-my-cheese-part-2.md) — challenge **#474**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Cryptography · **Challenge** : #474 · **Résolu le** : 2026-11-25

## Énoncé

> The imposter fooled us last time, so we strengthened our defenses!

## Résolution

Méthode : **hash salt brute force**.

Le service (`nc` sur l'instance) affiche un SHA-256 (64 hex), puis demande
« what's my cheese? » puis « what's my salt? ».

### Le piege : le sel change à chaque connexion

Chaque nouvelle connexion affiche un hash different. Il faut donc brute-forcer **dans la même
connexion** : le serveur attend la réponse, on calcule (~3 s), on répond.

### Construction exacte du hash (vérifiée par l'experience)

```
sha256( cheese.lower() + chr(salt_byte) )
```

Attention a trois détails qui coutent des heures si on les rate :

1. **le fromage est mis en minuscules** dans le hash (`Butterkase` -> `butterkase`) ;
2. le sel est **un seul octet brut** (pas une chaîne hex) ajoute au nom ;
3. à la question « what's my salt? » il faut répondre **la representation hexadécimale sur
   2 caractères** (`0x54` -> `54`), pas le caractère.

### Script

```python
for c in cheeses:                      # 599 noms de cheese_list.txt
    for sb in range(256):
        if sha256((c.lower() + chr(sb)).encode()).hexdigest() == target:
            found = (c, sb)
```

Puis : `g`, le nom **d'origine** (`Butterkase`), puis `"%02x" % sb` (`54`).

Réponse du serveur :

```
   _   _
  (q\_/p)  ...
MUNCH.............
academy{...}
```

### A retenir

- Un hash qui change à chaque connexion n'est pas forcement hors de portee : si l'entropie du
  sel est faible (1 octet), l'espace `599 x 256` se parcourt en 3 secondes — mais **il faut
  rester dans la session**.
- Les animations du service (`munch...`, `BLEHHHHH yuck. THAT'S not my cheese`) sont des
  oracles : « yuck » = fromage faux, `munch` sans verdict = fromage bon mais sel mal formatte.
  C'est ce qui a révèle qu'il fallait envoyer le sel en hex.
- Vérifier la **casse** : le hash utilise `lower()`, la comparaison du nom attend la casse
  d'origine.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/474/solve.py)