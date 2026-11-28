# Cours 3 — Plusieurs clients en même temps

[← Cours précédent](02-protocole-resp.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](04-commandes-de-base.md)

## Objectif

Servir des centaines de clients simultanément, **sans jamais produire un résultat faux**. Tu vas choisir un modèle de concurrence, le justifier, et le préparer pour les commandes du cours 4.

C'est l'étape la plus « théorique » : prends le temps de comprendre, c'est exactement ce qu'on te demandera en entretien.

---

## 1. Le problème

Au cours 1, le second `redis-cli` restait bloqué : ton serveur ne sert qu'**un client à la fois**, parce que le thread principal est occupé à lire le premier.

Il faut donc traiter chaque client **en parallèle**. Trois grandes approches existent :

| Approche | Principe | Pour | Contre |
|---|---|---|---|
| Un thread système par client | `new Thread(...)` à chaque `accept()` | Code simple et bloquant | Chaque thread coûte environ 1 Mo de pile : quelques milliers maximum |
| Boucle d'événements (NIO) | Un seul thread surveille toutes les sockets avec un `Selector` | Très économe (c'est le modèle de Redis et de Netty) | Code beaucoup plus complexe, plus de lecture bloquante |
| **Un thread virtuel par client** | Comme la première, mais avec des threads virtuels | Code simple **et** des centaines de milliers de clients | Nécessite Java 21+ |

## 2. Les threads virtuels

Un thread virtuel est un thread **géré par la JVM** plutôt que par le système. Quand il bloque sur une lecture réseau, la JVM le « décroche » de son thread système et en fait tourner un autre à la place. Tu écris du code bloquant, simple, et tu obtiens les performances d'une boucle d'événements.

Ce que tu dois savoir :
- on les crée avec `Thread.ofVirtual()` ou, plus pratique, avec un exécuteur qui crée un thread virtuel par tâche (cherche dans `java.util.concurrent.Executors`) ;
- on **ne les met pas en pool** : ils ne coûtent presque rien, on en crée un par tâche ;
- ils sont faits pour les tâches qui **attendent** (réseau, disque), pas pour le calcul pur.

À lire : JEP 444 (https://openjdk.org/jeps/444), en particulier les sections « Motivation » et « Using virtual threads ».

Mets ça en place : chaque client accepté est traité dans son propre thread virtuel. Vérifie avec deux puis dix `redis-cli` simultanés.

## 3. Le vrai problème : l'état partagé

Tant que tu ne fais que répondre `PONG`, tout va bien. Mais dès le cours 4, tous ces threads vont lire et modifier **les mêmes données**. Et là, tout peut mal tourner.

**Fais l'expérience** (dans un fichier d'essai, pas dans Strobe) : une `HashMap<String, Long>` avec une clé `"compteur"`. Lance 50 threads qui font chacun 1 000 fois « lire la valeur, ajouter 1, réécrire ». Affiche le résultat final. Tu devrais obtenir 50 000… et tu obtiendras moins, différemment à chaque exécution, voire une exception.

Tu viens de voir une **course aux données** (*race condition*). Deux threads lisent 41 en même temps, ajoutent 1, et écrivent tous les deux 42 : une incrémentation est perdue. C'est exactement ce qui arriverait avec deux clients qui font `INCR` en même temps.

Essaie ensuite avec une `ConcurrentHashMap`. Le résultat est-il juste ? Puis avec sa méthode `merge`. Qu'est-ce qui a changé ?

Conclusion à retenir : une structure « thread-safe » protège chacune de ses opérations, **pas une suite d'opérations**. Or beaucoup de commandes Redis sont des suites d'opérations :
- `INCR` lit, calcule, écrit ;
- `MSET a 1 b 2` doit modifier les deux clés **ensemble** : aucun client ne doit voir `a` modifié sans `b` ;
- au cours 7, l'ordre des commandes dans le fichier AOF doit être exactement l'ordre réel d'exécution.

## 4. Le modèle de Redis

Redis exécute toutes les commandes **sur un seul thread**, l'une après l'autre. Chaque commande est donc atomique par construction : impossible d'en voir une à moitié exécutée. C'est rapide parce qu'une commande prend quelques microsecondes : le goulot d'étranglement est le réseau, pas le calcul.

