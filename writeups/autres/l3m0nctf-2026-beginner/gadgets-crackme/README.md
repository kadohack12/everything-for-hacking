---
title: "Gadget's Crackme"
platform: "L3m0nCTF 2026"
category: "reverse"
difficulty: "Easy"
os: "—"
date: 2026-12-01
author: "kadohack12"
author_github: "kadohack12"
tags: [l3m0nctf-2026, reverse, beginner]
status: published
---

# Gadget's Crackme

| | |
|---|---|
| **Catégorie** | Reverse Engineering |
| **Difficulté** | Medium |
| **Points** | 125 |
| **Tags** | Disassembly vs decompilation, Ghidra basics, Byte arrays, XOR in code |
| **Lien** | https://beginner.l3m0nctf.xyz/c/gadgets-crackme |
| **Drapeau** | `L3m0n{...}` |

---

## 1. Énoncé

> Pas de chaînes cette fois. Il vous faudra un décompilateur pour voir comment
> fonctionne la serrure.
> Le key-code **est** le drapeau.

Binaire fourni : `gadgets_crackme` (ELF Linux, non strippé) / `.exe` (Windows).

## 2. Concept : du code machine au pseudo-C

| Vue | Outil | Exemple |
|---|---|---|
| Code machine | Éditeur hex | `55 48 89 e5 48 83 ec 10` |
| Assembleur | **Désassembleur** | `push rbp ; mov rbp, rsp ; sub rsp, 0x10` |
| Pseudo-C | **Décompilateur** | `if (input[i] != (lock[i] ^ 5)) return 0;` |

Un décompilateur (Ghidra, ou dogbolt.org en ligne) reconstruit une logique
lisible. Les noms de variables sont perdus (`param_1`, `local_88`, `DAT_xxx`)
mais la logique est là.

### Le motif classique du crackme

Un tableau de bytes est stocké **brouillé**, et le programme le débrouille au
moment de comparer :

```c
for (i = 0; i < len; i++)
    if (input[i] != (lock[i] ^ 5)) return 0;
```

Il suffit alors de reprendre `lock` et d'appliquer l'opération inverse (ici XOR,
qui est sa propre inverse).

## 3. Résolution

### 3.1 `strings` d'abord

```bash
$ strings -a gadgets_crackme | grep -iE "L3m0n|flag|key|click|BZZT"
[Gadget's Workshop] Insert the key-code:
*click* The lock opens. That key-code is the flag!
*BZZT* Wrong key-code.
```

Le drapeau n'est **pas** en clair : il faut aller plus loin.

### 3.2 Trouver la fonction de vérification

Le binaire est non strippé, on a donc directement les symboles :

```bash
$ nm gadgets_crackme | grep -iE "check|main"
00000000004011b6 t check
0000000000401236 T main
```

### 3.3 Désassembler `check`

```bash
$ objdump -d -M intel gadgets_crackme | sed -n '/<check>:/,/^$/p'
```

Extrait significatif (fichier complet : `disasm_check.txt`) :

```asm
4011c6: mov QWORD PTR [rbp-0x10],0x27        ; longueur attendue = 0x27 = 39
...
4011d5: call strlen@plt
4011da: cmp QWORD PTR [rbp-0x10],rax
4011de: je  4011e7 <check+0x31>              ; si longueur != 39 -> échec
...
4011f1: mov rdx,QWORD PTR [rbp-0x18]         ; input
4011f9: add rax,rdx
4011fc: movzx eax,BYTE PTR [rax]             ; cl = input[i]
...
401201: lea rdx,[rip+0x2e58]  # 404060 <lock>
40120c: add rax,rdx
40120f: movzx eax,BYTE PTR [rax]             ; al = lock[i]
401212: xor eax,0x5                          ; al = lock[i] ^ 5
401215: cmp cl,al                            ; input[i] == lock[i] ^ 5 ?
401217: je  401220 <check+0x6a>
401219: mov eax,0x0                          ; sinon -> 0 (échec)
```

Conclusion :

- longueur attendue : **`0x27` = 39** caractères ;
- comparaison : `input[i] == lock[i] ^ 0x05` ;
- tableau `lock` situé à l'adresse **`0x404060`** (section `.data`).

### 3.4 Extraire le tableau `lock`

```bash
$ objdump -s -j .data gadgets_crackme
 404060 49366835 6b7e6467 37313631 67673c64  I6h5k~dg7161gg<d
 404070 30336330 64323760 333c3230 60313766  03c0d27`3<20`17f
 404080 66363634 316678                      f6641fx
```

Soit 39 octets :

```
49 36 68 35 6b 7e 64 67 37 31 36 31 67 67 3c 64
30 33 63 30 64 32 37 60 33 3c 32 30 60 31 37 66
66 36 36 34 31 66 78
```

### 3.5 Inverser le XOR

```python
lock = bytes.fromhex(
    "493668356b7e64673731363167673c643033633064323760333c32306031376666363634316678"
)
flag = "".join(chr(b ^ 0x05) for b in lock)
print(flag)
```

Sortie :

```
L3m0n{...}
```

### 3.6 Vérification

On exécute le binaire avec le candidat :

```
$ printf '%s\n' 'L3m0n{...}' | ./gadgets_crackme
[Gadget's Workshop] Insert the key-code:
> *click* The lock opens. That key-code is the flag!
```

Le script `solve.py` fait tout (extraction + XOR + vérification) :

```
$ python3 solve.py
flag: L3m0n{...}
programme: [Gadget's Workshop] Insert the key-code:
> *click* The lock opens. That key-code is the flag!
```

## 4. Drapeau

```
L3m0n{...}
```

## 5. Ce qu'il faut retenir

- `strings` d'abord, mais il ne suffit pas quand les données sont transformées.
- Un désassembleur/décompilateur révèle la logique : longueur, tableau, opération.
- `objdump -s -j .data` (ou Ghidra → *Copy Special → Byte String*) extrait les
  octets bruts.
- XOR est involutif : la même opération débrouille le tableau.
- Toujours vérifier en exécutant le binaire.

## 6. Remédiation

Ne pas embarquer de secret même « obfusqué » dans un binaire : l'attaquant peut
toujours retrouver l'algorithme et les données. Pour un contrôle d'accès, la
vérification doit se faire côté serveur (hash + sel, signature), et les secrets
ne doivent jamais être livrés au client.
