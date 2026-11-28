# Cours 10 — Benchmark et vitrine

[← Cours précédent](09-tests-et-ci.md) · [Roadmap](../../ROADMAP.md)

## Objectif

Mesurer honnêtement les performances de Strobe face au vrai Redis, en améliorer au moins une **preuve à l'appui**, puis présenter le projet pour qu'en 30 secondes, un visiteur comprenne ce que tu as construit et ce que tu sais faire.

---

## 1. `redis-benchmark`

`redis-benchmark` est l'outil officiel de mesure de Redis. Il est installé avec `redis-tools` dans WSL, et présent dans l'image Docker `redis`. Il fonctionne avec n'importe quel serveur qui parle le protocole… donc avec Strobe.

Lis sa documentation (https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/), puis commence simple :

```bash
redis-benchmark -p 6380 -t set,get -n 100000 -c 50 -q
```

| Option | Sens |
|---|---|
| `-t set,get` | Les commandes testées |
| `-n 100000` | Nombre total de requêtes |
| `-c 50` | Nombre de clients simultanés |
| `-P 16` | Pipelining : 16 commandes envoyées d'un coup |
| `-q` | Affichage résumé (requêtes par seconde) |

## 2. Une comparaison honnête

Pour comparer avec le vrai Redis, lance-le sur le port 6379 (`sudo apt install redis-server` dans WSL, ou `docker run -p 6379:6379 redis`) et applique les mêmes mesures. Pour que la comparaison ait un sens :
- **même environnement** pour les deux serveurs : s'ils ne sont pas tous les deux sous Windows ou tous les deux sous WSL, tu mesures aussi la traversée réseau entre les deux mondes ;
- **chauffe la JVM** : Java compile le code « chaud » à la volée (JIT). Les premières secondes sont plus lentes : fais un premier passage que tu ne comptes pas ;
- **plusieurs passages**, et garde la médiane ;
- **note la machine** (processeur, RAM, OS) dans le README ;
- teste **avec et sans pipelining** (`-P 1` et `-P 16`) : les résultats racontent des choses différentes.

**Sois honnête dans le README.** Strobe sera probablement plus lent que Redis, qui a quinze ans d'optimisation en C. Ce n'est pas un problème : ce qu'on regarde, c'est que tu sais **mesurer**, **expliquer** les écarts et **améliorer**. Un « Strobe atteint 70 % des performances de Redis sur GET, voici pourquoi les 30 % restants » est bien plus impressionnant qu'un chiffre gonflé.

## 3. Trouver ce qui ralentit : le profilage

Ne devine pas : mesure. Java fournit un enregistreur intégré, **Java Flight Recorder** :

```powershell
java -XX:StartFlightRecording=duration=60s,filename=strobe.jfr -jar build\libs\strobe.jar
```

