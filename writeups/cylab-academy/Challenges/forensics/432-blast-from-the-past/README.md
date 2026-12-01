---
title: "Blast from the past"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#432"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/432-blast-from-the-past.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Blast from the past

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/432-blast-from-the-past.md) — challenge **#432**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #432 · **Résolu le** : 2026-11-25

## Énoncé

> original.jpg + 2 services nc

## Résolution

Méthode : **patch binaire des 7 tags EXIF à l'epoque Unix**.

Challenge interactif : il faut soumettre une image MODIFIEE. `nc -w 2 <host> 11287 < image.jpg` écrit `test.out`, puis `nc <host> 11534` (sans rien envoyer) valide et liste les 7 tags attendus : ModifyDate, DateTimeOriginal, CreateDate à `1970:01:01 00:00:00` ; SubSecCreateDate/SubSecDateTimeOriginal/SubSecModifyDate à `1970:01:01 00:00:00.001` ; et le tag Samsung TimeStamp à `1970:01:01 00:00:00.001+00:00` (tout fuseau equivalent accepte). **Piege principal : exiftool detruit la MakerNote Samsung** en reecrivant le fichier — resultat : 6/7 tags OK puis « Your picture doesn't have the Samsung: TimeStamp tag ». La solution est de **patcher les octets en place** (indice du challenge : « exiftool is really good at reading metadata, but you might want to use something else to modify it ») : les 3 chaînes `2023:11:20 15:46:23` (offsets 398, 856, 876) -> `1970:01:01 00:00:00`, les 3 sous-secondes `703` (offsets 688, 700, 712) -> `001`, et surtout le TimeStamp Samsung, stocke en **ASCII à l'offset 0x2b83e0** sous forme d'epoch en millisecondes (`1700513181420`), a remplacer par `1` + NUL. `exiftool -v3` donne directement l'offset de ce tag (2b83e0) — c'est ce qui a permis de le trouver. Vérification locale : `exiftool` affiche bien `Time Stamp : 1970:01:01 01:00:00.001+01:00`, equivalent à `00:00:00.001+00:00`.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/432/solve.py)