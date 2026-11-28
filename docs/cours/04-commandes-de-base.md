# Cours 4 — Les commandes de base

[← Cours précédent](03-concurrence.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](05-expiration.md)

## Objectif

Une architecture de commandes propre et extensible, et les premières vraies commandes : `SET`, `GET`, `DEL`, `EXISTS`, `INCR` et compagnie, utilisables depuis `redis-cli` **et** depuis une vraie bibliothèque cliente.

---

## 1. La table des commandes

Il te faut un aiguillage : nom de commande → traitement. Un gros `switch` fonctionne pour 3 commandes, devient illisible à 30 et impossible à 80. La solution classique est une **table** (une `Map`) qui associe chaque nom à une description de la commande :
- son **nom** ;
- son **arité** (nombre d'arguments attendus) ;
- s'il s'agit d'une commande d'**écriture** (utile au cours 7 pour la persistance) ;
- le **traitement** lui-même, qui reçoit les arguments et l'accès aux données, et renvoie une réponse.

Tu peux représenter le traitement par une interface fonctionnelle et enregistrer les commandes avec des références de méthodes. Regroupe-les par famille dans des classes séparées (connexion, chaînes, clés…), comme Redis le fait dans ses fichiers `t_string.c`, `t_list.c`, etc.

### Les noms sont insensibles à la casse

`get`, `GET` et `GeT` désignent la même commande. Normalise en majuscules avant la recherche.

> **Piège classique** : `toUpperCase()` sans argument utilise la langue du système. En turc, `"i".toUpperCase()` donne `"İ"` (un I avec un point), et ta commande `ping` n'est plus reconnue. Utilise toujours `toUpperCase(Locale.ROOT)`.

### L'arité, à la façon de Redis

Redis décrit l'arité d'une commande par un seul nombre, **nom de la commande compris** :
- **positif** : nombre exact (`GET` = 2 : `GET` + la clé) ;
- **négatif** : nombre minimal (`DEL` = -2 : `DEL` + au moins une clé).

Vérifie l'arité dans l'aiguillage, une seule fois, avant d'appeler le traitement. Tes commandes n'auront plus à le faire.

### Des messages d'erreur exacts

Les bibliothèques clientes et les outils analysent parfois les messages. Reprends ceux de Redis :

| Situation | Message |
|---|---|
| Commande inconnue | `ERR unknown command 'foo', with args beginning with: 'a' 'b' ` |
| Mauvais nombre d'arguments | `ERR wrong number of arguments for 'get' command` |
| Valeur non entière pour `INCR` | `ERR value is not an integer or out of range` |
| Dépassement de capacité | `ERR increment or decrement would overflow` |
| Option inconnue | `ERR syntax error` |

Pour connaître le comportement exact d'une commande, lance un vrai Redis (Memurai ou Docker) et compare avec `redis-cli`. C'est ta référence.

## 2. Le stockage

Une `HashMap` suffit, puisque ton modèle de concurrence (cours 3) garantit qu'une seule commande s'exécute à la fois. **Note-le en commentaire sur la classe** : « non thread-safe, protégée par le verrou d'exécution ». Le prochain lecteur, c'est-à-dire toi dans trois semaines, te remerciera.

### Le problème des clés `byte[]`

Les clés sont binary-safe : ce sont des `byte[]`. Mais **un `byte[]` ne peut pas servir de clé de `HashMap`** : `equals` et `hashCode` d'un tableau comparent les références, pas le contenu. Deux tableaux identiques sont deux clés différentes.

Fais l'essai pour t'en convaincre, puis choisis une solution :
- **un `record` qui enveloppe le tableau**. Attention : un record avec un champ tableau compare aussi les références ! Il faut redéfinir `equals` et `hashCode` avec `Arrays.equals` et `Arrays.hashCode` ;
- **`ByteBuffer.wrap(bytes)`**, qui compare bien le contenu, mais reste modifiable ;
- **une `String` construite en ISO-8859-1** : cet encodage associe exactement un caractère à chaque octet, donc la conversion est sans perte et réversible. Simple, mais à documenter, car ça surprend.

Écris ton choix et sa raison dans `docs/decisions.md`. Les valeurs, elles, peuvent rester des `byte[]`.

## 3. Les commandes

Pour chacune, lis sa page sur https://redis.io/docs/latest/commands/ (par exemple `.../commands/set/`). Concentre-toi sur la section « Return information » et les exemples.

| Commande | Arité | Réponse | À surveiller |
|---|:-:|---|---|
| `PING [message]` | -1 | `PONG`, ou le message en bulk | Deux formes de réponse |
| `ECHO message` | 2 | Le message | |
| `SET clé valeur` | -3 | `OK` | Les options (`EX`, `NX`…) viendront au cours 5 |
| `GET clé` | 2 | La valeur ou « absent » | |
| `DEL clé [clé ...]` | -2 | Nombre de clés **réellement** supprimées | |
| `EXISTS clé [clé ...]` | -2 | Nombre de clés existantes | `EXISTS a a` compte `a` deux fois ! |
| `INCR` / `DECR clé` | 2 | Nouvelle valeur | Clé absente = 0 |
| `INCRBY` / `DECRBY clé n` | 3 | Nouvelle valeur | Dépassement de capacité |
| `MGET clé [clé ...]` | -2 | Tableau, avec « absent » pour les clés manquantes | |
| `MSET clé valeur [...]` | -3 | `OK` | Nombre impair d'arguments = erreur ; atomique |

**`INCR` et les nombres.** Redis stocke les nombres comme des **chaînes** : `SET a 10` puis `INCR a` donne 11, et `GET a` renvoie la chaîne `"11"`. L'analyse est stricte : `" 10"`, `"10.5"` ou `"abc"` → erreur. Pour le dépassement, regarde `Math.addExact`.

### Les commandes « de politesse » pour les clients

Les vrais clients envoient des commandes à la connexion, avant même ta première commande. Sans elles, certains affichent des erreurs ou refusent de se connecter :

| Commande | Qui l'envoie | Réponse minimale acceptable |
|---|---|---|
| `COMMAND` (souvent `COMMAND DOCS`) | `redis-cli` récent, pour l'aide en ligne | Un tableau vide |
| `CLIENT SETNAME` / `CLIENT SETINFO` | Jedis, Lettuce, etc. | `OK` |
| `SELECT 0` | Les clients configurés sur la base 0 | `OK` (et une erreur pour les autres numéros) |
| `INFO` | Outils de supervision, Spring Boot | Une chaîne bulk avec au moins une ligne `redis_version:...` |
| `HELLO 3` | Lettuce (le client de Spring) | Une erreur « commande inconnue » suffit : il repasse en RESP2 |

Pour découvrir ce qu'un client envoie, journalise toutes les commandes reçues (ton utilitaire d'affichage du cours 1), et connecte-toi avec lui.

