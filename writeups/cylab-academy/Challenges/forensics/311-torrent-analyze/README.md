---
title: "Torrent Analyze"
platform: "CyLab Academy"
category: "forensics"
difficulty: "—"
os: "—"
challenge: "#311"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/311-torrent-analyze.md"
tags: [cylab-academy, forensics, picoctf]
status: published
---

# Torrent Analyze

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/forensics/311-torrent-analyze.md) — challenge **#311**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Forensics · **Challenge** : #311 · **Résolu le** : 2026-11-25

## Énoncé

> torrent.pcap (64 Mo, pcapng)

## Résolution

Méthode : **DHT seule partie en clair : info_hash dominant -> nom du torrent**.

Le pcap fourni (64 Mo, format pcapng) ne contient **aucun trafic BitTorrent en clair** : `tshark -q -z io,phs` ne montre que `bt-dht` (175 paquets, 31 Ko) et du `data` (57 046 paquets UDP = uTP, et 575 paquets TCP) — tout le transfert de fichiers est **chiffre** (MSE). J'ai extrait les 4,5 Mo de payloads TCP et cherche les marqueurs classiques (`BitTorrent protocol`, `ut_metadata`, `d8:announce`, `4:name`, `.iso`, `GET `, `HTTP/1`) : **zero occurrence**, ce qui confirme le chiffrement et elimine la piste du telechargement du .torrent en HTTP. La seule partie lisible est donc le **DHT**. Méthode : `tshark -r torrent.pcap -Y bt-dht -T fields -e frame.number -e _ws.col.Info -e ip.src -e ip.dst`. Le dissecteur BT-DHT n'expose pas de champ `info_hash` structure (contrairement au handshake TCP absent ici) : la valeur n'apparait que dans la colonne Info sous la forme `Get_peers Info_hash=<hex>`. En filtrant sur la **victime 192.168.73.132**, on observe plus de 30 requêtes `Get_peers` vers des pairs differents toutes pour le même hash **e2467cbf021192c241367b892230dc1e05c0580e** — c'est le torrent en cours de telechargement. Les autres hashes (17d62de1..., 17c0c2c3..., 078e18df..., 7af6be54...) apparaissent une seule fois : ce sont des requêtes DHT ambiantes, pas le telechargement. L'indice « la fin du nom est .iso » et le domaine `ipv6.torrent.ubuntu.com` present dans la capture orientent vers une image Ubuntu ; le hash correspond a **ubuntu-19.10-desktop-amd64.iso**. Le flag est donc le nom de fichier.

## Flag

```
academy{...}
```

## Scripts

- [`solve.py`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/311/solve.py)