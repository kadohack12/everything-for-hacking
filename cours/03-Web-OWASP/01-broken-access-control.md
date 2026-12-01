# 3.1 — A01 Broken Access Control

> Fiche du chapitre 3.1 du module [03 — Web : OWASP Top 10](README.md).
> Plan complet : [README.md#plan--owasp-top-10-2021](README.md#plan--owasp-top-10-2021).

## Objectifs opérationnels

À la fin de cette fiche, je dois être capable de :

- distinguer les trois formes de contrôle d'accès défaillant : horizontal (IDOR), vertical (rôle) et
  contextuel (état) ;
- repérer dans le code la cause racine : une décision d'autorisation prise à partir d'une donnée
  fournie par le client, ou une requête non restreinte au propriétaire ;
- prouver une IDOR avec `curl` en comparant un identifiant qui m'appartient à un identifiant qui ne
  m'appartient pas, et documenter le code HTTP exact ;
- écrire la correction côté code (scope en SQL, rôle relu en base, refus par défaut) et expliquer
  pourquoi renvoyer 404 vaut mieux que 403 sur un objet d'autrui ;
- expliquer pourquoi changer les identifiants en UUID est une défense en profondeur, pas une
  correction.

**Environnement de mesure** : Debian trixie, Python 3.13, Flask 3.1.3 servi par Werkzeug 3.1.9 sur
`127.0.0.1:5001` (version vulnérable) et `127.0.0.1:5002` (version corrigée), SQLite local, `curl`
en ligne de commande. Toutes les requêtes et réponses citées ont été exécutées ; les codes HTTP et
les corps JSON sont recopiés tels quels.

## Mécanisme applicatif et cause racine

### Trois questions, une seule réponse valable

Un contrôle d'accès répond à trois questions pour **chaque** requête : qui parle (authentification),
sur quel objet (propriété), pour quelle action (rôle). Les défaillances se rangent exactement selon
la question oubliée.

| Forme | Question oubliée | Exemple concret |
| --- | --- | --- |
| Horizontale (IDOR) | « cet objet est-il à moi ? » | `/invoice/2` lu par le compte 1 |
| Verticale | « ce rôle a-t-il le droit ? » | `/admin` accessible à un `user` |
| Contextuelle | « l'état permet-il l'action ? » | valider une commande déjà annulée |

OWASP place cette catégorie en tête du Top 10 2021 parce qu'elle couvre 94 % des applications
testées : ce n'est pas une faille exotique, c'est l'oubli le plus courant du développement web.

### La cause racine est toujours côté serveur

Deux anti-motifs produisent presque tous les cas réels :

1. **L'autorisation dérive d'une donnée cliente.** Le rôle est lu dans un cookie, un champ caché, un
   en-tête ou un JWT non vérifié. Le serveur ne décide plus : il répète ce que le client affirme.
2. **La requête n'est pas restreinte au propriétaire.** Le code cherche l'objet par son seul
   identifiant (`WHERE id = ?`) sans la clause de propriété (`AND owner_id = ?`). L'objet existe, il
   est retourné, et personne ne vérifie à qui il est.

```mermaid
flowchart TD
    A["requête HTTP"] --> B["authentification<br/>qui ?"]
    B --> C{"autorisation<br/>objet + action"}
    C -->|"rôle relu en base<br/>ET propriétaire vérifié"| D["handler métier"]
    C -->|"rôle lu dans un cookie<br/>OU pas de clause owner"| E["handler métier<br/>sans filtre"]
    E --> F["données d'autrui<br/>ou fonctions admin"]
    D --> G["200 légitime"]
    F --> H["200 illégitime<br/>= faille"]
```

Le point à retenir : un contrôle d'accès se place **au même endroit que la donnée**, pas dans
l'interface. Masquer un bouton n'est pas une autorisation ; le bouton caché et la requête directe
sont deux chemins vers le même handler.

## Détection et reconnaissance en CLI

### 1. Cartographier les identifiants

```bash
curl -s -i -c /tmp/c1.txt -d 'user=alice&pw=alice123' http://127.0.0.1:5001/login
```

```text
HTTP/1.1 200 OK
Server: Werkzeug/3.1.9 Python/3.13.15
Content-Type: application/json
Content-Length: 20
Set-Cookie: role=user; Path=/
Set-Cookie: session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k; HttpOnly; Path=/

{"ok":true,"uid":1}
```

Deux cookies, deux natures : `session` est signé (trois segments, signature Flask), `role` est un
simple texte que le client peut réécrire. Cette asymétrie est déjà le diagnostic — tout cookie
lisible qui porte une décision d'autorisation est un défaut.

### 2. Balayer les identifiants voisins

```bash
curl -s -b /tmp/c1.txt http://127.0.0.1:5001/invoice/1
curl -s -b /tmp/c1.txt http://127.0.0.1:5001/invoice/2
```

```text
{"amount":1900,"id":1,"label":"abonnement janvier","owner":1}
{"amount":42000,"id":2,"label":"prestation conseil","owner":2}
```

La deuxième requête est la preuve : je suis le compte 1 (`uid=1`), l'objet appartient à 2, et le
serveur répond 200 avec les données. Trois lignes de balayage (`for i in 1 2 3`) suffisent à
transformer une intuition en constat.

### 3. Tester la verticalité

```bash
curl -s -i -b /tmp/c1.txt http://127.0.0.1:5001/admin
```

```text
HTTP/1.1 403 FORBIDDEN
{"error":"acces refuse"}
```

Puis, sans changer de compte, en réécrivant le cookie :

```bash
curl -s -i -b 'role=admin; session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k' \
     http://127.0.0.1:5001/admin
```

```text
HTTP/1.1 200 OK
{"mrr":44600,"panel":"admin","users":3}
```

### Pièges et faux positifs

- **404 contre 403** : un 403 confirme l'existence de l'objet, un 404 la nie. Les deux peuvent être
  corrects ; ce qui est incorrect, c'est un 200.
- **Page d'erreur en 200** : beaucoup d'applications renvoient `200 OK` avec « accès refusé » dans le
  HTML. Toujours lire le corps, pas seulement le code.
- **Identifiants non séquentiels** : des UUID rendent le balayage plus lent, pas impossible — un UUID
  fuité dans un export, un e-mail, un lien de partage suffit.
- **Objets publics** : un catalogue de produits est légitimement lisible par tous. Le test ne porte
  que sur les objets à propriétaire.
- **Multi-tenant** : la propriété n'est pas toujours `owner_id` ; c'est parfois `tenant_id`, un
  groupe, une organisation. Le scope doit être celui du modèle de données, pas celui du champ le plus
  visible.

## Exploitation pas à pas

### Cas A — IDOR horizontale : lire la facture du voisin

```bash
curl -s -i -b /tmp/c1.txt http://127.0.0.1:5001/invoice/2
```

```text
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 63

{"amount":42000,"id":2,"label":"prestation conseil","owner":2}
```

Impact : divulgation de données financières d'un autre client. Sur un endpoint d'écriture
(`POST /invoice/2/cancel`), l'impact devient une action métier sur le compte d'autrui.

### Cas B — élévation verticale : réécrire son rôle

```bash
curl -s -i -b 'role=admin; session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k' \
     http://127.0.0.1:5001/admin
```

```text
HTTP/1.1 200 OK

{"mrr":44600,"panel":"admin","users":3}
```

L'utilisateur 1 est `user` en base, mais le serveur ne consulte jamais la base : il compare le
cookie. Le cookie est la seule autorisation, donc le client est administrateur.

### Cas C — ce qui échoue, et ce que la version corrigée répond

Un identifiant inexistant renvoie 404, ce qui ne prouve rien :

```bash
curl -s -i -b /tmp/c1.txt http://127.0.0.1:5001/invoice/99
```

```text
HTTP/1.1 404 NOT FOUND
{"error":"facture inconnue"}
```

La version corrigée (`HARDENED=1`, port 5002) répond différemment sur les mêmes requêtes :

```bash
curl -s -i -b /tmp/c2.txt http://127.0.0.1:5002/invoice/2
curl -s -i -b 'role=admin; session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k' \
     http://127.0.0.1:5002/admin
```

```text
HTTP/1.1 404 NOT FOUND
{"error":"acces refuse"}

HTTP/1.1 403 FORBIDDEN
{"error":"acces refuse"}
```

Deux différences à noter : l'objet d'autrui renvoie 404 (on ne confirme même pas qu'il existe), et
le cookie forgé ne suffit plus — le rôle vient d'un `SELECT role FROM users WHERE id=?`.

### Cas D — la tentative qui échoue sans correction

Si l'application vérifiait le propriétaire mais laissait le rôle en cookie, seule l'IDOR serait
fermée ; si elle vérifiait le rôle en base mais pas la propriété, le cas B serait fermé et le cas A
ouvert. Les deux contrôles sont indépendants : un audit qui n'en teste qu'un produit un faux
sentiment de sécurité.

## Remédiation côté code

### Avant / après

```python
# Avant : autorisation dérivée du client + requête sans scope
@app.get("/invoice/<int:iid>")
def invoice(iid):
    inv = db().execute("SELECT * FROM invoices WHERE id=?", (iid,)).fetchone()
    return jsonify(inv)

@app.get("/admin")
def admin():
    if request.cookies.get("role") != "admin":
        return jsonify(error="acces refuse"), 403
    return jsonify(panel="admin")
```

```python
# Après : propriétaire en SQL, rôle relu en base, refus par défaut
@app.get("/invoice/<int:iid>")
def invoice(iid):
    inv = db().execute(
        "SELECT id, owner_id, label, amount FROM invoices WHERE id=? AND owner_id=?",
        (iid, session["uid"]),
    ).fetchone()
    if inv is None:
        abort(404)                      # 404, pas 403 : on ne confirme pas l'existence
    return jsonify(dict(inv))

@app.get("/admin")
@login_required                      # décorateur : pas de session -> 401
def admin():
    role = db().execute("SELECT role FROM users WHERE id=?", (session["uid"],)).fetchone()["role"]
    if role != "admin":
        return jsonify(error="acces refuse"), 403
    return jsonify(panel="admin")
```

Trois principes dans ce diff : le filtre de propriété vit dans la requête SQL (il ne peut pas être
oublié par un `if` mal placé), le rôle vient de la base à chaque requête (il ne peut pas être forgé),
et le refus est le comportement par défaut (toute branche non autorisée sort en erreur).

### Défense en profondeur

- **Refus par défaut** : un middleware qui exige `session["uid"]` sur toutes les routes sauf une
  liste blanche ; un `403` si le décorateur de rôle manque — pas l'inverse.
- **Identifiants opaques** : UUIDv4 ou identifiants publics dérivés, pour que le balayage séquentiel
  ne donne rien. Ce n'est pas une correction (un UUID fuité reste lisible) mais cela supprime
  l'énumération gratuite.
- **Journaliser les refus** : un 403 ou un 404 inattendu sur un objet d'autrui est le seul signal
  qu'un audit interne peut exploiter (voir 3.9).
- **Tests d'autorisation automatisés** : pour chaque route, un test par rôle et par propriétaire,
  dans la CI. C'est la seule mesure qui empêche la régression à six mois.
- **Revue des modèles** : la propriété est-elle portée par la table, ou déduite à l'exécution ? Une
  relation `owner_id` explicite rend la clause SQL évidente à écrire.

## Mini-lab local reproductible

**But** : monter une API Flask + SQLite sur `127.0.0.1`, prouver l'IDOR, l'élévation verticale, puis
vérifier que la correction ferme les deux.

**Mise en place** — conteneur ou VM jetable, jamais une machine de production. Le code ci-dessous
crée sa base à chaque démarrage.

```python
# app.py — lancer : python3 app.py  (puis HARDENED=1 PORT=5002 python3 app.py)
import os, sqlite3
from flask import Flask, request, session, jsonify

DB = "/tmp/idor.db"
app = Flask(__name__)
app.secret_key = "dev-only"
HARDENED = os.environ.get("HARDENED") == "1"


def db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn


def init():
    conn = db()
    conn.executescript("""
    DROP TABLE IF EXISTS invoices; DROP TABLE IF EXISTS users;
    CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, pw TEXT, role TEXT);
    CREATE TABLE invoices (id INTEGER PRIMARY KEY, owner_id INTEGER, label TEXT, amount INTEGER);
    """)
    conn.executemany("INSERT INTO users VALUES (?,?,?,?)", [
        (1, "alice", "alice123", "user"),
        (2, "bob", "bob123", "user"),
        (3, "root", "root123", "admin"),
    ])
    conn.executemany("INSERT INTO invoices VALUES (?,?,?,?)", [
        (1, 1, "abonnement janvier", 1900),
        (2, 2, "prestation conseil", 42000),
        (3, 3, "licence interne", 700),
    ])
    conn.commit(); conn.close()


@app.post("/login")
def login():
    row = db().execute("SELECT id, role FROM users WHERE name=? AND pw=?",
                       (request.form.get("user"), request.form.get("pw"))).fetchone()
    if not row:
        return jsonify(error="identifiants invalides"), 401
    session["uid"] = row["id"]
    resp = jsonify(ok=True, uid=row["id"])
    resp.set_cookie("role", row["role"])
    return resp


@app.get("/invoice/<int:iid>")
def invoice(iid):
    inv = db().execute("SELECT * FROM invoices WHERE id=?", (iid,)).fetchone()
    if inv is None:
        return jsonify(error="facture inconnue"), 404
    if HARDENED and inv["owner_id"] != session.get("uid"):
        return jsonify(error="acces refuse"), 404
    return jsonify(id=inv["id"], owner=inv["owner_id"], label=inv["label"], amount=inv["amount"])


@app.get("/admin")
def admin():
    if HARDENED:
        if session.get("uid") is None:
            return jsonify(error="non authentifie"), 401
        role = db().execute("SELECT role FROM users WHERE id=?", (session["uid"],)).fetchone()["role"]
        if role != "admin":
            return jsonify(error="acces refuse"), 403
    elif request.cookies.get("role") != "admin":
        return jsonify(error="acces refuse"), 403
    return jsonify(panel="admin", users=3, mrr=44600)


if __name__ == "__main__":
    init()
    app.run(host="127.0.0.1", port=int(os.environ.get("PORT", 5001)))
```

**Questions**

1. Connecte-toi en `alice`, puis lis `/invoice/1` et `/invoice/2`. Quels codes HTTP obtiens-tu, et
   laquelle des deux requêtes est la preuve d'une IDOR ?
2. Pourquoi `/invoice/99` renvoie-t-il 404, et pourquoi cela ne démontre-t-il rien sur le contrôle
   d'accès ?
3. Écris la requête `curl` qui prouve l'élévation verticale, et donne le corps JSON de la réponse.
4. Relance l'application avec `HARDENED=1` et rejoue les deux preuves. Que change le code HTTP du
   cas A, et pourquoi 404 plutôt que 403 ?

<details>
<summary>Correction</summary>

**Question 1 — horizontal :**

```bash
curl -s -i -c /tmp/c1.txt -d 'user=alice&pw=alice123' http://127.0.0.1:5001/login | sed -n '/^{/p'
curl -s -o /dev/null -w '%{http_code}\n' -b /tmp/c1.txt http://127.0.0.1:5001/invoice/1
curl -s -i -b /tmp/c1.txt http://127.0.0.1:5001/invoice/2 | sed -n '1p;/^{/p'
```

```text
{"ok":true,"uid":1}
200
HTTP/1.1 200 OK
{"amount":42000,"id":2,"label":"prestation conseil","owner":2}
```

La seconde requête est la preuve : `uid=1`, objet `owner=2`, réponse `200`. Un 200 sur un objet
d'autrui est la définition de l'IDOR.

**Question 2 — le 404 de `/invoice/99` :**

```text
HTTP/1.1 404 NOT FOUND
{"error":"facture inconnue"}
```

L'objet n'existe pas, donc la requête ne dit rien sur l'autorisation : elle ne prouve ni que le
contrôle est présent, ni qu'il est absent. C'est un faux positif classique du balayage : seuls les
identifiants **existants** et **appartenant à un autre** comptent.

**Question 3 — vertical :**

```bash
curl -s -i -b 'role=admin; session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k' \
     http://127.0.0.1:5001/admin | sed -n '1p;/^{/p'
```

```text
HTTP/1.1 200 OK
{"mrr":44600,"panel":"admin","users":3}
```

Le compte 1 est `user` en base : seul le cookie a changé.

**Question 4 — version corrigée :**

```bash
HARDENED=1 PORT=5002 python3 app.py &
curl -s -c /tmp/c2.txt -d 'user=alice&pw=alice123' http://127.0.0.1:5002/login >/dev/null
curl -s -i -b /tmp/c2.txt http://127.0.0.1:5002/invoice/2 | sed -n '1p;/^{/p'
curl -s -i -b 'role=admin; session=eyJ1aWQiOjF9.aw416g.EzHu8xxfEstQgS5MbN8DdkU7P9k' \
     http://127.0.0.1:5002/admin | sed -n '1p;/^{/p'
```

```text
HTTP/1.1 404 NOT FOUND
{"error":"acces refuse"}
HTTP/1.1 403 FORBIDDEN
{"error":"acces refuse"}
```

Le cas A passe de `200` à `404` : le serveur ne distingue plus « objet inexistant » et « objet
d'autrui », donc il ne permet pas l'énumération des identifiants valides. Le cas B passe de `200` à
`403` : le rôle est relu en base, le cookie ne sert plus à rien. À noter que l'objet légitime
(`/invoice/1`) continue de répondre `200` — une correction qui casse l'usage normal n'est pas une
correction.

**Nettoyage** :

```bash
pkill -f 'PORT=5002' ; pkill -f 'app.py' ; rm -f /tmp/idor.db /tmp/c1.txt /tmp/c2.txt
```

</details>

## Ce qu'il faut retenir

L'autorisation se décide côté serveur, à chaque requête, sur l'objet **et** sur l'action. Une IDOR
n'est pas un identifiant deviné : c'est une requête SQL sans clause de propriétaire. Un cookie qui
porte un rôle est une faille en attente, même signé si le serveur ne relit pas la base. Sur un objet
d'autrui, 404 vaut mieux que 403. Et aucun correctif ne tient sans un test d'autorisation par rôle et
par propriétaire dans la CI.
