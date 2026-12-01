---
title: "Wiretap Whiskers"
platform: "L3m0nCTF 2026"
category: "forensics"
difficulty: "Easy"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [l3m0nctf-2026, forensics, beginner]
status: published
---

# Wiretap Whiskers

| | |
|---|---|
| **Catégorie** | Digital Forensics |
| **Difficulté** | Easy |
| **Points** | 100 |
| **Tags** | Packets & protocols, PCAP files, Wireshark filters, Plain-text HTTP |
| **Lien** | https://beginner.l3m0nctf.xyz/c/wiretap-whiskers |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Detective Whiskers a enregistré le réseau. Quelqu'un s'est connecté en HTTP en clair…
> Retrouvez les identifiants interceptés et le drapeau.

Fichier fourni : `wiretap.pcap` (présent dans ce dossier).

## 2. Concept : paquets, fichiers PCAP et HTTP en clair

Sur un réseau, les données ne voyagent pas d'un bloc : elles sont découpées en **paquets** encapsulés en couches :

| Couche | Protocole | Rôle |
|---|---|---|
| Liaison | Ethernet | Adresses MAC sur le réseau local |
| Réseau | IP | Adresses IP source et destination (`192.168.10.23` → `10.13.37.80`) |
| Transport | TCP / UDP | Ports (`41004` → `80`) et fiabilité de la livraison |
| Application | DNS, HTTP, TLS… | Contenu utile (requêtes web, résolutions de noms…) |

Un fichier **`.pcap`** (*Packet Capture*) est l'enregistrement brut de ces paquets.

**HTTP** (*sans* `S`) ne chiffre rien : toutes les requêtes (`GET`, `POST`), en-têtes et formulaires voyagent **en texte clair** sur le réseau. N'importe qui écoutant le trafic (Wi-Fi public, routeur compromis, capture réseau) peut tout lire.

## 3. Résolution

### 3.1 Vérifier le fichier et lister les paquets

```bash
$ file wiretap.pcap
wiretap.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 65535)
```

Avec `tshark` (la version ligne de commande de Wireshark), on voit 40 paquets dont du DNS, de l'ICMP (ping) et du trafic HTTP vers `10.13.37.80` (`toon-tv.lab`) :

```bash
$ tshark -r wiretap.pcap -Y 'http'
   10   0.116000 192.168.10.23 → 10.13.37.80  185 HTTP GET / HTTP/1.1
   12   0.156000  10.13.37.80 → 192.168.10.23 241 HTTP HTTP/1.1 200 OK  (text/html)
   22   0.284001 192.168.10.23 → 10.13.37.80  171 HTTP GET /login HTTP/1.1
   24   0.324001  10.13.37.80 → 192.168.10.23 223 HTTP HTTP/1.1 200 OK  (text/html)
   32   0.420002 192.168.10.23 → 10.13.37.80  317 HTTP POST /login HTTP/1.1  (application/x-www-form-urlencoded)
   34   0.460002  10.13.37.80 → 192.168.10.23 229 HTTP HTTP/1.1 200 OK  (text/html)
```

### 3.2 Cibler la requête `POST /login`

Le paquet **32** est un `POST /login` : c'est l'envoi du formulaire de connexion.

```bash
$ tshark -r wiretap.pcap -Y 'http.request.method == "POST"' -V
...
Hypertext Transfer Protocol
    POST /login HTTP/1.1\r\n
    Host: toon-tv.lab\r\n
    User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) WhiskersBrowser/7.1\r\n
    Content-Type: application/x-www-form-urlencoded\r\n
    Content-Length: 76\r\n
HTML Form URL Encoded: application/x-www-form-urlencoded
    Form item: "username" = "detective_whiskers"
    Form item: "password" = "L3m0n{...}"
```

On peut aussi extraire directement les champs du formulaire avec `tshark` (comme dans `solve.sh`) :

```bash
$ tshark -r wiretap.pcap -Y 'http.request.method == "POST"' \
    -T fields -e urlencoded-form.key -e urlencoded-form.value
username,password	detective_whiskers,L3m0n{...}
```

### 3.3 Alternative rapide avec `strings`

Comme le trafic n'est pas chiffré, `strings` lit directement le corps de la requête dans le fichier PCAP :

```bash
$ strings wiretap.pcap | grep "L3m0n{"
username=detective_whiskers&password=L3m0n{...}
```

### 3.4 Solveurs fournis

- **Bash** (`solve.sh`) :
  ```bash
  $ ./solve.sh
  username,password	detective_whiskers,L3m0n{...}
  ```
- **Python** (`solve.py`) :
  ```bash
  $ python3 solve.py
  L3m0n{...}
  ```

### 3.5 Vérification du format

```
L3m0n{...}
         └────────── 32 hex ──────────┘
```

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- Un fichier `.pcap` capture tout le trafic réseau passant par une interface.
- Avec Wireshark / `tshark`, des filtres simples (`http`, `http.request.method == "POST"`, `dns`) isolent vite les paquets intéressants.
- En **HTTP en clair**, mots de passe, cookies de session et données de formulaires sont lisibles par quiconque intercepte le trafic.
- Dans un capture réseau simple non chiffrée, `strings` permet souvent un repérage immédiat.

## 6. Remédiation

- Toujours utiliser **HTTPS (TLS)** pour chiffrer les communications entre le client et le serveur, surtout pour l'authentification et les données sensibles.
- Activer **HSTS** (*HTTP Strict Transport Security*) côté serveur pour empêcher le rétrogradage vers HTTP.
- Ajouter l'attribut **`Secure`** sur les cookies de session afin qu'ils ne soient jamais envoyés en HTTP clair.
- Ne jamais saisir d'identifiants sur un site en `http://` sur un réseau non maîtrisé (Wi-Fi public).