Lance un benchmark pendant l'enregistrement, puis ouvre `strobe.jfr` avec **JDK Mission Control** (téléchargeable gratuitement). Regarde :
- les **méthodes les plus chaudes** (où passe le temps processeur) ;
- les **allocations** (beaucoup d'objets créés par commande = travail pour le ramasse-miettes) ;
- la **contention** sur ton verrou.

Pistes classiques à vérifier pour Strobe :
- vides-tu le tampon de sortie après **chaque** réponse, ou seulement quand il n'y a plus rien à lire (cours 2) ?
- tes flux sont-ils bien bufferisés, avec une taille raisonnable ?
- convertis-tu des `byte[]` en `String` (et inversement) plus que nécessaire ?
- la politique `appendfsync` : compare `always`, `everysec` et `no` (cours 7) ;
- le modèle de concurrence : compare le verrou global et le thread d'exécution unique (cours 3).

**Règle d'or : une optimisation = une mesure avant, une mesure après.** Garde les chiffres pour le README.

## 4. Le README

C'est la page la plus importante du projet. Une structure qui fonctionne :

1. **Titre, une phrase d'accroche, les badges** (CI, version de Java, licence).
2. **Le GIF de démo** : `redis-cli` qui dialogue avec Strobe.
3. **Ce que fait Strobe** : 5 à 8 points (protocole RESP2, threads virtuels, expiration active, AOF avec trois politiques, zéro dépendance…).
4. **Démarrage rapide** : 3 commandes pour compiler, lancer et se connecter.
5. **Architecture** : un schéma du chemin d'une commande (socket → lecteur RESP → table des commandes → stockage → AOF → écrivain RESP). GitHub affiche les schémas **Mermaid** directement dans le Markdown, et VS Code aussi avec une extension d'aperçu Mermaid.
6. **Choix techniques** : reprends ton `docs/decisions.md`. Concurrence, clés `byte[]`, structure des listes, expiration probabiliste, réécriture des expirations en absolu… C'est la section qui montre que tu **réfléchis**, pas seulement que tu codes.
7. **Benchmarks** : le tableau, la méthode, la machine, et l'optimisation mesurée.
8. **Commandes prises en charge** : un tableau par famille.
9. **Limites** : ce qui n'est pas fait (RESP3, `SCAN`, transactions, réplication…). L'honnêteté rassure.
10. **Ce que j'ai appris** : quelques lignes personnelles. Les recruteurs adorent.
11. **Licence** (MIT, par exemple : ajoute un fichier `LICENSE`).

## 5. Le GIF de démo

Court (10-15 secondes), lisible (grande police, fenêtre étroite), et qui raconte une histoire :
1. le démarrage de Strobe, avec son logo ;
2. dans `redis-cli` : `SET`, `GET`, `INCR`, `LPUSH` / `LRANGE`, un `SET ... EX 3`, puis un `GET` qui ne renvoie plus rien quelques secondes plus tard ;
3. éventuellement un redémarrage qui montre que les données sont toujours là.

Outils : **ScreenToGif** sous Windows (gratuit, simple), ou **asciinema** dans WSL pour un enregistrement de terminal, converti ensuite en GIF.

## 6. Publier

- **Une release** : un tag `v0.1.0` (`git tag v0.1.0` puis `git push --tags`), puis une « Release » sur GitHub avec un court changelog et le `strobe.jar` en pièce jointe. Plus tard, tu pourras faire construire et joindre le jar automatiquement par la CI.
- **Les topics GitHub** (roue crantée à côté de « About ») : `java`, `redis`, `key-value-store`, `resp`, `virtual-threads`, `in-memory-database`.
- **La description du repo** : la phrase d'accroche du README.
- **Ton profil** : dans `C:\dev\Portefollio-github\scripts\sections.py`, ajoute une entrée `{"repo": "strobe", "desc": "..."}` à la liste `PROJECTS`. La carte apparaîtra au prochain passage de l'Action.

---

## C'est fini quand…

- [ ] Le tableau de benchmark Strobe / Redis est dans le README, avec la méthode et la machine
- [ ] Au moins une optimisation est documentée avec ses chiffres avant / après
- [ ] Le README suit la structure ci-dessus, avec le GIF et le schéma
- [ ] La release `v0.1.0` est publiée, avec les topics
- [ ] La carte Strobe s'affiche sur ton profil GitHub

## Pièges

- **Comparer des serveurs dans des environnements différents** (Windows contre WSL) : la comparaison ne veut plus rien dire.
- **Mesurer une JVM froide** : premiers chiffres trop pessimistes.
- **Optimiser sans mesurer** : on optimise souvent le mauvais endroit.
- **Un README qui énumère des fonctionnalités sans expliquer les choix** : c'est la réflexion qui fait la différence.

## Et ensuite ?

- **Strobe v0.2** : reprends les sections « Pour aller plus loin » des cours (`SCAN`, `MULTI`/`EXEC`, pub/sub, réécriture de l'AOF, ensembles…).
- **Cue** : l'API Spring Boot. Ton premier objectif sera de la faire parler à Strobe via Spring Data Redis : si le cours 9 est passé avec Lettuce, tu es prêt.

Bravo, tu as écrit une base de données. 🎉
