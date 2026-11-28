# Cours 2 — Le protocole RESP

[← Cours précédent](01-squelette-tcp.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](03-concurrence.md)

## Objectif

Remplacer la réponse naïve du cours 1 par un vrai **lecteur** (octets → commande) et un vrai **écrivain** (réponse → octets), testés en profondeur. C'est le cœur du projet : tout le reste s'appuie dessus.

---

## 1. RESP en 5 minutes

RESP (*REdis Serialization Protocol*) est le format qu'utilisent Redis et tous ses clients. Tu implémentes **RESP2**, la version que tous les clients savent parler.

Chaque valeur commence par **un caractère** qui annonce son type, et chaque ligne se termine par `\r\n` :

| Type | Préfixe | Exemple | Signification |
|---|:-:|---|---|
| Chaîne simple | `+` | `+OK\r\n` | Texte court, sans retour à la ligne |
| Erreur | `-` | `-ERR unknown command\r\n` | Le premier mot est le type d'erreur |
| Entier | `:` | `:42\r\n` | Entier signé 64 bits |
| Chaîne « bulk » | `$` | `$5\r\nhello\r\n` | Longueur en **octets**, puis les octets, puis `\r\n` |
| Chaîne absente | `$` | `$-1\r\n` | « Pas de valeur » (un `GET` sur une clé inexistante) |
| Tableau | `*` | `*2\r\n$3\r\nGET\r\n$1\r\na\r\n` | Nombre d'éléments, puis les éléments |
| Tableau absent | `*` | `*-1\r\n` | Rare, mais existe |

**Ce que le client envoie** est toujours un **tableau de chaînes bulk** : le nom de la commande, puis ses arguments. `SET name nico` devient :

```
*3\r\n$3\r\nSET\r\n$4\r\nname\r\n$4\r\nnico\r\n
```

**Ce que le serveur répond** peut être n'importe lequel des types ci-dessus.

À lire absolument : la spécification officielle, https://redis.io/docs/latest/develop/reference/protocol-spec/ (sections RESP2).

## 2. Pourquoi des longueurs plutôt que des séparateurs ?

Pourquoi ne pas simplement découper `SET name nico` sur les espaces ? Parce qu'une valeur peut contenir **n'importe quel octet** : des espaces, des `\r\n`, une image, du JSON. En annonçant la longueur à l'avance, le lecteur sait exactement combien d'octets lire, sans jamais interpréter leur contenu. On dit que le protocole est **binary-safe**.

Conséquences pour toi :
- les arguments sont des **`byte[]`**, pas des `String` ;
- la longueur annoncée est en **octets**. `"é"` fait 1 caractère mais 2 octets en UTF-8. Si tu écris `s.length()` au lieu de la longueur des octets, tu corromps le flux dès le premier accent.

## 3. Le format « inline »

Quand tu tapes `PING` dans `nc` ou telnet, le serveur reçoit `PING\r\n`, sans `*` ni `$`. Redis accepte ce format pour le débogage : si le premier octet n'est pas `*`, la ligne entière est découpée sur les espaces. C'est pratique pour tes démos, et facile à ajouter une fois le format principal en place.

## 4. Conception

Sépare bien les responsabilités :

- **Le lecteur** transforme un flux d'octets en commandes. Il ne sait rien des commandes Redis, il ne connaît que la syntaxe.
- **L'écrivain** transforme une réponse en octets.
- **Le type « réponse »** décrit ce qu'une commande renvoie, sans rien savoir de l'encodage. Une `sealed interface` avec un `record` par type de réponse est idéale : le compilateur vérifie alors que l'écrivain gère tous les cas dans son `switch` (essaie d'en oublier un pour voir l'erreur).

Pourquoi cette séparation ? Tes commandes (cours 4) renverront des réponses sans jamais manipuler d'octets RESP. Tu pourras tester une commande sans réseau, et tester le protocole sans commandes.

**Questions de conception à trancher** (note tes réponses dans `docs/decisions.md`) :
- Que renvoie le lecteur quand le client se déconnecte proprement entre deux commandes ? Et au milieu d'une commande ? Ce sont deux situations différentes.
- Comment signaler une erreur de protocole ? Une exception dédiée est un bon choix.
- Faut-il lire octet par octet ? Sur un flux bufferisé, oui, c'est simple et rapide. Sans buffer, chaque lecture d'un octet est un appel système : c'est catastrophique.

