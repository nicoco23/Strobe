# Cours 5 — L'expiration

[← Cours précédent](04-commandes-de-base.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](06-types.md)

## Objectif

Des clés qui disparaissent toutes seules après un délai : `SET session abc EX 3600`, `EXPIRE`, `TTL`… C'est la fonctionnalité qui fait de Redis un **cache**, et c'est celle dont Cue aura besoin.

Tu vas aussi apprendre deux techniques très utiles au-delà de Strobe : **tester du code qui dépend du temps sans attendre**, et **tirer un élément au hasard en temps constant**.

---

## 1. Durée ou date absolue ?

Quand un client envoie `EXPIRE k 60`, faut-il retenir « 60 secondes » ou « le 26/11 à 16 h 05 min 12 s » ?

Retiens toujours une **date absolue** (en millisecondes depuis l'époque Unix). Une durée n'a de sens que par rapport à un instant de départ, qu'il faudrait aussi stocker. Avec une date absolue, la question « cette clé est-elle expirée ? » devient une simple comparaison avec l'heure actuelle. Et au cours 7, tu verras que c'est indispensable pour la persistance.

> **Horloge murale ou monotone ?** `System.nanoTime()` est idéal pour mesurer une durée, mais sa valeur n'a pas de sens absolu et ne survit pas à un redémarrage. Pour des dates d'expiration qui seront écrites sur disque, il faut l'heure « murale » (`System.currentTimeMillis()` ou `Instant`). Redis fait le même choix.

## 2. Tester le temps sans attendre

Un test qui fait `Thread.sleep(10_000)` pour vérifier qu'une clé expire est lent et fragile. La solution : **ne jamais appeler l'horloge directement** dans ton code. Injecte-la.

Java fournit l'interface `java.time.InstantSource` (et la classe `Clock`). Ton stockage reçoit une source de temps à sa création :
- en production, l'horloge système ;
- dans les tests, une **fausse horloge** que tu avances à la main : « on est à t, j'avance de 9,999 s, la clé existe encore ; j'avance de 1 ms, elle a disparu ».

Écris cette fausse horloge toi-même dans tes tests : c'est une petite classe. Ce principe d'injection de dépendance est exactement ce que Spring fera pour toi dans Cue.

## 3. Où stocker les dates d'expiration ?

Deux possibilités :
- **dans l'entrée de chaque clé** (la valeur et sa date d'expiration ensemble) ;
- **dans une seconde structure**, réservée aux clés qui ont une expiration. C'est le choix de Redis (son dictionnaire `expires`).

Réfléchis avec la section 6 en tête : pour l'expiration active, tu devras tirer au hasard **parmi les clés qui expirent**. Laquelle des deux organisations rend ça facile ? Note ton choix.

## 4. Les commandes

| Commande | Réponse | À surveiller |
|---|---|---|
| `EXPIRE clé secondes` | 1 si appliqué, 0 si la clé n'existe pas | Délai ≤ 0 : la clé est **supprimée** (réponse 1) |
| `PEXPIRE clé ms` | Idem | |
| `PEXPIREAT clé timestamp-ms` | Idem | Date passée : clé supprimée. Tu en auras besoin au cours 7 |
| `TTL clé` | Secondes restantes | **-2** si la clé n'existe pas, **-1** si elle n'expire pas |
| `PTTL clé` | Millisecondes restantes | Mêmes codes -2 / -1 |
| `PERSIST clé` | 1 si une expiration a été retirée, 0 sinon | |

Et les options de `SET` (relis sa page sur redis.io) :

| Option | Effet |
|---|---|
| `EX s` / `PX ms` | Expiration relative |
| `EXAT ts` / `PXAT ts-ms` | Expiration absolue (facultatif) |
| `NX` | N'écrit que si la clé **n'existe pas** (réponse « absent » sinon) |
| `XX` | N'écrit que si la clé **existe** |
| `KEEPTTL` | Garde l'expiration actuelle |

Règles subtiles, à vérifier sur un vrai Redis :
- un `SET` **sans** option **efface** l'expiration existante ;
- `INCR`, `APPEND` et les autres modifications **conservent** l'expiration ;
- `EX` et `PX` ensemble, ou `NX` et `XX` ensemble → `ERR syntax error` ;
- `EX 0` ou négatif → `ERR invalid expire time in 'set' command` ;
- les options sont insensibles à la casse (`ex` = `EX`).

L'analyse des options de `SET` est un bon exercice : une petite boucle sur les arguments, avec des règles d'exclusion. Garde-la lisible.