## 5. Ton choix

Trois options réalistes pour Strobe :

**A. Un verrou global.** Chaque thread client lit sa commande en parallèle, puis prend un verrou unique le temps de l'**exécuter**. On obtient le modèle de Redis (une commande à la fois) avec très peu de code. Les lectures et écritures réseau restent parallèles.

**B. Un seul thread d'exécution et une file d'attente.** Les threads clients déposent leurs commandes dans une file ; un unique thread les exécute et renvoie le résultat (regarde `CompletableFuture`). C'est la copie exacte du modèle de Redis, au prix d'un passage de relais entre threads à chaque commande.

**C. Des verrous fins** (par clé, ou par groupe de clés). Plus de parallélisme en théorie, mais les commandes sur plusieurs clés, l'ordre de l'AOF et les interblocages deviennent de vrais casse-têtes.

**Conseil : commence par A.** C'est simple, correct, et largement assez rapide. À l'étape 10, tu pourras essayer B et **mesurer** la différence : c'est une excellente section de README (« j'ai testé deux modèles, voici les chiffres »).

Quel verrou utiliser ? `synchronized` ou `ReentrantLock` (dans `java.util.concurrent.locks`). Avec Java 25, les deux fonctionnent bien avec les threads virtuels. Compare leurs possibilités (tentative avec délai, équité) et choisis.

**Écris ta décision dans `docs/decisions.md`** : l'option choisie, pourquoi, et ce que tu sacrifies.

## 6. Préparer la suite

Même avec une seule commande (`PING`), mets en place dès maintenant **le point d'entrée unique** par lequel passera toute exécution de commande : « exécuter cette commande et renvoyer la réponse ». C'est là que vivra ton verrou. Au cours 4, tu n'auras plus qu'à y brancher la table des commandes.

Pense aussi à ce qui arrivera ensuite : au cours 5, une **tâche de fond** supprimera les clés expirées ; au cours 7, une autre écrira sur le disque. Elles toucheront aux mêmes données. Comment s'intègrent-elles à ton modèle ?

## 7. Visibilité mémoire (le piège invisible)

Un thread peut ne **jamais voir** une modification faite par un autre thread si rien ne l'y oblige. Par exemple, un booléen « le serveur tourne » modifié par le thread qui arrête le serveur peut rester `true` pour les autres threads.

- Un verrou garantit la visibilité : tout ce qui a été écrit avant de rendre le verrou est visible par le prochain qui le prend.
- Pour un simple drapeau, le mot-clé `volatile` suffit.

À lire : *Java Concurrency in Practice*, chapitres 2 et 3 (« Thread Safety », « Sharing Objects »).

---

## C'est fini quand…

- [ ] Dix `redis-cli` simultanés reçoivent tous `PONG`
- [ ] Tu as fait l'expérience de la course aux données et tu sais l'expliquer
- [ ] Tu sais pourquoi une `ConcurrentHashMap` ne suffit pas pour `INCR` ou `MSET`
- [ ] Ton modèle de concurrence est choisi et documenté dans `docs/decisions.md`
- [ ] Toutes les commandes passeront par un point d'exécution unique

Le test « N clients × M `INCR` = N × M » viendra au cours 4, quand `INCR` existera.

## Pièges

- **Tenir le verrou pendant une écriture réseau** : si un client lent ne lit pas ses réponses, il bloque tout le monde. Le verrou ne doit couvrir que l'exécution de la commande, pas l'envoi de la réponse.
- **Ignorer les exceptions dans les threads** : une exception non attrapée dans un thread client disparaît silencieusement. Attrape-les et journalise-les.
- **Créer un pool de threads virtuels** : inutile et contre-productif.

## Pour aller plus loin

- Voir les threads virtuels de ton serveur en direct : `jcmd <pid> Thread.dump_to_file -format=json dump.json` (le `pid` se trouve avec `jcmd` sans argument).
- Depuis Redis 6, la lecture et l'écriture réseau peuvent se faire sur plusieurs threads (« I/O threads »), mais l'exécution reste sur un seul. C'est très proche de l'option A.