## 4. Les tests

**Tests unitaires des commandes, sans réseau.** Appelle directement ton point d'exécution (cours 3) avec une commande et vérifie la réponse. C'est rapide, précis, et ça ne dépend pas du protocole. Cas à couvrir :
- `GET` sur une clé absente ;
- `SET` puis `GET` ; `SET` qui écrase une valeur existante ;
- `DEL` sur des clés présentes, absentes, et en double ;
- `EXISTS a a` → 2 ;
- `INCR` sur une clé absente, sur `"10"`, sur `"abc"`, et sur la valeur maximale d'un `long` ;
- `MSET` avec un nombre impair d'arguments ;
- nom de commande en minuscules ;
- mauvais nombre d'arguments, commande inconnue ;
- une clé et une valeur avec des octets non imprimables (binary-safe de bout en bout).

**Le test de concurrence** (promis au cours 3) : lance N threads qui envoient chacun M `INCR compteur`, puis vérifie que la valeur finale vaut **exactement** N × M. Fais-le d'abord sur ton point d'exécution directement. Au cours 9, tu le referas avec de vrais clients réseau.

Retire ton verrou pour voir le test échouer : c'est la preuve qu'il teste vraiment quelque chose.

---

## C'est fini quand…

- [ ] Toutes les commandes du tableau fonctionnent depuis `redis-cli`, avec les mêmes réponses qu'un vrai Redis
- [ ] Les erreurs d'arité et les commandes inconnues renvoient les messages de Redis
- [ ] Le test « N × M `INCR` » passe, et échoue sans verrou
- [ ] Ton choix pour les clés `byte[]` est documenté
- [ ] Ajouter une commande ne demande de toucher qu'à un seul endroit

## Pièges

- **`toUpperCase()` sans `Locale.ROOT`** (voir plus haut).
- **Comparer des `byte[]` avec `==` ou `equals`** : utilise `Arrays.equals`.
- **Un record avec un champ tableau** compare les références (voir plus haut).
- **Convertir une valeur en `String` en UTF-8 puis la reconvertir** : des octets invalides en UTF-8 sont remplacés par `?`, et la donnée est corrompue. Ne convertis que pour analyser un nombre.
- **Laisser une exception sortir d'une commande** : elle doit devenir une réponse d'erreur, jamais tuer la connexion.

## Pour aller plus loin

- `APPEND`, `STRLEN`, `GETDEL`, `SETNX`, `GETRANGE` : faciles à ajouter une fois l'architecture en place.
- Dans le code de Redis : `src/t_string.c` et la table des commandes dans `src/commands.def`.
