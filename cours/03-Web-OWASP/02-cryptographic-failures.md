# 3.2 — A02 Cryptographic Failures

> Fiche du chapitre 3.2 du module [03 — Web : OWASP Top 10](README.md).
> Plan complet : [README.md#plan--owasp-top-10-2021](README.md#plan--owasp-top-10-2021).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

- classer une défaillance cryptographique dans l'une des trois familles : stockage, transport,
  génération d'aléa ;
- reconnaître un format d'empreinte à sa longueur et à son préfixe (MD5, SHA, bcrypt, argon2) et
  dire s'il est adapté à un mot de passe ;
- casser un MD5 non salé avec un dictionnaire, en chiffrer le coût, et montrer qu'un sel par
  utilisateur casse la comparaison entre comptes ;
- mesurer l'écart de coût entre un hash rapide et une fonction de dérivation lente, et en déduire la
  politique de mot de passe correcte ;
- prouver qu'un formulaire en HTTP envoie le mot de passe en clair, et écrire la correction côté code
  (dérivation lente, comparaison à temps constant, aléa cryptographique, TLS).

**Environnement de mesure** : Debian trixie, Python 3.13, Flask 3.1.3/Werkzeug 3.1.9 sur
`127.0.0.1:5011`, SQLite local, `curl`. Les empreintes, les temps et les débits cités sont mesurés sur
cette machine (un cœur, CPython) ; ils servent d'ordre de grandeur, pas de benchmark universel.

## Mécanisme applicatif et cause racine

### Trois familles, un même oubli

| Famille | Ce qui est mal fait | Conséquence directe |
| --- | --- | --- |
| Stockage | hash rapide, sans sel, ou chiffrement réversible | dictionnaire en minutes, mots de passe partagés visibles |
| Transport | HTTP, TLS faible, cookie sans `Secure` | mot de passe et session lisibles sur le réseau |
| Aléa | `random`, `time()`, compteurs pour un jeton | jeton prédictible, réinitialisation détournée |

La cause racine côté code est presque toujours la même : on traite un secret comme une donnée
ordinaire — on le hache avec l'outil le plus rapide, on le transmet avec le protocole le plus simple,
on le génère avec la bibliothèque la plus commode.

### Un mot de passe n'est pas une donnée à hasher, c'est un secret à ralentir

Un hash de mot de passe doit être **lent** et **unique par utilisateur**. « Lent » signifie calibré :
quelques dizaines de millisecondes sur le serveur légitime, ce qui devient des années pour un
attaquant qui doit essayer des milliards de candidats. « Unique » signifie un sel aléatoire par
compte, stocké à côté de l'empreinte : deux personnes avec le même mot de passe obtiennent deux
empreintes différentes, et une table précalculée devient inutilisable.

```mermaid
flowchart TD
    A["mot de passe"] --> B{"KDF lente<br/>+ sel aléatoire ?"}
    B -->|"oui (argon2id, bcrypt, scrypt)"| C["empreinte stockée<br/>quelques dizaines de ms"]
    C --> D["attaque : ~26 essais/s<br/>dictionnaire de 10^6 = ~11 h"]
    B -->|"non (MD5, SHA-256 nu)"| E["empreinte stockée<br/>0,5 us"]
    E --> F["attaque : ~2 000 000 essais/s<br/>dictionnaire de 10^6 = 0,5 s"]
    F --> G["mots de passe en clair<br/>en quelques minutes"]
```

### Ce que le sel ne répare pas

Le sel empêche les tables précalculées et la comparaison entre comptes. Il n'empêche pas de tester
un mot de passe faible pour un compte donné, et il ne ralentit rien : un `md5(sel + mdp)` reste un
MD5, donc un milliard d'essais par seconde sur GPU. La lenteur et le sel sont deux propriétés
distinctes ; il faut les deux.

## Détection et reconnaissance en CLI

### 1. Lire la réponse de connexion

```bash
curl -s -i -d 'user=alice&pw=MotDePasse2024!' http://127.0.0.1:5011/login
```

```text
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 47

{"ok":true,"scheme":"md5-nu","user":"alice"}
```

Le champ `scheme` est un cadeau d'audit, mais l'information se déduit sans lui : longueur et
répertoire des empreintes.

### 2. Reconnaître un format

```bash
curl -s http://127.0.0.1:5011/debug/users
```

```text
[{"md5":"94f995aac3c4a3d0963d69b7b07d7c09","name":"alice","salt":"8dd89393e135c1451f4c568778c33e94"},
 {"md5":"03f514592079ad712be32e5230cab87e","name":"bob","salt":"e5fd0cf84edc8c0c0bdb7dc4ab9ee2f8"},
 {"md5":"03f514592079ad712be32e5230cab87e","name":"carol","salt":"2b48cf2ce14f76d462d6b7654d577eee"}]
```

32 caractères hexadécimaux = MD5 ; 40 = SHA-1 ; 64 = SHA-256 ; `$2b$12$…` = bcrypt ; `$argon2id$…` =
argon2. Les trois empreintes ci-dessus sont des MD5 nus, et le champ `salt` à côté ne sert à rien :
il n'est pas utilisé dans le calcul. Un sel stocké mais inutilisé est une décoration.

### 3. Repérer les motifs suspects

- **Deux comptes, une empreinte** : `bob` et `carol` partagent
  `03f514592079ad712be32e5230cab87e`. Un attaquant qui casse une empreinte obtient deux comptes, et
  l'analyste apprend que les deux utilisateurs ont choisi le même mot de passe.
- **Endpoint de debug exposé** : `/debug/users` rend les empreintes. Une application correcte n'a
  aucune raison de les publier ; c'est une erreur de configuration (3.5) qui aggrave une erreur de
  stockage.
- **Jeton de réinitialisation court et numérique** : un jeton de 6 chiffres ou un `md5(time())` se
  devine. Un jeton doit venir de `secrets.token_urlsafe(32)`.

### Pièges et faux positifs

- **Un hash long n'est pas un hash lent** : SHA-256 fait 64 caractères et se calcule aussi vite que
  MD5. La longueur ne dit rien du coût.
- **Un hash tronqué** (16 caractères) peut être un identifiant, pas un secret. Vérifier l'usage avant
  de conclure.
- **HMAC** : `hmac_sha256(cle, mdp)` est rapide aussi, mais le secret serveur empêche l'attaque hors
  ligne. Ce n'est pas équivalent à un MD5 nu : sans la clé, pas de dictionnaire.
- **bcrypt tronqué à 72 octets** : deux mots de passe longs qui partagent 72 octets sont équivalents.
  Le préfixe `$2b$` rassure, la limite reste.
- **Comparaison `==`** : fuite temporelle théorique sur les empreintes ; `hmac.compare_digest` coûte
  une ligne et ferme le sujet.

## Exploitation pas à pas

### Cas A — casser un MD5 non salé

Le dictionnaire de dix candidats, appliqué aux empreintes récupérées :

```python
import hashlib, json, urllib.request

users = json.load(urllib.request.urlopen("http://127.0.0.1:5011/debug/users"))
targets = {u["md5"]: u["name"] for u in users}
for cand in ["azerty", "Password1", "soleil2024", "Soleil2024", "MotDePasse2024!"]:
    h = hashlib.md5(cand.encode()).hexdigest()
    if h in targets:
        print(f"{targets[h]:6} -> {cand!r}  ({h})")
```

```text
carol  -> 'Soleil2024'  (03f514592079ad712be32e5230cab87e)
alice  -> 'MotDePasse2024!'  (94f995aac3c4a3d0963d69b7b07d7c09)
```

Deux mots de passe retrouvés sur cinq candidats, en une fraction de milliseconde. Sur un dictionnaire
réel de 10⁶ entrées, le même code prend environ une demi-seconde (débit mesuré : 1 991 805 MD5/s).

### Cas B — une empreinte, deux comptes

`bob` n'apparaît pas dans la sortie du script : son empreinte est identique à celle de `carol`, et le
dictionnaire associe une empreinte à un seul nom. Le mot de passe de `bob` est donc `Soleil2024`
aussi. Le sel par utilisateur fait disparaître ce raccourci : voici les colonnes `scrypt` des mêmes
comptes.

```text
alice | f74123742418e5e79d2aff24d01050aa...
bob   | 9ebb18842edb31b9441a8bc5d618f998...
carol | 74c19bed9150f6ef927ce421e5433933...
```

Même mot de passe pour `bob` et `carol`, empreintes totalement différentes : la comparaison ne dit
plus rien, et une table précalculée ne sert plus à rien.

### Cas C — ce qui résiste : la lenteur

Le même dictionnaire contre les empreintes `scrypt` (sel de 16 octets, `n=16384, r=8, p=1`) :

```text
scrypt alice  : 1 correspondance(s) dans 10 candidats
scrypt bob    : 1 correspondance(s) dans 10 candidats
scrypt carol  : 1 correspondance(s) dans 10 candidats
scrypt total : 1.16 s pour 30 derivations
```

La correspondance existe — le dictionnaire contient les bons mots de passe — mais le coût change
d'échelle. Mesures sur la même machine :

```text
md5   : 200000 en 0.100 s -> 1,991,805 h/s (0.5 us/essai)
scrypt: 50 en 1.919 s -> 26.1 h/s (38.4 ms/essai)
facteur : 76,430x
```

Un dictionnaire de 10⁶ entrées passe donc de 0,5 seconde à environ 10,6 heures sur un cœur — et un
attaquant qui veut tester 10⁹ variantes passe de huit minutes à plus de quatre ans. La lenteur ne
rend pas l'attaque impossible : elle la rend non rentable.

### Cas D — le transport en clair

```bash
curl -s --trace-ascii - -d 'user=alice&pw=MotDePasse2024!' http://127.0.0.1:5011/login | grep -A1 'Send data'
```

```text
=> Send data, 29 bytes (0x1d)
0000: user=alice&pw=MotDePasse2024!
```

En HTTP, le mot de passe est un texte lisible dans le corps de la requête. Aucune « obfuscation »
JavaScript ne change cela : le navigateur envoie ce qu'il a. Seul TLS protège le transport.

### Cas E — ce qui échoue volontairement

- **Un dictionnaire vide** : les empreintes `scrypt` ne tombent pas sans candidats justes. Le sel ne
  crée pas le mot de passe, il empêche seulement de le retrouver par table.
- **Forcer `n=16384` sur un serveur chargé** : 38 ms par connexion, c'est acceptable ; `n=2^20` sur
  une machine à 200 connexions/s ne l'est plus. Une KDF mal calibrée devient un déni de service.

## Remédiation côté code

### Avant / après

```python
# Avant : hash rapide, sel décoratif, comparaison naive, jeton prévisible
import hashlib, time

def hash_password(pw):
    return hashlib.md5(pw.encode()).hexdigest()

def check(user, pw):
    return user["md5"] == hash_password(pw)

def reset_token(user):
    return hashlib.md5(f"{user}{int(time.time())}".encode()).hexdigest()
```

```python
# Après : argon2id (ou scrypt), sel par utilisateur, comparaison constante, aléa CSPRNG
import hashlib, hmac, os, secrets

def hash_password(pw: str) -> str:
    salt = os.urandom(16)
    digest = hashlib.scrypt(pw.encode(), salt=salt, n=16384, r=8, p=1)
    return f"scrypt$16384$8$1${salt.hex()}${digest.hex()}"

def check(stored: str, pw: str) -> bool:
    _, n, r, p, salt, digest = stored.split("$")
    calc = hashlib.scrypt(pw.encode(), salt=bytes.fromhex(salt), n=int(n), r=int(r), p=int(p))
    return hmac.compare_digest(calc.hex(), digest)

def reset_token() -> str:
    return secrets.token_urlsafe(32)
```

Migration : à la connexion réussie, si le préfixe n'est pas `scrypt$`, recalculer et réécrire la ligne.
Les utilisateurs migrent sans changer de mot de passe, et l'ancien format disparaît en quelques
semaines. Argon2id reste le premier choix (mémoire dure à paralléliser sur GPU) ; `scrypt` de la
bibliothèque standard est un bon second, à condition de calibrer `n`.

### Défense en profondeur

- **TLS partout** : redirection 301 HTTP → HTTPS, HSTS `max-age=31536000; includeSubDomains`,
  cookies `Secure; HttpOnly; SameSite=Lax`.
- **Pas de secret dans les URL** : jetons de réinitialisation dans le corps ou un cookie, jamais en
  paramètre (ils finissent dans les journaux et le `Referer`).
- **Rotation et révocation** : un jeton à usage unique, avec expiration courte (15 min) et
  invalidation après la première utilisation.
- **Politique de mot de passe utile** : longueur minimale 12, blocage des mots de passe compromis
  (liste `HIBP` par préfixe k-anonymat), pas de règles de composition.
- **Journalisation des échecs** : le taux d'échec par compte révèle une attaque par dictionnaire (3.9).

## Mini-lab local reproductible

**But** : comparer le coût d'un MD5 nu et d'une dérivation `scrypt` salée sur la même base, casser
les unes, échouer sur les autres.

**Mise en place** — conteneur ou VM jetable. Le serveur recrée sa base à chaque démarrage ; les
empreintes `scrypt` sont calculées au démarrage (comptez une seconde).

```python
# app.py — lancer : python3 app.py   (port 5011)
import hashlib, hmac, os, sqlite3
from flask import Flask, request, jsonify

DB = "/tmp/crypto.db"
app = Flask(__name__)


def md5(pw):
    return hashlib.md5(pw.encode()).hexdigest()


def scrypt_hash(pw, salt):
    return hashlib.scrypt(pw.encode(), salt=salt, n=16384, r=8, p=1).hex()


def db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn


def init():
    conn = db()
    conn.executescript("DROP TABLE IF EXISTS users;"
                       "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT,"
                       " md5 TEXT, salt TEXT, scrypt TEXT);")
    for name, pw in (("alice", "MotDePasse2024!"), ("bob", "Soleil2024"), ("carol", "Soleil2024")):
        salt = os.urandom(16)
        conn.execute("INSERT INTO users (name, md5, salt, scrypt) VALUES (?,?,?,?)",
                     (name, md5(pw), salt.hex(), scrypt_hash(pw, salt)))
    conn.commit(); conn.close()


@app.post("/login")
def login():
    row = db().execute("SELECT name, md5 FROM users WHERE name=?",
                       (request.form.get("user"),)).fetchone()
    if row is None or not hmac.compare_digest(row["md5"], md5(request.form.get("pw") or "")):
        return jsonify(error="identifiants invalides"), 401
    return jsonify(ok=True, user=row["name"], scheme="md5-nu")


@app.get("/debug/users")
def debug_users():
    rows = db().execute("SELECT name, md5, salt FROM users").fetchall()
    return jsonify([{"name": r["name"], "md5": r["md5"], "salt": r["salt"]} for r in rows])


if __name__ == "__main__":
    init()
    app.run(host="127.0.0.1", port=int(os.environ.get("PORT", 5011)))
```

**Questions**

1. Récupère les empreintes, puis casse-les avec un dictionnaire de dix candidats. Combien de comptes
   tombes-tu, et pourquoi un des trois n'apparaît-il jamais dans la boucle qui casse ?
2. Deux comptes partagent la même empreinte MD5 mais des empreintes `scrypt` différentes. Explique
   les deux faits avec la notion de sel.
3. Mesure le débit MD5 et le débit `scrypt` sur cette machine, puis calcule le temps d'un dictionnaire
   de 10⁶ entrées dans les deux cas.
4. `curl --trace-ascii` sur le `/login` : que voit-on, et quelle correction côté transport rend la
   trame inexploitable ?

<details>
<summary>Correction</summary>

**Question 1 — le dictionnaire :**

```bash
curl -s http://127.0.0.1:5011/debug/users
python3 crack.py   # dictionnaire de 10 candidats
```

```text
carol  -> 'Soleil2024'  (03f514592079ad712be32e5230cab87e)
alice  -> 'MotDePasse2024!'  (94f995aac3c4a3d0963d69b7b07d7c09)
non casses : ['bob']
```

`bob` n'apparaît pas parce que son empreinte est identique à celle de `carol` : le script associe une
empreinte à un seul nom, et la première rencontrée gagne. Le dictionnaire a donc cassé **deux**
comptes avec une seule empreinte.

**Question 2 — sel et unicité :**

Sans sel, deux mots de passe identiques donnent la même empreinte : `bob` et `carol` sont
indistinguables dans la base, et casser l'un casse l'autre. Avec un sel aléatoire par compte, les
entrées de la KDF diffèrent, donc les empreintes diffèrent même pour le même mot de passe : un
attaquant doit refaire le calcul complet pour chaque compte, et aucune table précalculée ne s'applique.

**Question 3 — les coûts :**

```text
md5   : 1,991,805 h/s (0.5 us/essai)
scrypt: 26.1 h/s (38.4 ms/essai)
facteur : 76,430x
```

10⁶ entrées : environ **0,5 s** en MD5, environ **10,6 h** en `scrypt` (`10^6 / 26,1 ≈ 38 300 s`).
C'est le seul argument qui compte : la KDF ne rend pas l'attaque élégante, elle la rend longue.

**Question 4 — le transport :**

```text
=> Send data, 29 bytes (0x1d)
0000: user=alice&pw=MotDePasse2024!
```

Le mot de passe est lisible dans le corps de la requête. La correction est TLS (HTTPS obligatoire,
HSTS, redirection des requêtes HTTP), complétée par des cookies `Secure` : sans TLS, aucune
transformation côté client ne protège, puisque le client doit bien envoyer le secret au serveur.

**Nettoyage** :

```bash
pkill -f 'app.py' ; rm -f /tmp/crypto.db /tmp/crack.py
```

</details>

## Ce qu'il faut retenir

Un mot de passe se stocke avec une fonction de dérivation lente et un sel aléatoire par utilisateur —
MD5 et SHA-256 nus se cassent en millisecondes. Deux comptes qui partagent une empreinte partagent un
mot de passe : casser l'une donne les deux. Le sel empêche la table précalculée, la lenteur empêche
le dictionnaire ; il faut les deux. En HTTP, le mot de passe circule en clair, et aucun JavaScript ne
le chiffre. Enfin, un jeton qui vient de `time()` ou de `random` se devine : `secrets` existe pour ça.
