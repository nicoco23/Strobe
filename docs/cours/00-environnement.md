# Cours 0 — L'environnement

[← Roadmap](../../ROADMAP.md) · [Cours suivant →](01-squelette-tcp.md)

## Objectif

Avoir un projet Java qui compile, se lance, se débogue et se teste dans VS Code, versionné sur GitHub, avec un `redis-cli` prêt pour discuter avec ton futur serveur.

---

## 1. Le JDK

Strobe utilise des fonctionnalités récentes de Java (threads virtuels, classes scellées, pattern matching). Prends la dernière version **LTS** (support long terme) : **Java 25**.

Installation conseillée : **Eclipse Temurin 25** (distribution gratuite et standard).
- soit depuis https://adoptium.net
- soit dans PowerShell : `winget install EclipseAdoptium.Temurin.25.JDK`

Vérifie dans un **nouveau** terminal :

```powershell
java -version
```

Tu dois voir `25`. Si une autre version s'affiche, c'est que la variable `JAVA_HOME` ou le `PATH` pointe encore vers un ancien JDK : corrige-les dans « Modifier les variables d'environnement système ».

> **Pourquoi 25 et pas 21 ?** Les deux sont LTS. Mais jusqu'à Java 23, un thread virtuel qui entrait dans un bloc `synchronized` restait « épinglé » à son thread système, ce qui pouvait bloquer tout le serveur sous forte charge. Java 24 a corrigé ça (JEP 491). Avec 25, tu n'as pas à t'en soucier.

## 2. VS Code

Extensions à installer (onglet Extensions, `Ctrl+Shift+X`) :

| Extension | Pour quoi |
|---|---|
| **Extension Pack for Java** (Microsoft) | Langage, autocomplétion, débogueur, lanceur de tests |
| **Gradle for Java** (Microsoft) | Panneau Gradle, lancer les tâches en un clic |
| **Markdown** (inclus de base) | Lire ces cours avec `Ctrl+Shift+V` |

Réglages utiles (`Ctrl+,`) :
- `editor.formatOnSave` : activé
- `java.configuration.updateBuildConfiguration` : `automatic` (VS Code relit `build.gradle.kts` quand tu le modifies)

Raccourcis à connaître :
- `Ctrl+Shift+P` : la palette de commandes (tout passe par là)
- `F5` : lancer en mode débogage ; `F9` : poser un point d'arrêt
- `Ctrl+ù` : terminal intégré
- `F2` : renommer un symbole partout ; `Ctrl+.` : corrections rapides
- l'icône de fiole dans la barre de gauche : le **Test Explorer**

## 3. Créer le projet Gradle

**Gradle** compile ton code, gère les dépendances (JUnit, Jedis pour les tests) et lance les tests. Le « wrapper » (`gradlew`) garantit que tout le monde utilise la même version de Gradle, toi comme la CI GitHub.

Deux façons de créer le projet dans `C:\dev\Strobe` :

**A. Depuis VS Code** : `Ctrl+Shift+P` → « Java: Create Java Project… » → **Gradle** → langage de script **Kotlin** → choisis le dossier.

