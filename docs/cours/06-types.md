# Cours 6 — Listes, hashes et types

[← Cours précédent](05-expiration.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](07-persistance.md)

## Objectif

Une valeur n'est plus seulement une chaîne : elle peut être une **liste** ou une **table de hachage** (« hash »). Tu vas modéliser ça proprement avec les outils modernes de Java, puis ajouter `KEYS` et son petit moteur de motifs.

---

## 1. Modéliser une valeur qui a plusieurs formes

Une clé contient **soit** une chaîne, **soit** une liste, **soit** un hash. C'est un cas d'école pour les **types scellés** :

- une `sealed interface` pour « une valeur » ;
- un type par forme (un `record` est souvent parfait) ;
- et partout où tu dois traiter les différentes formes, un `switch` avec **pattern matching**.

L'intérêt : le compilateur connaît la liste exhaustive des formes. Si tu ajoutes un jour les ensembles (`SADD`), chaque `switch` qui ne les gère pas **refusera de compiler**. Aucune commande oubliée.

À lire : JEP 409 (classes scellées) et JEP 441 (pattern matching pour `switch`).

**Question à trancher** : un `record` est censé être immuable, mais une liste Redis se modifie à chaque `LPUSH`. Un `record` qui contient une collection modifiable est-il acceptable ? Ou préfères-tu une classe classique pour les listes et les hashes ? Il n'y a pas de mauvaise réponse, mais justifie la tienne.

## 2. L'erreur `WRONGTYPE`

`SET a 1` puis `LPUSH a x` doit échouer avec :

```
WRONGTYPE Operation against a key holding the wrong kind of value
```

