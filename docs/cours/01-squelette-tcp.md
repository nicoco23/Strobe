# Cours 1 — Le squelette TCP

[← Cours précédent](00-environnement.md) · [Roadmap](../../ROADMAP.md) · [Cours suivant →](02-protocole-resp.md)

## Objectif

Un programme qui écoute sur le port 6380 et répond `PONG` quand `redis-cli` lui envoie `PING`. C'est volontairement minimal : le but est de comprendre ce qui circule sur le réseau avant d'écrire un vrai lecteur de protocole.

---

## 1. Comment fonctionne un serveur TCP

Un client et un serveur échangent un **flux d'octets** dans les deux sens. TCP garantit que les octets arrivent, dans l'ordre, sans trou. En revanche, **TCP ne connaît pas la notion de « message »** : si le client envoie 100 octets, tu peux les recevoir en une fois, en dix morceaux, ou collés aux 100 octets suivants. C'est au protocole (ici RESP, au cours 2) de dire où commence et où finit une commande. Garde ça en tête : c'est la source de la moitié des bugs réseau.

Côté serveur, en Java, le cycle de vie est :

1. **Ouvrir** une `ServerSocket` liée à une adresse et un port (*bind*) ;
2. **Attendre** un client avec `accept()`, qui bloque jusqu'à une connexion et renvoie une `Socket` ;
3. **Lire** dans `socket.getInputStream()` et **écrire** dans `socket.getOutputStream()` ;
4. **Fermer** la socket quand le client part : `read()` renvoie alors `-1` ;
5. **Recommencer** à l'étape 2 pour le client suivant.

Ces appels sont **bloquants** : le thread attend. C'est simple à raisonner, et avec les threads virtuels (cours 3), c'est aussi performant.

À lire : la Javadoc de `java.net.ServerSocket` et `java.net.Socket`, et le tutoriel Oracle « All About Sockets ».

## 2. Ce que `redis-cli` envoie vraiment

Quand tu tapes `redis-cli -p 6380 ping`, le client envoie exactement ces 14 octets :

```
*1\r\n$4\r\nPING\r\n
```

Et il attend en retour :

```
+PONG\r\n
```

(`\r\n` = les deux caractères « retour chariot » et « saut de ligne ».) Tu décoderas ce format au cours 2. Pour l'instant, retiens que c'est du texte lisible, terminé par des `\r\n`.

## 3. Ce que tu construis

**a. Le point d'entrée.** Ta classe principale crée le serveur et le lance. Garde-la très courte : c'est la classe du serveur qui fait le travail. Ça te permettra de démarrer un serveur depuis tes tests au cours 9.

**b. La boucle d'acceptation.** Accepte les clients un par un, en boucle infinie.

**c. Le traitement d'un client.** Pour cette étape seulement, une version volontairement naïve : à chaque fois que tu reçois des octets, réponds `+PONG\r\n`. C'est faux en général (un morceau reçu ≠ une commande), mais ça suffit pour valider la chaîne de bout en bout. Tu le remplaceras au cours 2.

**d. Un outil pour voir les octets.** Écris une petite méthode utilitaire qui affiche des octets en rendant les caractères invisibles lisibles (`\r` → `\\r`, `\n` → `\\n`). Affiche tout ce que tu reçois. Tu vas t'en servir pendant tout le projet pour comprendre ce que les clients envoient.

**Choix à faire dès maintenant :**
- **Le port : 6380**, pour ne pas entrer en conflit avec un vrai Redis (6379) que tu lanceras peut-être à côté pour comparer.
- **L'adresse : `127.0.0.1`**, pas `0.0.0.0`. Un serveur Redis sans mot de passe exposé sur le réseau, c'est une faille classique (des milliers d'instances Redis ont été piratées comme ça). Par défaut, n'écoute que sur ta machine.

## 4. Expérimente

Une fois le serveur lancé (depuis VS Code avec `F5`) :

1. `redis-cli -p 6380 ping` → `PONG`. Regarde dans ta console ce que tu as reçu.
2. Lance `redis-cli -p 6380` en mode interactif, puis tape `SET a 1`. Que reçois-tu ? Compare avec `PING`. Que remarques-tu sur la structure ?
3. Avec `nc` (dans WSL : `nc localhost 6380`), tape `PING` puis Entrée. Que reçoit le serveur cette fois ? C'est le format « inline », tu le gèreras aussi au cours 2.
4. Ouvre **deux** `redis-cli` en même temps. Le second répond-il ? Pourquoi ? (Réponse au cours 3.)
5. Ferme brutalement un client (Ctrl+C). Ton serveur survit-il ? Accepte-t-il le client suivant ?

Note tes observations : elles te serviront pour le cours 2.

## 5. Ton premier test (facultatif mais conseillé)

Un test JUnit qui démarre le serveur dans un thread, ouvre une `java.net.Socket` vers lui, envoie les octets de `PING` et vérifie la réponse. Astuce : si le serveur peut écouter sur le **port 0**, le système choisit un port libre, et le test ne dépend pas de l'état de ta machine. Il faut alors que le serveur expose le port réellement obtenu.

---

## C'est fini quand…

- [ ] `redis-cli -p 6380 ping` affiche `PONG`
- [ ] Ta console montre les octets reçus de façon lisible
- [ ] Le serveur survit à la déconnexion brutale d'un client et accepte le suivant
- [ ] Tu sais expliquer pourquoi le second client simultané reste bloqué

## Pièges

- **Oublier de vider le tampon** : si tu écris via un flux bufferisé, rien ne part tant que tu n'as pas appelé `flush()`. Symptôme : `redis-cli` attend indéfiniment.
- **`BindException: Address already in use`** : un ancien serveur tourne encore (souvent un lancement VS Code oublié). Arrête-le, ou change de port.
- **Le pare-feu Windows** peut demander une autorisation au premier lancement. Avec `127.0.0.1`, tu peux refuser l'accès réseau public.
- **`read()` qui renvoie `-1`** veut dire « le client a fermé ». Ce n'est pas une erreur : ferme la socket et passe au suivant.
- **Exceptions qui tuent la boucle** : une erreur sur un client ne doit jamais arrêter la boucle d'acceptation.

## Pour aller plus loin

- Lis comment Redis gère ses connexions dans `src/networking.c` (en C) : tu reconnaîtras le même cycle accepter / lire / répondre.
