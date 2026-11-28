# Cours 8 — Les finitions du serveur

[← Cours précédent](07-persistance.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](09-tests-et-ci.md)

## Objectif

Passer d'un programme qui marche sur ta machine à un **serveur qu'on peut lancer, configurer et arrêter proprement** : options en ligne de commande, journal lisible, arrêt sans perte de données, résistance aux mauvais clients. Ce sont les détails qui distinguent un projet d'étudiant d'un outil sérieux.

---

## 1. Un vrai exécutable

Objectif : pouvoir lancer Strobe sans VS Code, avec

```powershell
java -jar build\libs\strobe.jar --port 6380
```

Pour ça, le jar doit indiquer sa classe principale dans son **manifeste**. Regarde comment configurer la tâche `jar` de Gradle (attribut `Main-Class`). Puisque Strobe n'a aucune dépendance, un jar simple suffit : pas besoin de « fat jar ».

Ajoute aussi l'attribut `Implementation-Version` avec la version du projet : ton code peut la relire avec `getClass().getPackage().getImplementationVersion()` pour l'afficher au démarrage et dans `INFO`.

## 2. Les options en ligne de commande

Les options utiles, inspirées de Redis :

| Option | Défaut | Rôle |
|---|---|---|
| `--port` | `6380` | Port d'écoute |
| `--bind` | `127.0.0.1` | Adresse d'écoute |
| `--appendonly` | `no` | Active le journal AOF |
| `--appendfilename` | `strobe.aof` | Fichier du journal |
| `--appendfsync` | `everysec` | `always`, `everysec` ou `no` |
| `--help` | | Affiche l'aide et quitte |

Écris l'analyseur toi-même (sans bibliothèque, pour rester « zéro dépendance ») et regroupe le résultat dans un `record` de configuration. Règles d'un bon outil en ligne de commande :
- une option inconnue ou une valeur invalide (`--port abc`, `--port 99999`) → message clair, l'aide, et un **code de sortie non nul** ;
- les valeurs par défaut sont visibles dans `--help` ;
- la configuration est **validée au démarrage**, pas découverte au premier client.

Teste l'analyseur unitairement : c'est rapide et ça évite des surprises.

**Pour aller plus loin** : un fichier de configuration `strobe.conf` au format de `redis.conf` (une option par ligne).

## 3. Des logs lisibles

Au démarrage, affiche l'essentiel : la version, le port, l'état de l'AOF, le nombre de clés rechargées, le temps de démarrage, et une ligne « prêt à accepter des connexions ». Un petit logo ASCII rend très bien dans un GIF de démo.

Ensuite, journalise ce qui est utile pour comprendre un problème : connexions et déconnexions (en mode détaillé), erreurs de protocole, réparation de l'AOF, erreurs d'entrée-sortie.

Options possibles : `java.util.logging` (inclus dans le JDK, mais un format par défaut peu lisible, à personnaliser), `System.Logger`, ou une petite classe maison. Garde une ligne par événement, avec l'heure et le niveau.

> **Ne journalise pas toutes les commandes et leurs valeurs** en fonctionnement normal : c'est lent, et les valeurs peuvent contenir des données personnelles (sessions, e-mails…). Réserve ça à un mode débogage explicite.

## 4. L'arrêt propre

Quand tu fais Ctrl+C, la JVM s'arrête… mais ton fichier AOF a peut-être des données encore en mémoire, et des clients sont au milieu d'une commande. Utilise un **shutdown hook** (`Runtime.getRuntime().addShutdownHook(...)`), et réfléchis à l'**ordre** des opérations :
1. arrêter d'accepter de nouveaux clients ;
2. arrêter les tâches de fond (expiration, `fsync`) ;
3. fermer les connexions existantes ;
4. forcer l'écriture du journal sur le disque puis le fermer.

Pourquoi le journal en dernier ? Que se passerait-il dans l'ordre inverse ?

Teste l'arrêt depuis un vrai terminal, avec `java -jar` puis Ctrl+C. Le bouton « Stop » de VS Code peut tuer le processus brutalement, sans exécuter le hook.

Rends aussi le serveur **fermable depuis le code** (une méthode de fermeture, idéalement via `AutoCloseable`) : tes tests d'intégration du cours 9 démarreront et arrêteront des dizaines de serveurs.

## 5. Résister aux mauvais clients

Fais le tour de ce qui peut mal se passer, et assure-toi que **seul le client fautif** en subit les conséquences :

| Situation | Comportement attendu |
|---|---|
| Données invalides | Erreur de protocole, connexion fermée (cours 2) |
| Tailles absurdes annoncées | Rejet avant allocation (cours 2) |
| Client qui se déconnecte au milieu d'une commande | Nettoyage silencieux, pas de trace d'erreur effrayante |
| Exception inattendue dans une commande | Réponse `ERR`, le client peut continuer |
| Client qui ne lit jamais ses réponses | Il ne bloque que lui-même, pas le verrou d'exécution (cours 3) |

Ajoute `QUIT` : répondre `OK`, puis fermer la connexion. C'est une commande à part : elle agit sur la connexion, pas sur les données.

**Pour aller plus loin** :
- un délai d'inactivité (`Socket.setSoTimeout`) pour fermer les connexions abandonnées ;
- un nombre maximal de clients simultanés ;
- `AUTH` et une option `--requirepass` : le minimum de sécurité si tu écoutes sur autre chose que `127.0.0.1`.

---

## C'est fini quand…

- [ ] `java -jar build\libs\strobe.jar --help` affiche une aide claire
- [ ] Une option invalide donne un message utile et un code de sortie non nul
- [ ] Le démarrage affiche la version, le port, l'état de l'AOF et « prêt »
- [ ] Ctrl+C ferme proprement : aucune donnée confirmée au client n'est perdue
- [ ] Aucun comportement de client ne peut faire tomber le serveur
- [ ] `QUIT` fonctionne

## Pièges

- **Appeler `System.exit` dans un shutdown hook** : interblocage garanti.
- **Un hook qui prend trop de temps** : le système peut tuer le processus avant la fin. Garde l'arrêt rapide.
- **Des tâches de fond qui empêchent la JVM de s'arrêter** : regarde la notion de thread « daemon ».
- **Analyser les options à la main sans tests** : c'est le genre de code qui casse au premier cas imprévu.