## 5. Robustesse : ne fais pas confiance au client

Un client malveillant (ou bogué) peut t'envoyer `*999999999\r\n` ou `$2147483647\r\n`. Si tu alloues aveuglément un tableau de cette taille, ton serveur meurt.

- Fixe des **limites** : Redis limite une chaîne à 512 Mo et rejette les tailles absurdes.
- Une ligne sans `\r\n` ne doit pas grossir à l'infini : limite aussi la longueur d'une ligne.
- En cas d'erreur de protocole, Redis répond `-ERR Protocol error: ...` puis **ferme la connexion** : impossible de savoir où reprendre dans le flux.

## 6. Le pipelining

Un client peut envoyer 100 commandes d'un coup sans attendre les réponses (c'est ce que fait `redis-benchmark -P 16`, et les bibliothèques clientes le font souvent). Ta boucle doit donc :
1. lire une commande ;
2. la traiter et écrire la réponse **dans le tampon de sortie** ;
3. recommencer.

Quand faut-il vider le tampon (`flush`) ? Après chaque réponse, c'est correct mais lent : un appel système par commande. L'astuce de Redis : ne vider le tampon que lorsqu'il **n'y a plus rien à lire** pour l'instant. Regarde ce que fait `InputStream.available()` sur un flux bufferisé. Tu mesureras la différence à l'étape 10.

## 7. Les tests à écrire

Teste le lecteur sans réseau, en lui donnant un `ByteArrayInputStream`. Cas à couvrir :

**Cas normaux**
- une commande simple (`PING`) ;
- une commande avec plusieurs arguments ;
- une valeur contenant `\r\n` (binary-safe) ;
- une valeur vide (`$0\r\n\r\n`) ;
- des caractères UTF-8 multi-octets ;
- plusieurs commandes à la suite dans le même flux (pipelining) ;
- le format inline, avec plusieurs espaces entre les mots.

**Cas limites et erreurs**
- flux vide → « fin propre » ;
- flux coupé au milieu d'une commande → erreur de fin de flux ;
- `$` attendu mais autre caractère reçu → erreur de protocole ;
- longueur non numérique, négative ou au-delà de la limite → erreur de protocole ;
- `\r` non suivi de `\n` → erreur de protocole.

Teste l'écrivain avec un `ByteArrayOutputStream` : un test par type de réponse, plus un tableau imbriqué et une chaîne avec accents (vérifie la longueur en octets).

Ensuite, branche le tout dans ton serveur : `PING` → `+PONG`, toute autre commande → `-ERR unknown command '...'`. Vérifie avec `redis-cli`.

---

## C'est fini quand…

- [ ] Tous les tests du lecteur et de l'écrivain passent
- [ ] `redis-cli -p 6380 ping` → `PONG` et `redis-cli -p 6380 foo` → une erreur propre
- [ ] `PING` tapé dans `nc` fonctionne (inline)
- [ ] Envoyer n'importe quoi au serveur ne le fait pas planter
- [ ] La raison du « longueur en octets » est claire pour toi

## Pièges

- **Longueur en caractères au lieu d'octets** (voir plus haut). Le bug le plus fréquent.
- **Oublier de consommer le `\r\n` après une chaîne bulk** : la commande suivante commence alors par `\r\n` et tout se décale.
- **`InputStream.read(byte[])` ne remplit pas forcément le tableau** : il peut renvoyer moins d'octets que demandé. Regarde plutôt `readNBytes`.
- **Convertir les arguments en `String` trop tôt** : garde des `byte[]` dans le lecteur, convertis seulement là où c'est nécessaire.

## Pour aller plus loin

- **RESP3** existe (nouveaux types : map, booléen, double…). Les clients modernes envoient `HELLO 3` à la connexion pour le demander. Si tu réponds par une erreur, ils se rabattent sur RESP2 : tu n'as donc rien à faire pour l'instant.
- Dans le code de Redis, la lecture se trouve dans `src/networking.c` (`processMultibulkBuffer`).