## 5. L'expiration « paresseuse »

Première stratégie, la plus simple : à **chaque accès** à une clé, vérifie si elle est expirée. Si oui, supprime-la et fais comme si elle n'avait jamais existé.

Le risque : oublier cette vérification dans une commande. La parade : **un seul point d'accès** aux clés dans ton stockage, qui fait toujours la vérification. Aucune commande ne doit accéder à la `Map` directement.

## 6. L'expiration « active »

Problème de la stratégie paresseuse : une clé qu'on ne relit jamais reste **en mémoire pour toujours**. Imagine un million de sessions expirées que personne ne consulte plus.

Redis lance donc une **tâche de fond**, environ 10 fois par seconde :
1. tirer **20 clés au hasard** parmi celles qui ont une expiration ;
2. supprimer celles qui sont expirées ;
3. si **plus de 25 %** étaient expirées, il en reste probablement beaucoup : recommencer immédiatement (avec une limite de temps pour ne pas bloquer le serveur).

C'est un algorithme **probabiliste** : il ne garantit pas que tout est nettoyé à la milliseconde, mais il borne la mémoire gaspillée avec un coût faible.

### Le défi : tirer une clé au hasard en temps constant

Une `HashMap` ne sait pas donner « un élément au hasard » sans tout parcourir. Une `ArrayList` le sait (un index aléatoire), mais retirer un élément au milieu coûte cher, et retrouver la position d'une clé aussi.

**Exercice de conception** : invente une structure qui fait les trois opérations en temps constant : **ajouter** une clé, **retirer** une clé, **tirer** une clé au hasard.
Indice : combine une liste et une table de positions. Pour retirer un élément sans décaler toute la liste, que peux-tu faire avec le **dernier** élément ?

C'est une question d'entretien classique (« insert / delete / getRandom en O(1) »). Écris des tests dédiés pour cette structure.

### La tâche de fond

Regarde `ScheduledExecutorService` pour exécuter une tâche à intervalle régulier. Point crucial : la tâche modifie les données, elle doit donc respecter **ton modèle de concurrence** du cours 3.

Pour la tester sans attendre, rends le « cycle de nettoyage » appelable directement depuis un test, avec la fausse horloge et un générateur aléatoire à graine fixe (`new Random(42)`) pour que le test soit reproductible.

## 7. Les tests

- `SET k v EX 10` : existe à t + 9,999 s, disparaît à t + 10 s ;
- `TTL` sur une clé absente (-2), sans expiration (-1), avec expiration ;
- `EXPIRE` avec 0 ou un délai négatif supprime la clé ;
- `PERSIST` puis `TTL` → -1 ;
- `SET` sans option efface l'expiration ; `SET ... KEEPTTL` la garde ;
- `INCR` sur une clé avec expiration la conserve ;
- `SET ... NX` sur une clé existante ne fait rien ; `XX` sur une clé absente non plus ;
- combinaisons d'options invalides → erreur ;
- expiration active : 1 000 clés qui expirent sans jamais être relues → après quelques cycles, il n'en reste (presque) plus.

---

## C'est fini quand…

- [ ] Aucun test n'utilise `Thread.sleep` pour l'expiration
- [ ] Toutes les commandes et options du cours se comportent comme sur un vrai Redis
- [ ] Une clé jamais relue finit par être supprimée de la mémoire
- [ ] Ta structure « ajouter / retirer / tirer au hasard » fonctionne en temps constant et elle est testée
- [ ] La tâche de fond respecte ton modèle de concurrence

## Pièges

- **Dépassement de capacité** : `EXPIRE k 9223372036854775807` multiplié par 1 000 dépasse un `long`. Regarde `Math.multiplyExact` et renvoie l'erreur de Redis.
- **Oublier de retirer l'expiration** quand la clé est supprimée ou écrasée : la nouvelle clé du même nom hériterait de l'ancienne date.
- **`TTL` et l'arrondi** : regarde comment Redis arrondit les secondes restantes (le code de `ttlGenericCommand` dans `src/expire.c`).
- **Accès direct à la `Map` dans une commande** : l'expiration paresseuse ne joue plus.

## Pour aller plus loin

- Les options `NX`, `XX`, `GT`, `LT` de `EXPIRE` (Redis 7).
- L'option `GET` de `SET`, qui renvoie l'ancienne valeur.
- Lis `activeExpireCycle` dans `src/expire.c` : l'algorithme réel, avec sa gestion du temps.
