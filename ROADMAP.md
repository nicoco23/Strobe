# Strobe — roadmap

> Un serveur clé-valeur compatible avec Redis, écrit en Java pur, **par toi**.
> Cette roadmap te guide étape par étape. Chaque étape a son cours dans [`docs/cours/`](docs/cours/) :
> les notions à comprendre, ce qu'il faut construire, les tests à écrire, les pièges et des ressources.
> Aucun cours ne contient la solution : à toi de coder.

Ouvre ce fichier dans VS Code avec **Ctrl+Shift+V** pour l'aperçu Markdown, et coche les cases au fur et à mesure.

---

## Comment utiliser cette roadmap

- **Une étape = un résultat testable.** Ne passe à la suivante que quand les critères « C'est fini quand… » du cours sont remplis.
- **Une étape = au moins un commit**, idéalement une petite branche fusionnée dans `main`. Ton historique Git racontera ta progression, et ça se voit sur GitHub.
- **Teste avant d'avancer.** Les tests écrits à l'étape 2 te sauveront aux étapes 4 à 7.
- **Note tes choix** dans un fichier `docs/decisions.md` (« j'ai choisi X plutôt que Y parce que… »). C'est la matière première de ton README, et ce qu'un recruteur lira avec le plus d'intérêt.
- **Bloqué plus de 30 minutes ?** Relis la section « Pièges » du cours, puis la page de la commande sur redis.io, puis demande de l'aide (en expliquant ce que tu as essayé).

Durées indicatives pour quelqu'un qui code quelques soirs par semaine. Va à ton rythme.

---

## Vue d'ensemble

| # | Étape | Résultat visible | Durée indicative |
|:-:|---|---|---|
| 0 | [Environnement](docs/cours/00-environnement.md) | Projet Gradle qui compile et se lance dans VS Code | 1 soirée |
| 1 | [Le squelette TCP](docs/cours/01-squelette-tcp.md) | `redis-cli ping` → `PONG` | 1 soirée |
| 2 | [Le protocole RESP](docs/cours/02-protocole-resp.md) | Tu lis vraiment les commandes, tests unitaires verts | 2-3 soirées |
| 3 | [Plusieurs clients en même temps](docs/cours/03-concurrence.md) | 50 clients en parallèle, aucun calcul faux | 2 soirées |
| 4 | [Les commandes de base](docs/cours/04-commandes-de-base.md) | `SET`, `GET`, `DEL`, `INCR`… depuis `redis-cli` | 3 soirées |
| 5 | [L'expiration](docs/cours/05-expiration.md) | `SET k v EX 10`, `TTL`, clés qui disparaissent seules | 2-3 soirées |
| 6 | [Listes, hashes et types](docs/cours/06-types.md) | `LPUSH`, `LRANGE`, `HSET`, `KEYS user:*`… | 3 soirées |
| 7 | [La persistance (AOF)](docs/cours/07-persistance.md) | Tu redémarres, les données sont toujours là | 3 soirées |
| 8 | [Finitions du serveur](docs/cours/08-finitions-serveur.md) | Options en ligne de commande, arrêt propre, robustesse | 1-2 soirées |
| 9 | [Tests d'intégration et CI](docs/cours/09-tests-et-ci.md) | Un vrai client Redis dans les tests, badge CI vert | 2 soirées |
| 10 | [Benchmark et vitrine](docs/cours/10-benchmark-et-vitrine.md) | Comparaison avec Redis, README, GIF, release v0.1.0 | 2-3 soirées |

Total : environ 5 à 7 semaines à un rythme tranquille.

---

## Checklist

### Étape 0 — Environnement
- [ ] JDK 25 installé, `java -version` OK dans le terminal de VS Code
- [ ] Extensions VS Code installées (Extension Pack for Java, Gradle for Java)
- [ ] Projet Gradle créé, `./gradlew run` affiche quelque chose
- [ ] Dépôt Git initialisé, premier commit, repo `strobe` créé sur GitHub
- [ ] `redis-cli` disponible (WSL, Memurai ou Docker)

### Étape 1 — Squelette TCP
- [ ] Le serveur écoute sur le port 6380
- [ ] `redis-cli -p 6380 ping` répond `PONG`
- [ ] Le serveur survit à la déconnexion d'un client

### Étape 2 — Protocole RESP
- [ ] Lecture d'une commande au format RESP (tableau de chaînes)
- [ ] Lecture du format « inline » (`PING` tapé dans `nc`/telnet)
- [ ] Écriture des 5 types de réponse
- [ ] Erreur de protocole → message d'erreur puis fermeture de la connexion
- [ ] Pipelining : plusieurs commandes reçues d'un coup, toutes traitées
- [ ] Tests unitaires du lecteur et de l'écrivain

### Étape 3 — Concurrence
- [ ] Un thread virtuel par connexion
- [ ] Expérience de la course aux données faite et comprise
- [ ] Choix du modèle de concurrence documenté dans `docs/decisions.md`
- [ ] Point d'exécution unique pour toutes les commandes

### Étape 4 — Commandes de base
- [ ] Table des commandes (nom → traitement), noms insensibles à la casse
- [ ] Vérification du nombre d'arguments avec les messages d'erreur de Redis
- [ ] `PING`, `ECHO`, `GET`, `SET`, `DEL`, `EXISTS`
- [ ] `INCR`, `DECR`, `INCRBY`, `DECRBY` (avec gestion du dépassement)
- [ ] `MGET`, `MSET`
- [ ] Compatibilité clients : `COMMAND`, `CLIENT`, `SELECT`, `INFO`
- [ ] Clés « binary-safe »
- [ ] Test de concurrence : N threads × M `INCR` = exactement N × M

### Étape 5 — Expiration
- [ ] Horloge injectable (testable sans attendre)
- [ ] `EXPIRE`, `PEXPIRE`, `PEXPIREAT`, `TTL`, `PTTL`, `PERSIST`
- [ ] `SET` avec `EX`, `PX`, `NX`, `XX`, `KEEPTTL`
- [ ] Expiration paresseuse (à la lecture)
- [ ] Expiration active (échantillonnage aléatoire en tâche de fond)

### Étape 6 — Types
- [ ] Modèle de valeurs avec `sealed interface` + `record`
- [ ] Erreur `WRONGTYPE`
- [ ] Listes : `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LLEN`
- [ ] Hashes : `HSET`, `HGET`, `HDEL`, `HGETALL`, `HLEN`, `HEXISTS`
- [ ] `TYPE`, `KEYS` (avec motifs glob), `DBSIZE`, `FLUSHALL`

### Étape 7 — Persistance
- [ ] Journal des commandes d'écriture (AOF)
- [ ] Trois politiques de synchronisation disque : `always`, `everysec`, `no`
- [ ] Les expirations relatives sont réécrites en absolu
- [ ] Rechargement au démarrage
- [ ] Fichier tronqué : récupération propre

### Étape 8 — Finitions
- [ ] Options en ligne de commande (`--port`, `--bind`, `--appendonly`…)
- [ ] Arrêt propre (Ctrl+C) : fichier AOF bien fermé
- [ ] Logs lisibles
- [ ] Limites de taille contre les clients malveillants
- [ ] `QUIT`

### Étape 9 — Tests et CI
- [ ] Tests d'intégration avec Jedis sur un port aléatoire
- [ ] Tests visibles et lançables dans le Test Explorer de VS Code
- [ ] Workflow GitHub Actions : build + tests à chaque push
- [ ] Badge CI dans le README

### Étape 10 — Benchmark et vitrine
- [ ] `redis-benchmark` sur Strobe et sur un vrai Redis, résultats dans le README
- [ ] Au moins une optimisation mesurée (avant / après)
- [ ] README complet (accroche, GIF, architecture, choix, benchmark, limites)
- [ ] GIF de démo avec `redis-cli`
- [ ] Release `v0.1.0` + topics GitHub
- [ ] Carte Strobe ajoutée à ton profil GitHub

---

## Et après ?

- **Strobe v0.2** : `SCAN`, `MULTI`/`EXEC`, pub/sub, réécriture de l'AOF, ensembles (`SADD`…). Les idées sont listées à la fin de chaque cours.
- **Cue** : l'API Spring Boot qui utilisera Strobe comme cache. Quand Strobe tourne avec un vrai client, tu as tout ce qu'il faut pour la brancher.

---

## Ressources générales

- **Redis** — la référence des commandes : https://redis.io/docs/latest/commands/ (chaque page détaille les cas limites et les valeurs de retour exactes)
- **Spécification du protocole RESP** : https://redis.io/docs/latest/develop/reference/protocol-spec/
- **Code source de Redis** (en C, très lisible) : https://github.com/redis/redis — en particulier `src/t_string.c`, `src/expire.c`, `src/aof.c`
- **JEP (les fiches officielles des nouveautés Java)** : threads virtuels (JEP 444), records (JEP 395), classes scellées (JEP 409), pattern matching dans `switch` (JEP 441) — sur https://openjdk.org/jeps/
- **Livre** : *Java Concurrency in Practice* (Goetz) — la référence sur la concurrence, toujours d'actualité
- **Livre** : *Designing Data-Intensive Applications* (Kleppmann), chapitre 3 — les journaux et le stockage, pour l'étape 7
- **Entraînement guidé** : le défi « Build your own Redis » de CodeCrafters suit à peu près ce découpage, avec des tests automatiques
