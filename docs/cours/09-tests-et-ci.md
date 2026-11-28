# Cours 9 — Tests d'intégration et intégration continue

[← Cours précédent](08-finitions-serveur.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](10-benchmark-et-vitrine.md)

## Objectif

Prouver que Strobe fonctionne avec **un vrai client Redis**, pas seulement avec tes propres tests, et faire vérifier tout ça **automatiquement par GitHub** à chaque push. Le badge vert en haut du README, c'est la première chose que regarde un recruteur technique.

---

## 1. Les deux étages de tests

| | Tests unitaires (déjà écrits) | Tests d'intégration (ce cours) |
|---|---|---|
| Ce qu'ils testent | Une pièce isolée : lecteur RESP, moteur de motifs, une commande | Le serveur complet, à travers le réseau |
| Vitesse | Millisecondes | Plus lents |
| Quand ils échouent | Ils disent précisément **où** | Ils disent que **quelque chose** cloche |
| Combien | Beaucoup | Quelques scénarios clés |

Les deux sont nécessaires : les tests unitaires trouvent les bugs, les tests d'intégration prouvent que l'ensemble tient debout.

## 2. Un vrai client : Jedis

**Jedis** est un client Redis Java très répandu. Si Jedis arrive à utiliser Strobe, une grande partie de l'écosystème aussi. Ajoute-le **uniquement en dépendance de test** :
- dans `build.gradle.kts`, une ligne `testImplementation(...)` vers `redis.clients:jedis` (version stable actuelle : 8.1.0) ;
- le code principal reste sans aucune dépendance.

Profites-en pour vérifier ta version de JUnit : la version stable actuelle est la 6.1.3 (JUnit 5 fonctionne très bien aussi).

À lire : le README de Jedis sur GitHub (https://github.com/redis/jedis), section « Getting started ».

## 3. Mettre en place les tests

**Démarrer un vrai serveur dans le test.** C'est là que les choix des cours précédents paient :
- le serveur écoute sur le **port 0** : le système choisit un port libre, et les tests ne dépendent pas de ce qui tourne sur ta machine ;
- le serveur expose le port obtenu ;
- le serveur se ferme proprement depuis le code (cours 8).

Regarde `@BeforeEach` / `@AfterEach` (ou `@BeforeAll` / `@AfterAll`) de JUnit. Chaque test a-t-il besoin de son propre serveur, ou un serveur partagé suffit-il avec un `FLUSHALL` entre les tests ? Pèse vitesse contre isolation.

**Scénarios à couvrir** :
- les commandes de chaque famille (chaînes, clés, listes, hashes) passent par Jedis ;
- des valeurs **binaires** (Jedis accepte des `byte[]`) ;
- le **pipelining** (regarde la classe `Pipeline` de Jedis) : 1 000 commandes envoyées d'un coup, 1 000 bonnes réponses ;
- le **test de concurrence** pour de vrai : 50 threads, chacun avec **sa propre connexion**, font 1 000 `INCR` → exactement 50 000 ;
- une **erreur** côté serveur (`WRONGTYPE`) remonte bien en exception côté Jedis ;
- la **persistance** de bout en bout : écrire, arrêter le serveur, en relancer un sur le même fichier, relire.

> **Attention aux connexions partagées** : une connexion Jedis simple n'est pas faite pour être utilisée par plusieurs threads en même temps. Pour le test de concurrence, une connexion par thread, ou un pool.

## 4. VS Code et les tests

- Au-dessus de chaque test, les liens **Run Test | Debug Test** : lance un seul test, ou débogue-le avec des points d'arrêt **dans le serveur** (le serveur tourne dans la même JVM que le test, c'est très pratique).
- Le **Test Explorer** (icône de fiole) : tous les tests, leur état, relance des tests échoués.
- Les échecs s'affichent directement dans le code, avec la valeur attendue et la valeur obtenue.

**La couverture de code** (quelles lignes sont exécutées par les tests) : ajoute le plugin `jacoco` de Gradle, puis lance `.\gradlew.bat test jacocoTestReport` et ouvre le rapport HTML dans `build/reports/jacoco/`. Utilise-la pour **trouver les cas oubliés**, pas pour viser un chiffre : 80 % de couverture avec de bons tests vaut mieux que 100 % de tests qui ne vérifient rien.

## 5. Des tests fiables

Un test qui échoue « de temps en temps » est pire que pas de test : on finit par l'ignorer. Les causes classiques :
- des `Thread.sleep` pour « attendre que ça se fasse » : utilise la fausse horloge (cours 5), ou attends une condition précise avec une limite de temps ;
- un port fixe déjà occupé : port 0 ;
- un état partagé entre tests (fichier AOF commun, données non effacées) : `@TempDir` et `FLUSHALL` ;
- un ordre d'exécution supposé : chaque test doit pouvoir tourner seul.

Lance toute ta suite 10 fois de suite. Si un test échoue une seule fois, cherche pourquoi.

## 6. L'intégration continue avec GitHub Actions

À chaque push, GitHub peut compiler le projet et lancer tous les tests sur une machine neuve. Si quelque chose casse, tu le sais tout de suite, et ton README affiche un badge rouge au lieu de vert.

Crée un fichier `.github/workflows/ci.yml`. Les étapes du travail (*job*) :
1. récupérer le code (action `actions/checkout`) ;
2. installer Java 25 (action `actions/setup-java`, distribution `temurin`) ;
3. préparer Gradle avec cache (action `gradle/actions/setup-gradle`) ;
4. lancer `./gradlew build` ;
5. en cas d'échec, publier les rapports de tests (`build/reports/tests/`) comme artefact (action `actions/upload-artifact`), pour pouvoir lire les erreurs.

Déclenche-le sur `push` et sur `pull_request`.

À lire : le guide officiel « Building and testing Java with Gradle » dans la documentation de GitHub Actions (https://docs.github.com/actions), et le README de `gradle/actions`.

**Le badge** : une fois le workflow passé au vert, ajoute en haut de ton README l'image `https://github.com/nicoco23/strobe/actions/workflows/ci.yml/badge.svg`, avec un lien vers l'onglet Actions.

> **Le piège Windows n° 1** : sous Windows, Git peut commiter `gradlew` sans le droit d'exécution. Sur la machine Linux de GitHub, la CI échoue alors avec `Permission denied`. La correction, à faire une fois : `git update-index --chmod=+x gradlew`, puis commit.

---

## C'est fini quand…

- [ ] Jedis réussit tous les scénarios, y compris le pipelining et les valeurs binaires
- [ ] Le test « 50 connexions × 1 000 `INCR` » passe à travers le réseau
- [ ] La persistance est testée de bout en bout
- [ ] La suite passe 10 fois de suite sans un seul échec
- [ ] La CI est verte sur GitHub et le badge est dans le README

## Pièges

- **Oublier de fermer le serveur** après un test : les tests suivants échouent de façon mystérieuse.
- **Partager une connexion Jedis entre threads** (voir plus haut).
- **`gradlew` non exécutable sur la CI** (voir plus haut).
- **La CI utilise une autre version de Java** que toi : précise bien 25 dans le workflow.

## Pour aller plus loin

- Tester aussi avec **Lettuce**, le client utilisé par Spring : c'est celui qu'utilisera Cue. S'il fonctionne maintenant, la suite sera facile.
- **Dependabot** pour être prévenu des mises à jour de Jedis, JUnit et des actions GitHub.
- Une étape de **qualité** dans la CI (Checkstyle, SpotBugs ou Error Prone).