**B. En ligne de commande** (si Gradle est installé, voir https://gradle.org/install/) :

```powershell
cd C:\dev\Strobe
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter --package io.github.nicoco23.strobe --project-name strobe
```

> **Le dossier contient déjà ces cours.** Si Gradle signale que le dossier n'est pas vide, confirme : il ajoute ses fichiers sans toucher à `ROADMAP.md` ni à `docs/`. Avec l'option A, l'assistant de VS Code crée en général un **sous-dossier** au nom du projet : dans ce cas, déplace son contenu dans `C:\dev\Strobe`, ou utilise plutôt l'option B.

Ensuite, regarde ce qui a été généré et **comprends chaque fichier** :
- `settings.gradle.kts` : le nom du projet et ses modules
- `app/build.gradle.kts` (ou `build.gradle.kts`) : les plugins, les dépendances, la version de Java
- `gradlew` / `gradlew.bat` et `gradle/wrapper/` : le wrapper — **à commiter**
- `src/main/java/...` : ton code ; `src/test/java/...` : tes tests

À vérifier ou ajuster dans le `build.gradle.kts` :
- la version de Java (bloc `java { toolchain { ... } }`) sur **25** ;
- la classe principale (bloc `application { mainClass = ... }`) ;
- **aucune dépendance** dans `implementation(...)` : le serveur n'utilisera que le JDK. C'est un argument fort pour le README (« zéro dépendance »). Les dépendances de test (`testImplementation`) sont autorisées.

Lance :

```powershell
.\gradlew.bat run      # lance l'application
.\gradlew.bat test     # lance les tests
.\gradlew.bat build    # compile + tests + jar
```

Le panneau **Gradle** de VS Code (icône d'éléphant) permet de faire la même chose en cliquant.

> **Organisation des packages** — un découpage qui fonctionne bien pour Strobe :
> `protocol` (lire et écrire le RESP), `command` (les commandes), `store` (les données en mémoire), `persistence` (le fichier AOF), et la classe du serveur à la racine. Ne crée les packages que quand tu en as besoin.

## 4. Git et GitHub

```powershell
git init
git add .
git commit -m "chore: projet Gradle initial"
```

Vérifie le `.gitignore` : il doit au minimum ignorer `.gradle/`, `build/`, et plus tard tes fichiers `*.aof`. Le dossier `.vscode/` : à toi de voir (certains le commitent pour partager les réglages de lancement).

Crée le repo `strobe` sur GitHub (public, sans README, puisque tu l'écriras toi-même), puis :

```powershell
git remote add origin https://github.com/nicoco23/strobe.git
git branch -M main
git push -u origin main
```

**Convention de commits** conseillée (elle rend l'historique lisible) : `feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `chore:`. Exemple : `feat(protocol): lecture des tableaux RESP`.

## 5. `redis-cli` sous Windows

Tu as besoin d'un client pour parler à ton serveur. Trois options :

| Option | Installation | Remarque |
|---|---|---|
| **WSL** (tu l'as déjà) | `sudo apt install redis-tools` | Voir la note réseau ci-dessous |
| **Memurai Developer** | https://www.memurai.com | Un Redis compatible pour Windows, avec `memurai-cli`. Te servira aussi de « vrai Redis » pour comparer à l'étape 10 |
| **Docker Desktop** | `docker run --rm -it redis redis-cli -h host.docker.internal -p 6380` | Rien à installer de plus si tu as Docker |

**Note réseau WSL** : Strobe tournera sous Windows (lancé depuis VS Code). Depuis WSL, `localhost` ne désigne pas forcément Windows. Deux solutions :
- activer le mode réseau « mirrored » : dans `C:\Users\<toi>\.wslconfig`, ajoute `[wsl2]` puis `networkingMode=mirrored`, et redémarre WSL (`wsl --shutdown`). Ensuite, `redis-cli -p 6380` fonctionne directement ;
- ou utiliser l'adresse IP de Windows vue depuis WSL (`ip route show default`) et faire écouter Strobe sur cette interface.

Pour tester que ton client fonctionne avant d'avoir un serveur, `redis-cli -p 6380 ping` doit afficher `Could not connect...` : c'est normal, et c'est l'étape 1.

## 6. Rappels Java utiles pour Strobe

Tu vas utiliser ces notions. Si l'une ne te dit rien, prends 20 minutes pour la découvrir avec un petit fichier d'essai (un `scratch/` ignoré par Git fait très bien l'affaire) :

| Notion | Où tu en auras besoin | À lire |
|---|---|---|
| `try`-with-resources | Fermer sockets et fichiers sans fuite | Tutoriel Oracle « The try-with-resources Statement » |
| `InputStream` / `OutputStream`, bufferisation | Lire et écrire sur le réseau | Tutoriel Oracle « Basic I/O » |
| `byte[]` vs `String`, charsets | Le protocole est binaire | Javadoc de `StandardCharsets` |
| `record` | Réponses, valeurs, configuration | JEP 395 |
| `sealed interface` + `switch` avec patterns | Les types de réponses et de valeurs | JEP 409, JEP 441 |
| Threads virtuels | Un thread par client | JEP 444 |
| `HashMap`, `ArrayDeque`, `LinkedHashMap` | Le stockage | Javadoc |
| JUnit 5 : `@Test`, assertions, `@TempDir` | Les tests | Guide utilisateur JUnit |

---

## C'est fini quand…

- [ ] `.\gradlew.bat build` passe sans erreur
- [ ] `F5` sur la classe principale lance le programme et s'arrête sur un point d'arrêt
- [ ] Le test généré par défaut apparaît dans le Test Explorer et passe
- [ ] Le projet est sur GitHub
- [ ] `redis-cli` est installé quelque part et tu sais le lancer

## Pièges

- **Deux JDK qui se battent** : VS Code peut utiliser un JDK différent de ton terminal. En cas de doute : `Ctrl+Shift+P` → « Java: Configure Java Runtime ».
- **`gradlew` sans `.\` dans PowerShell** : PowerShell n'exécute pas les fichiers du dossier courant sans le préfixe `.\`.
- **Projet non reconnu par VS Code** (pas d'autocomplétion) : `Ctrl+Shift+P` → « Java: Clean Java Language Server Workspace ».
