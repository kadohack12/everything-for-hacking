---
title: "B1ll_Gat35"
platform: "CyLab Academy"
category: "reverse-engineering"
difficulty: "—"
os: "—"
challenge: "#57"
date: 2026-11-25
author: "Arnold-26"
author_github: "Arnold-26"
source: "https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/57-b1ll-gat35.md"
tags: [cylab-academy, reverse-engineering, picoctf]
status: published
---

# B1ll_Gat35

> Writeup de [Arnold-26](https://github.com/Arnold-26), repris avec son autorisation.
> Source : [`cylab-academy-writeups`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/writeups/reverse-engineering/57-b1ll-gat35.md) — challenge **#57**,
> résolu le 2026-11-25. Flags tronqués.

**Catégorie** : Reverse Engineering · **Challenge** : #57 · **Résolu le** : 2026-11-25

## Énoncé

> Can you reverse this Windows Binary?

## Résolution

Méthode : **windows memory scan**.

### Le contexte qui change tout

Le binaire est un **PE 32 bits Windows**. Les notes precedentes disaient « wine32 manquant,
donc impossible » : c'etait faux, on est sur Windows, le binaire tourne **nativement**. Même
chose pour tout ce qui est `win-exec-*.exe`, `WinAntiDbg*` et le challenge `wine`.

```powershell
"12345`n4253360`n" | .\win-exec-1.exe
```

Le PE n'importe que `KERNEL32.dll` et son `.text` fait 434 Ko (runtime embarque), donc le
desassemblage statique est une impasse : les chaînes ne sont referencees par aucune adresse
absolue dans le fichier (aucun `0x7b06c` en clair). Il faut regarder **à l'exécution**.

### Lire la mémoire du processus, sans debugger

Pas besoin de WinDbg : `OpenProcess(PROCESS_VM_READ)` + `VirtualQueryEx` +
`ReadProcessMemory` suffisent, et un programme qui attend une entrée sur `stdin` reste
bloque donc parfaitement lisible.

Le programme lit d'abord un nombre (1 a 5 chiffres), calcule une clé, puis attend la clé.
On lui donne le nombre, on **n'écrit pas** la clé, et on aspire ses regions mémoire :

```python
p = subprocess.Popen([EXE], stdin=PIPE, stdout=PIPE)
p.stdin.write(b"12345\n")
for base, blob in read_regions(p.pid):          # VirtualQueryEx / ReadProcessMemory
    for m in re.finditer(rb"The key is", blob): ...
```

On trouve dans le tas :

```
...The key is: 4253360\x00...
```

### Le piege

La valeur `4253360` seule est **refusee** (`Incorrect key. Try again.`). La comparaison porte
sur la chaîne **entiere**, préfixe compris : il faut taper `The key is: 4253360`.

```text
Input a number between 1 and 5 digits: Initializing...
Enter the correct key to get the access codes: Correct input. Printing flag:
academy{...}
```

Le numéro de coffre (`1063340`) vaut :
seul le wrapper a change.

### A retenir

- Sur un binaire Windows d'apparence obfusquee, **la mémoire est plus lisible que le code**.
- Un processus bloque sur `stdin` est un snapshot gratuit.
- Quand une valeur « evidente » est refusee, tester la **chaîne complète** affichee autour
  (préfixe, separateur, casse).

## Flag

```
academy{...}
```

## Scripts

- [`solve.sh`](https://github.com/Arnold-26/cylab-academy-writeups/blob/main/solve/57/solve.sh)