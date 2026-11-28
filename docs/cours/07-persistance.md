# Cours 7 — La persistance (AOF)

[← Cours précédent](06-types.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](08-finitions-serveur.md)

## Objectif

Aujourd'hui, si Strobe s'arrête, tout est perdu. Tu vas ajouter un **journal des écritures** sur disque, relu au démarrage. Tu vas surtout comprendre ce que veut vraiment dire « mes données sont sur le disque ». C'est plus subtil qu'il n'y paraît.

---

## 1. Deux façons de sauvegarder

Redis propose deux mécanismes, combinables :

| | **RDB** (instantané) | **AOF** (journal) |
|---|---|---|
| Principe | Écrire régulièrement **tout l'état** dans un fichier | Ajouter **chaque commande d'écriture** à la fin d'un fichier |
| Perte en cas de panne | Tout depuis le dernier instantané | Au pire ~1 seconde (selon le réglage) |
| Taille du fichier | Compacte | Grossit sans cesse (d'où la « réécriture ») |
| Redémarrage | Rapide | Rejoue toutes les commandes |

Tu commences par l'**AOF** (*Append Only File*) : il se construit progressivement, et il réutilise ton protocole, puisque le journal est simplement une suite de commandes au format RESP. Ton écrivain du cours 2 écrit le fichier, ton lecteur le relit. Bonus : le fichier reste lisible dans VS Code, pratique pour déboguer.

À lire : la page « Redis persistence » de la documentation (https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/).

## 2. Quoi écrire, et quand

- **Seulement les commandes d'écriture** : rejouer `GET` ne sert à rien. Ta table de commandes sait déjà lesquelles écrivent (cours 4).
- **Après** l'exécution, et **seulement si elle a réussi** : une commande en erreur (`WRONGTYPE`…) ne doit pas finir dans le journal.
- **Dans l'ordre exact d'exécution.** Si deux clients font `SET a 1` et `SET a 2`, le journal doit refléter l'ordre réel, sinon le rejeu donne un autre résultat. Ton modèle de concurrence (cours 3) est-il suffisant pour le garantir ? Où doit se faire l'écriture dans le journal ?

## 3. Le piège des expirations relatives

Le client envoie `EXPIRE session 60` à 14 h 00. Tu l'écris tel quel dans le journal. Strobe redémarre à 15 h 00 et rejoue `EXPIRE session 60` : la session vit jusqu'à 15 h 01, alors qu'elle aurait dû disparaître à 14 h 01.

**Solution (celle de Redis) : ne pas écrire la commande telle quelle, mais son effet.** `EXPIRE session 60` reçu à 14 h 00 devient `PEXPIREAT session <timestamp de 14 h 01>` dans le journal. Même chose pour `SET ... EX 60`, qui devient un `SET` suivi d'un `PEXPIREAT`.

Conséquence de conception : ce qui est écrit dans le journal n'est **pas toujours** ce que le client a envoyé. Chaque commande d'écriture doit pouvoir dire « voici la ou les commandes à journaliser à ma place ». Comment exprimes-tu ça dans ton architecture ? Quelques autres cas à traiter :
- `EXPIRE k 0` supprime la clé : que journaliser ?
- `INCR` : faut-il journaliser `INCR`, ou un `SET` avec la nouvelle valeur ? Les deux fonctionnent : quel est l'avantage de chacun ?
- `SET ... NX` qui n'a rien écrit : faut-il journaliser quelque chose ?

## 4. « Écrit sur le disque », vraiment ?

Quand ton programme écrit dans un fichier, les octets vont d'abord dans un **tampon du système d'exploitation**, en mémoire. Le système les envoie sur le disque plus tard, quand il le décide. Si le **programme** plante, pas de souci : le système a les données. Mais si la **machine** s'éteint (coupure de courant), tout ce qui était dans le tampon est perdu.

Pour forcer l'écriture physique, il faut un appel `fsync`. En Java, c'est `FileChannel.force(...)`. C'est **lent** (de quelques dixièmes de milliseconde à plusieurs millisecondes selon le disque). D'où les trois politiques de Redis, réglables avec `appendfsync` :

| Politique | Fonctionnement | Perte maximale si coupure de courant | Vitesse |
|---|---|---|---|
| `always` | `fsync` après chaque commande | Aucune | Lente |
| `everysec` | `fsync` toutes les secondes, en tâche de fond | Environ 1 seconde | Rapide (défaut de Redis) |
| `no` | Le système décide | Jusqu'à ~30 secondes | La plus rapide |

Implémente les trois. Pour `everysec`, tu retrouves une tâche planifiée comme au cours 5. Peut-elle appeler `force` en même temps qu'une écriture a lieu ? Lis la Javadoc de `FileChannel` sur ce point.

Tu mesureras l'impact de chaque politique à l'étape 10 : un tableau « `always` vs `everysec` vs `no` » dans ton README montre que tu comprends le compromis durabilité / performance.

À lire : « Files are hard » (Dan Luu), sur tout ce qui peut mal tourner avec les fichiers.

## 5. Le rechargement au démarrage

Au démarrage, **avant d'accepter le moindre client** :
1. si le fichier existe, le lire commande par commande avec ton lecteur RESP ;
2. exécuter chaque commande… **sans la réécrire dans le journal** (sinon le fichier double à chaque redémarrage) ;
3. ouvrir le fichier en mode ajout pour la suite.

Grâce aux dates absolues, une clé dont l'expiration est passée pendant l'arrêt est rechargée puis immédiatement considérée comme expirée. Rien à faire de spécial.

## 6. Le fichier abîmé

Si le serveur plante **pendant** une écriture, la dernière commande du fichier peut être incomplète : `*3\r\n$3\r\nSET\r\n$1\r\na` et plus rien.

Le comportement de Redis :
- **fin de fichier tronquée** : charger tout ce qui est valide, **couper** le fichier juste après la dernière commande complète, prévenir dans les logs, démarrer ;
- **corruption au milieu** du fichier : refuser de démarrer et expliquer le problème. Mieux vaut un serveur arrêté qu'un serveur qui a silencieusement perdu des données.

Pour savoir où couper, ton lecteur doit savoir **combien d'octets il a consommés**. Prévois ce compteur.

## 7. Les tests

Utilise `@TempDir` de JUnit pour un dossier temporaire propre à chaque test.

- écrire quelques commandes, « arrêter », créer un nouveau serveur sur le même fichier : les données sont là ;
- les listes et les hashes survivent aussi ;
- les commandes en erreur et les lectures ne sont pas dans le journal ;
- avec la fausse horloge : `SET k v EX 10` à t, redémarrage à t + 5 s → `TTL` vaut 5 ; redémarrage à t + 20 s → la clé n'existe plus ;
- fichier tronqué (supprime les derniers octets à la main dans le test) : démarrage OK, données valides chargées, fichier coupé au bon endroit ;
- corruption au milieu : démarrage refusé avec un message clair ;
- 1 000 écritures concurrentes, redémarrage : l'état rechargé est identique à l'état d'avant.

---

## C'est fini quand…

- [ ] Après un redémarrage, toutes les données sont là, avec les bonnes expirations
- [ ] Le journal ne contient que des écritures réussies, dans l'ordre réel
- [ ] Les trois politiques `always`, `everysec` et `no` sont disponibles
- [ ] Un fichier tronqué est réparé ; un fichier corrompu au milieu bloque le démarrage
- [ ] Tu sais expliquer la différence entre « le programme plante » et « la machine s'éteint »

## Pièges

- **Rejouer en réécrivant** dans le journal (voir plus haut) : le fichier double à chaque redémarrage.
- **Accepter des clients avant la fin du rechargement** : ils verraient un état incomplet.
- **Ne pas fermer proprement le fichier** à l'arrêt : c'est l'objet du cours 8.
- **Journaliser la commande du client au lieu de son effet** pour les expirations (section 3).

## Pour aller plus loin

- **La réécriture de l'AOF** (`BGREWRITEAOF`) : après un million d'`INCR`, le journal contient un million de lignes pour une seule clé. La réécriture produit un nouveau fichier qui contient juste l'état actuel, puis remplace l'ancien de façon atomique (regarde `Files.move` avec `ATOMIC_MOVE`). Défi : continuer à servir les clients pendant la réécriture.
- **Un format RDB** maison : un instantané binaire compact.
- *Designing Data-Intensive Applications*, chapitre 3 : les journaux, les index et le stockage en général.
- Dans le code de Redis : `src/aof.c`, en particulier `feedAppendOnlyFile` et `catAppendOnlyGenericCommand`.