Et `GET` sur une liste aussi. Centralise ce contrôle : un accès « donne-moi la liste stockée sous cette clé » qui lève l'erreur si ce n'est pas une liste. Il s'appuie sur le point d'accès unique du cours 5 (avec l'expiration paresseuse).

## 3. Les listes

| Commande | Réponse | À surveiller |
|---|---|---|
| `LPUSH clé v [v ...]` / `RPUSH` | Nouvelle longueur | `LPUSH k a b c` donne la liste **c, b, a** |
| `LPOP clé [nombre]` / `RPOP` | La valeur, ou un tableau si `nombre` est donné | Liste vide ou absente : « absent » |
| `LRANGE clé début fin` | Tableau | **Indices négatifs**, bornes inclusives |
| `LLEN clé` | Longueur | 0 si la clé n'existe pas |

**`LRANGE` mérite toute ton attention.** Lis sa page sur redis.io :
- `-1` désigne le dernier élément, `-2` l'avant-dernier… ;
- un indice hors limites est **ramené** dans les limites, ce n'est pas une erreur ;
- si début > fin après conversion, le résultat est vide ;
- `LRANGE k 0 -1` renvoie toute la liste.

Écris les cas sur papier avant de coder : liste de 5 éléments, et `(0, 2)`, `(-3, -1)`, `(3, 100)`, `(-100, 1)`, `(4, 2)`.

### Quelle structure de données ?

| Structure | Ajout/retrait aux extrémités | Accès par indice (pour `LRANGE`) |
|---|---|---|
| `ArrayList` | Rapide à la fin, **lent au début** (tout décaler) | Rapide |
| `LinkedList` | Rapide | Lent, et très gourmand en mémoire |
| `ArrayDeque` | Rapide aux deux bouts | **Pas d'accès par indice** : il faut itérer |

Aucune n'est parfaite. Redis utilise une structure maison (« quicklist »). Choisis, justifie dans `docs/decisions.md` et mesure plus tard si tu veux.

**Défi facultatif** : écris ta propre file circulaire (un tableau, un indice de début, une taille), qui offre ajout/retrait aux deux bouts **et** accès par indice en temps constant. C'est l'implémentation interne d'`ArrayDeque`, plus l'accès par indice.

### Règle importante : pas de liste vide

Redis ne garde **jamais** une liste vide : quand le dernier élément est retiré, la clé disparaît (`EXISTS` → 0, `TYPE` → `none`). Même règle pour les hashes.

## 4. Les hashes

Un hash est une petite table « champ → valeur » rangée sous une clé, pratique pour un objet : `HSET user:42 nom Nico ville Paris`.

| Commande | Réponse | À surveiller |
|---|---|---|
| `HSET clé champ valeur [champ valeur ...]` | Nombre de champs **nouveaux** | Un champ mis à jour ne compte pas |
| `HGET clé champ` | La valeur ou « absent » | |
| `HDEL clé champ [champ ...]` | Nombre de champs supprimés | Dernier champ supprimé = clé supprimée |
| `HGETALL clé` | Tableau **à plat** : champ1, valeur1, champ2, valeur2… | |
| `HLEN clé` | Nombre de champs | |
| `HEXISTS clé champ` | 1 ou 0 | |

Les champs sont binary-safe, comme les clés : tu retrouves le problème des `byte[]` du cours 4. Réutilise ta solution.

## 5. Les commandes sur l'ensemble des clés

| Commande | Réponse |
|---|---|
| `TYPE clé` | `string`, `list`, `hash`, ou `none` (en chaîne simple) |
| `DBSIZE` | Nombre de clés |
| `FLUSHALL` / `FLUSHDB` | `OK`, tout est effacé (expirations comprises) |
| `KEYS motif` | Tableau des clés correspondant au motif |

### `KEYS` et les motifs glob

`KEYS user:*` utilise des motifs « glob » (comme dans un terminal) :

| Motif | Correspond à |
|---|---|
| `*` | N'importe quelle suite de caractères, même vide |
| `?` | Exactement un caractère |
| `[abc]` | Un caractère parmi a, b, c |
| `[^a]` | Un caractère sauf a |
| `[a-z]` | Un caractère dans l'intervalle |
| `\*` | Le caractère `*` lui-même |

**Écris ton propre moteur de correspondance**, sans passer par les expressions régulières de Java. Les regex fonctionneraient, mais écrire le moteur toi-même est bien plus formateur, et il y a un vrai piège algorithmique :

> Une implémentation récursive naïve du `*` peut devenir **exponentielle** avec un motif comme `*a*a*a*a*a*a*b` testé sur une longue chaîne de `a`. Un client malveillant pourrait geler ton serveur. Redis a lui-même dû corriger une faille de déni de service de ce type. Cherche comment traiter le `*` sans retour arrière explosif (indice : il suffit de mémoriser la position du **dernier** `*` rencontré).

Teste ton moteur à part, avec beaucoup de cas : motif vide, `*` seul, `?` en fin de chaîne, crochets mal fermés, échappements, et un test de performance sur le motif piège (il doit répondre instantanément).

**Note** : `KEYS` parcourt **toutes** les clés et bloque le serveur pendant ce temps. Sur un vrai Redis en production, on lui préfère `SCAN`, qui parcourt par petits morceaux (piste pour la v0.2).

## 6. Les tests

- `LPUSH k a b c` puis `LRANGE k 0 -1` → c, b, a ;
- tous les cas de `LRANGE` notés sur papier ;
- `LPOP` jusqu'à vider la liste → la clé n'existe plus ;
- `LPOP k 2` renvoie un tableau ;
- `HSET` qui ajoute 2 champs et en met 1 à jour → réponse 2 ;
- `HDEL` du dernier champ → la clé n'existe plus ;
- `WRONGTYPE` dans les deux sens (`GET` sur une liste, `LPUSH` sur une chaîne) ;
- `TYPE` pour chaque forme, et `none` ;
- `KEYS` avec plusieurs motifs, et des clés expirées qui ne doivent pas apparaître ;
- `FLUSHALL` puis `DBSIZE` → 0.

---

## C'est fini quand…

- [ ] Ajouter un type de valeur fictif fait échouer la compilation partout où il manque un cas
- [ ] Les listes et les hashes se comportent comme sur un vrai Redis, y compris `LRANGE` et ses indices négatifs
- [ ] Aucune liste ni aucun hash vide ne reste en mémoire
- [ ] Ton moteur de motifs passe tous ses tests, y compris le motif piège
- [ ] Tes choix de structures sont documentés

## Pièges

- **L'ordre de `LPUSH` avec plusieurs valeurs** (voir plus haut).
- **Renvoyer la collection interne** au lieu d'une copie : une modification ultérieure changerait ce que tu as déjà renvoyé.
- **`HGETALL` au format clé → valeur** : en RESP2, c'est un tableau à plat.
- **Oublier l'expiration** dans `KEYS` : une clé expirée mais pas encore nettoyée ne doit pas apparaître.

## Pour aller plus loin

- Les ensembles : `SADD`, `SREM`, `SMEMBERS`, `SISMEMBER`, `SINTER`.
- `LINDEX`, `LSET`, `LTRIM`, `HINCRBY`.
- Les commandes bloquantes comme `BLPOP` : un vrai défi de concurrence (attendre sans tenir le verrou).
- Dans le code de Redis : `src/t_list.c`, `src/t_hash.c`, et `stringmatchlen` dans `src/util.c`.
