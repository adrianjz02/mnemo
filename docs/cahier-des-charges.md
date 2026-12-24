# Cahier des charges : quiz de culture générale

22 déc. 2026 · @Adrian

## Objectif

Le projet, nommé Mnémo pour le moment, est un site de quiz de culture générale, jouable dans le navigateur, conçu pour exploiter à fond une stack Java précise. Il poursuit trois buts :

- **Mettre en valeur mes compétences** auprès des recruteurs, notamment à travers le dépôt Git.
- **Remplacer l’ancienne API de quiz en Python**, qui n’est plus maintenue, par un projet neuf et propre.
- **Améliorer ma culture générale** en faisant travailler la mémoire à long terme.

Le projet ne doit être ni très grand ni très long à réaliser.

La manière dont le projet est mené est décrite dans [la démarche](demarche.md).

## Stack technique

Le site doit utiliser l’ensemble des technologies ci-dessous.

| Domaine | Technologies |
| --- | --- |
| Langage | Java 25 |
| Back-end | Spring Boot, Spring Data JPA, Spring Security, Spring Batch, JPA Hibernate, API REST |
| Données | SQL, PostgreSQL |
| Tests | JUnit, TDD |
| Front-end | Angular |
| Messagerie | Kafka |
| Architecture | Microservices |
| Conteneurs et orchestration | Docker, Kubernetes, Helm |
| Outils et intégration continue | Git, Maven, GitLab (CI/CD) |
| Cloud | AWS |

Le code est hébergé sur GitLab, où tourne le pipeline GitLab CI. Chaque commit est copié automatiquement vers un dépôt GitHub, pour que le projet reste visible sur mon profil GitHub.

### Priorités

L’effort porte d’abord sur cinq points : Spring et Java, Angular, Kafka, l’architecture, et Docker.

Le rôle de chaque technologie est détaillé dans la partie [Rôle de chaque technologie](#rôle-de-chaque-technologie).

## Fonctionnement du quiz

Une partie enchaîne des questions à choix multiples et vise la mémorisation à long terme.

- **Comptes joueurs.** Un joueur peut créer un compte pour enregistrer ses parties et retrouver son historique.
- **Mode invité.** On peut aussi jouer sans compte. Les parties d’un invité ne sont pas enregistrées, et ses questions sont tirées entièrement au hasard. Les quatre modes de jeu lui sont ouverts.
- **Thèmes.** Les questions sont réparties en différents thèmes.
- **Séries de QCM.** Chaque thème propose une série de questions à choix multiples.
- **Paliers de difficulté.** Les questions sont classées en trois paliers : facile, moyen et difficile. Le joueur choisit librement son palier.
- **Réponse immédiate.** Le joueur connaît la bonne réponse dès qu’il a répondu.
- **Minuteur.** Le joueur dispose de 30 secondes par question. Si le minuteur arrive à zéro, la question compte comme une réponse fausse. Le temps est compté par le serveur : dans tous les modes, fermer la page revient à laisser le minuteur arriver à zéro.
- **Source des questions.** Les questions sont récupérées par l’API d’Open Trivia Database, une base libre en anglais. Elles sont traduites en français par l’API DeepL, thème par thème, dans la limite du million de caractères de son offre gratuite. La source est indiquée sur le site.

## Thèmes

La première version propose onze thèmes, repris des catégories d’Open Trivia Database. Ils réunissent 4 312 questions, soit 81 % de la base.

| Thème | Facile | Moyen | Difficile | Total |
| --- | --- | --- | --- | --- |
| Jeux vidéo | 406 | 547 | 233 | 1 186 |
| Musique | 140 | 267 | 88 | 495 |
| Culture générale | 215 | 177 | 77 | 469 |
| Histoire | 97 | 209 | 105 | 411 |
| Géographie | 121 | 179 | 83 | 383 |
| Cinéma | 113 | 139 | 49 | 301 |
| Sciences et nature | 88 | 132 | 79 | 299 |
| Anime et manga | 66 | 89 | 49 | 204 |
| Télévision | 73 | 92 | 31 | 196 |
| Informatique | 66 | 83 | 43 | 192 |
| Sport | 61 | 87 | 28 | 176 |

Les nombres de questions ont été relevés sur [Open Trivia Database](https://opentdb.com/) le 23 décembre 2026.

### Thèmes écartés

Trois catégories sont écartées, car elles comptent trop peu de questions pour en faire un quiz.

| Catégorie | Questions |
| --- | --- |
| Célébrités | 53 |
| Gadgets | 40 |
| Comédies musicales et théâtre | 36 |

## Modes de jeu

Quatre modes de jeu sont prévus. Le joueur choisit le sien depuis la page d’accueil.

- **Classique.** Le joueur choisit un thème et une difficulté. Il peut aussi ne choisir que le thème : les difficultés sont alors mélangées. Dans les deux cas, une partie est une série de 10 questions.
- **Arcade.** Les questions s’enchaînent sans fin, toutes difficultés mélangées. Le joueur choisit soit un thème, soit tous les thèmes mélangés. Il dispose de trois vies : la partie se termine à la troisième erreur. Un combo compte les bonnes réponses consécutives et repart de zéro à chaque erreur. En fin de partie, le joueur voit son meilleur combo et son record de bonnes réponses, qui est enregistré. Si le joueur ferme la page en cours de partie, celle-ci se termine avec le score atteint. Le mode a ses propres paquets de questions, indépendants des autres modes : une question déjà vue ailleurs peut y reparaître.
- **Quotidien.** Chaque jour, une série de 20 questions tirées au hasard, identique pour tous les joueurs. La série change à minuit, heure de Paris. Chaque joueur ne peut la faire qu’une fois et obtient une note sur 20. Les questions viennent de tous les thèmes et de toutes les difficultés. Une série interrompue peut être reprise jusqu’à minuit, sans modifier les réponses déjà données. La question affichée au moment de l’interruption est perdue : elle compte comme fausse, et le joueur reprend à la suivante. À la fin, un récapitulatif montre le résultat de chaque question et permet de les revoir.
- **Revanche.** Un quiz composé uniquement des questions auxquelles le joueur a mal répondu en mode Classique. Il se joue par thème ou tous thèmes confondus (« Tout reprendre »), en séries de 10 questions, ou moins s’il en reste moins de 10. Les questions sont tirées au hasard et sans doublon, et ses séries sont indépendantes de celles du mode Classique. Une question quitte la liste dès que le joueur y répond juste.

### Tirage des questions en mode Classique

Une série compte 10 questions, tirées au hasard dans le thème et la difficulté choisis.

- **Sans répétition.** D’une série à l’autre, le joueur ne revoit aucune question tant qu’il n’a pas parcouru toutes celles de la catégorie.
- **Nouveau cycle.** Une fois toutes les questions vues, elles sont remélangées dans un ordre différent et le parcours recommence.
- **Série à cheval sur deux cycles.** Quand il reste moins de 10 questions, la série est complétée par les premières questions du cycle suivant. Les questions déjà placées dans la série sont repoussées plus loin dans le nouveau mélange, pour éviter tout doublon.
- **Partie abandonnée.** Seules les questions auxquelles le joueur a répondu comptent comme vues. La question affichée au moment de l’abandon compte comme fausse : elle est vue et rejoint le mode Revanche. Les questions qui restaient ouvrent sa série suivante.
- **Ordre propre à chaque joueur.** Deux joueurs ne parcourent pas les questions dans le même ordre.
- **Invité.** Le parcours sans répétition ne s’applique qu’aux joueurs connectés. Pour un invité, chaque série est tirée au hasard, sans tenir compte des précédentes : une question déjà vue peut y reparaître, mais jamais deux fois dans la même série.
- **Thème seul.** Quand le joueur ne choisit que le thème, les questions viennent d’un paquet à part, qui réunit toutes les difficultés du thème. Ce paquet est indépendant des trois autres : une question déjà vue dans une difficulté peut y reparaître.

Exemple avec la culture générale facile et ses 215 questions : 21 séries de 10 questions, puis une 22e série formée des 5 dernières et des 5 premières du nouveau mélange.

## Architecture

Le back-end est découpé en trois microservices, chacun avec sa propre base PostgreSQL : Questions, Jeu et Joueurs.

*Diagram: Les trois services ne se parlent que par Kafka (architecture · 3 services, 2 messages Kafka)*

+ Open Trivia Database · API des questions
+ Interface Angular · Dans le navigateur
+ Service Questions · Import, thèmes, paliers · Spring Batch · Base PostgreSQL
+ Service Jeu · Parties, réponse immédiate · Règles du quiz · Base PostgreSQL
+ Service Joueurs · Comptes, historique · Spring Security · Base PostgreSQL
+ Kafka (highlighted) · Messages entre les services
+ Open Trivia Database → Service Questions: import
+ Interface Angular → Service Jeu: partie
+ Interface Angular → Service Joueurs: connexion, historique
+ Service Questions → Kafka: question publiée
+ Kafka → Service Jeu
+ Service Jeu → Kafka: réponse donnée
+ Kafka → Service Joueurs

Le service Jeu publie chaque réponse dans Kafka et répond aussitôt au joueur. Le service Joueurs la lit ensuite pour tenir l’historique. Après un import, le service Questions annonce chaque nouvelle question, que le service Jeu ajoute à son catalogue.

| Service | Responsabilité |
| --- | --- |
| Questions | Ce qu’on peut poser : import depuis l’API d’Open Trivia Database, traduction par l’API DeepL, thèmes, paliers |
| Jeu | Ce qui se passe pendant une partie : tirage des séries, vérification, réponse immédiate |
| Joueurs | Ce qu’on sait d’un joueur : compte, connexion, historique de ses réponses, questions ratées, record en mode Arcade, palette et mode clair ou sombre choisis |

### Messages Kafka

| Message | Publié par | Lu par | Utilité |
| --- | --- | --- | --- |
| Réponse donnée | Jeu | Joueurs | Tenir l’historique des réponses sans ralentir la partie |
| Question publiée | Questions | Jeu | Mettre à jour le catalogue du jeu après un import |

### Hébergement

Le site est hébergé chez un seul fournisseur de cloud : AWS.

## Interface et design

Le design est un point à soigner.

- **Accueil.** L’arrivée sur le site ressemble à l’écran d’accueil d’un jeu vidéo. Le joueur y choisit son mode de jeu.
- **Direction artistique.** Un univers blanc et minimaliste, dessiné au trait avec deux encres et animé par de petits effets inspirés de l’anime.
- **Palette par défaut.** La palette « Écran titre » : le violet (#43308F) trace les contours et les textes, le turquoise (#0A8478) sert d’accent.
- **Choix de la palette.** Le joueur peut changer de palette dans les paramètres du site. Quatre autres palettes sont proposées : Cahier, Atlas, Planche manga et Goûter. Chaque palette existe en version claire et en version sombre. Ses choix sont enregistrés dans son compte : il les retrouve sur tous ses appareils.
- **Contour.** Légèrement ouvert, comme un trait fait à la main, il porte l’identité et montre ce qui se passe. Il tourne pendant un chargement, se referme en cas de succès, se casse en cas d’erreur et passe en pointillé quand un bouton est désactivé.
- **Ambiance.** Douce, ludique et soignée, avec des ombres nettes et des étincelles, sans personnages ni surcharge.
- **Animations.** Les boutons réagissent par une animation au survol et au clic, partout sur le site.

## Versions

Le projet se construit en quatre versions, et chacune livre un site qui fonctionne. Kubernetes et AWS n’arrivent qu’à la dernière. Les maquettes des écrans clés précèdent la version 1.

*Diagram: Chaque version livre un site qui fonctionne (feuille de route · 4 versions et leur critère de fin)*

+ Version 1 (highlighted) · Site jouable en mode Classique
+ Version 2 · Kafka et mode · Revanche
+ Version 3 · Modes Arcade et Quotidien
+ Version 4 · Kubernetes, Helm et AWS
+ Une partie classique se joue de bout en bout · Une erreur en Classique rejoint les questions ratées · Les quatre modes sont jouables · Le site est en ligne

Sous chaque version figure le critère qui permet de la considérer comme terminée.

### Version 1 : un site jouable en mode Classique

1. Dépôt Git sur GitLab, copie automatique vers GitHub et pipeline GitLab CI, dès le premier commit.
2. Service Questions : import d’un premier thème depuis Open Trivia Database.
3. Traduction avec DeepL : mesure sur 50 questions, puis traduction thème par thème.
4. Service Joueurs : inscription et connexion.
5. Service Jeu : mode Classique, avec un compte ou en invité, tirage des séries, minuteur, réponse immédiate. Il lit les questions auprès du service Questions par API REST.
6. Interface Angular : accueil, choix du thème et du palier, question, fin de partie.
7. Docker Compose, pour lancer l’ensemble en une commande.

### Version 2 : Kafka et le mode Revanche

1. Kafka ajouté à l’environnement Docker.
2. Message « question publiée », du service Questions vers le service Jeu.
3. Message « réponse donnée », du service Jeu vers le service Joueurs, qui tient la liste des questions ratées.
4. Mode Revanche et son écran.

### Version 3 : les modes Arcade et Quotidien

1. Mode Arcade, par thème ou tous thèmes mélangés, avec ses trois vies, son combo et son record.
2. Mode Quotidien : tirage à minuit heure de Paris, une tentative par joueur, note sur 20, récapitulatif.
3. Finition de l’interface : animations du contour et effets.

### Version 4 : Kubernetes, Helm et AWS

1. Cluster Kubernetes local et un modèle Helm par service.
2. Déploiement automatique par le pipeline GitLab CI.
3. Déploiement de démonstration sur AWS.

## Pistes d’amélioration

Six pistes sont notées pour la suite, sans être décidées. Pour le multijoueur, le choix entre les deux versions reste à faire.

- **Thèmes supplémentaires.** Dix catégories pourront être ajoutées plus tard : livres, dessins animés, animaux, véhicules, mathématiques, bandes dessinées, jeux de société, politique, mythologie et art.
- **Mode à paliers.** Un mode où la difficulté se débloque palier par palier.
- **Mode Ascension.** Tous thèmes mélangés, avec une difficulté qui monte au fil des bonnes réponses.
- **Multijoueur en défi différé.** Un joueur termine une série et envoie un lien à un ami, qui joue la même série plus tard. Les scores sont ensuite comparés. Cette version ne demande aucune technologie nouvelle.
- **Multijoueur en duel direct.** Deux joueurs répondent en même temps. Cette version demande une communication en temps réel (WebSocket), absente de la stack, et la gestion des déconnexions.
- **IA locale.** Une IA intégrée localement est envisagée pour traduire les questions, les expliquer, ou les deux.

# Rôle de chaque technologie

Les technologies sont classées de la plus essentielle à la moins essentielle : d’abord celles sans lesquelles le site ne fonctionne pas, puis les priorités du projet, enfin la livraison et l’hébergement.

## Classement

| Rang | Technologie | Rôle en une ligne |
| --- | --- | --- |
| 1 | Java | Le langage de tout le back-end et des règles du quiz |
| 2 | Spring Boot | Le cadre qui fait de chaque service une application web |
| 3 | API REST | Le lien entre l’interface et le back-end |
| 4 | Spring Data JPA et JPA Hibernate | Le passage entre les objets Java et la base |
| 5 | SQL et PostgreSQL | Le stockage durable des données |
| 6 | Angular | Tout ce que le joueur voit dans le navigateur |
| 7 | JUnit et TDD | Les tests automatiques, écrits avant le code |
| 8 | Git et Maven | L’historique du code et la construction du projet |
| 9 | Docker | L’emballage de chaque service dans un conteneur |
| 10 | Architecture microservices | Le découpage du back-end en services indépendants |
| 11 | Kafka | La messagerie entre les services |
| 12 | Spring Security | Les comptes et les droits d’accès |
| 13 | Spring Batch | L’import en masse des questions |
| 14 | GitLab CI/CD | L’automatisation des tests et de la livraison |
| 15 | Kubernetes et Helm | Le pilotage des conteneurs en production |
| 16 | AWS | L’hébergement du site en ligne |

## 1. Java

**En bref.** Java est le langage de programmation du back-end, c’est-à-dire de la partie du site qui tourne sur le serveur et que le joueur ne voit pas.

**Dans le projet.**

- Chaque microservice est écrit en Java.
- Les règles du quiz y sont codées : choisir les questions d’un thème et d’un palier, vérifier une réponse, tirer des séries sans répétition.
- Les objets du jeu y sont décrits sous forme de classes : thème, question, choix de réponse, palier, partie.

**Exemple.** Quand le joueur clique sur une réponse, c’est du code Java qui la compare à la bonne réponse et décide de la suite.

**Pourquoi ce rang.** Tout le reste du back-end s’appuie dessus : Spring, Hibernate et JUnit sont des outils Java.

**Version retenue.** Java 25, la version à support long terme la plus récente.

## 2. Spring Boot

**En bref.** Spring Boot est le cadre qui transforme du code Java en application web prête à tourner. Il fournit le serveur, la configuration et le câblage entre les composants.

**Dans le projet.**

- Un projet Spring Boot par microservice.
- Une organisation en trois couches : les contrôleurs reçoivent les requêtes, les services appliquent les règles, les dépôts parlent à la base.
- Une configuration distincte pour le poste local, Docker et le cloud.
- Des points de contrôle de santé, que Docker et Kubernetes interrogent pour savoir si le service répond.

**Exemple.** Une seule commande démarre le service de jeu, qui écoute alors les requêtes envoyées par Angular.

**Pourquoi ce rang.** Sans lui, il faudrait assembler soi-même le serveur web, l’accès à la base et la sécurité.

## 3. API REST

**En bref.** Une API REST est un ensemble d’adresses web que l’interface appelle pour demander ou envoyer des données, au format JSON.

**Dans le projet.**

- Demander la liste des thèmes et des paliers.
- Démarrer une série de questions.
- Envoyer une réponse et recevoir aussitôt le verdict et la bonne réponse.
- Demander la question suivante.

**Exemple.** Angular envoie « réponse B à la question 42 ». Le service renvoie « faux, la bonne réponse était C ».

**Pourquoi ce rang.** C’est le seul lien entre l’interface et le back-end : sans elle, le site n’affiche rien.

## 4. Spring Data JPA et JPA Hibernate

**En bref.** Ces deux outils évitent d’écrire à la main le code qui lit et écrit dans la base. Hibernate convertit les objets Java en lignes de tables, et inversement. Spring Data JPA produit les requêtes courantes à partir du simple nom d’une méthode.

**Dans le projet.**

- Les classes Thème, Question, Choix et Palier deviennent des tables.
- Les liens entre elles sont décrits une seule fois : un thème contient des questions, une question a plusieurs choix.
- Une méthode nommée « trouver les questions par thème et par palier » suffit à produire la requête correspondante.

**Exemple.** Pour préparer une série, le service demande les questions du thème Histoire au palier 2. Hibernate les renvoie sous forme d’objets Java prêts à l’emploi.

**Pourquoi ce rang.** Toute donnée du jeu passe par eux, à la lecture comme à l’écriture.

## 5. SQL et PostgreSQL

**En bref.** PostgreSQL est une base de données : elle conserve les informations même quand le site est éteint. SQL est le langage qui sert à l’interroger.

**Dans le projet.**

- Stocker les thèmes, les questions, les choix de réponse et les parties.
- Écrire certaines requêtes à la main, quand celles produites automatiquement ne suffisent pas.
- Garantir la cohérence par des contraintes : une question appartient toujours à un thème.

**Exemple.** Une requête SQL compte les questions disponibles par thème et par palier.

**Pourquoi ce rang.** Sans base, les questions importées disparaissent à chaque redémarrage.

**Base retenue.** PostgreSQL uniquement.

## 6. Angular

**En bref.** Angular est le cadre qui construit l’interface : tout ce que le joueur voit et touche dans le navigateur.

**Dans le projet.**

- L’accueil façon jeu vidéo.
- Le choix du thème et du palier.
- L’écran de question, avec l’affichage immédiat de la bonne réponse.
- Des composants réutilisables, comme un bouton animé au survol et au clic, employés sur tous les écrans.
- Les appels à l’API REST.

**Exemple.** Le composant « question » affiche l’énoncé et les choix, envoie la réponse cliquée, puis colore le résultat.

**Pourquoi ce rang.** Il rend le site jouable. C’est aussi l’une des cinq priorités, et l’endroit où se joue le design.

## 7. JUnit et TDD

**En bref.** JUnit est l’outil qui exécute des tests automatiques sur le code Java. Le TDD est une méthode : écrire le test avant le code qu’il vérifie.

**Dans le projet.**

- Chaque règle du quiz a ses tests.
- Les adresses de l’API sont testées avec de fausses requêtes.
- Tous les tests sont rejoués automatiquement à chaque envoi de code.

**Exemple.** Le test « une série à cheval sur deux cycles ne contient aucun doublon » est écrit en premier et échoue. Le code est ensuite écrit jusqu’à ce que le test passe.

**Pourquoi ce rang.** Le site peut fonctionner sans tests, mais ils garantissent qu’une modification ne casse pas une règle existante.

## 8. Git et Maven

**En bref.** Git enregistre l’historique de toutes les modifications du code. Maven construit le projet : il télécharge les bibliothèques, compile, lance les tests et produit le fichier exécutable.

**Dans le projet.**

- Une branche Git par fonctionnalité, fusionnée une fois terminée.
- Un fichier Maven par microservice, qui liste ses bibliothèques : Spring, Hibernate, JUnit.
- Le fichier exécutable produit par Maven est ensuite placé dans une image Docker.

**Exemple.** Une commande Maven compile le service de jeu, exécute ses tests et s’arrête si l’un d’eux échoue.

**Pourquoi ce rang.** Ce sont des outils quotidiens, indispensables au travail mais invisibles pour le joueur.

## 9. Docker

**En bref.** Docker enferme une application et tout ce dont elle a besoin dans une boîte standard, appelée conteneur. Cette boîte tourne de la même façon sur n’importe quelle machine.

**Dans le projet.**

- Une image Docker par microservice et une pour Angular.
- Docker Compose démarre l’ensemble en une commande : services, base de données, Kafka.
- Les mêmes images servent en local, dans le pipeline et dans le cloud.

**Exemple.** Un recruteur clone le dépôt, lance une commande et joue au quiz sans rien installer d’autre.

**Pourquoi ce rang.** C’est l’une des cinq priorités, et la condition pour faire tourner plusieurs services et Kafka sur un seul poste.

## 10. Architecture microservices

**En bref.** Au lieu d’une seule grosse application, le back-end est découpé en petits services indépendants. Chacun a une responsabilité et sa propre base, et peut être modifié sans toucher aux autres.

**Dans le projet.**

- Chaque service est un projet Spring Boot séparé, avec sa propre image Docker.
- Les services communiquent par API REST ou par messages Kafka.

**Exemple.** Le service Questions gère ce qu’on peut poser, le service Jeu ce qui se passe pendant une partie, le service Joueurs ce qu’on sait d’un joueur.

**Pourquoi ce rang.** C’est l’une des cinq priorités. Un quiz fonctionnerait pourtant en une seule application : ce choix sert d’abord à démontrer une compétence.

**Découpage retenu.** Trois services : Questions, Jeu et Joueurs.

## 11. Kafka

**En bref.** Kafka est une messagerie entre services. Un service y dépose un message et continue son travail. Les services intéressés le lisent quand ils sont prêts : personne n’attend personne.

**Dans le projet.**

- Le service Jeu publie un message « réponse donnée » à chaque réponse d’un joueur.
- Le service Joueurs lit ces messages et tient l’historique des réponses.
- Après un import, le service Questions publie un message « question publiée », que le service Jeu lit pour mettre son catalogue à jour.

**Exemple.** Le joueur répond à une question : le service Jeu affiche aussitôt la bonne réponse, sans attendre que l’historique soit enregistré. Si le service Joueurs est arrêté, les messages l’attendent dans Kafka.

**Pourquoi ce rang.** C’est l’une des cinq priorités. Le jeu fonctionnerait sans lui, mais c’est lui qui relie les trois services.

**Usage retenu.** Deux messages : « réponse donnée » et « question publiée ».

## 12. Spring Security

**En bref.** Spring Security vérifie l’identité de celui qui appelle l’API et ce qu’il a le droit de faire.

**Dans le projet.**

- L’inscription et la connexion.
- Des mots de passe stockés chiffrés.
- Des adresses de l’API protégées : un invité peut jouer, mais seul un joueur connecté accède à son compte et à son historique.

**Exemple.** Une requête qui demande l’historique d’un joueur sans preuve de connexion valide est refusée avant d’atteindre le service.

**Pourquoi ce rang.** Le quiz peut tourner sans lui. C’est pourtant lui qui permet de savoir quel joueur a raté quelles questions.

**Décision.** Le site a des comptes joueurs, mais on peut jouer en invité.

## 13. Spring Batch

**En bref.** Spring Batch exécute des traitements en masse, étape par étape, en dehors de l’utilisation normale du site. Il sait reprendre là où il s’est arrêté.

**Dans le projet.**

- Récupérer les questions auprès de l’API d’Open Trivia Database.
- Les nettoyer, les classer par thème et par palier, écarter les doublons, puis les traduire en français avec l’API DeepL.
- Les enregistrer en base et produire un compte rendu de l’import.

**Exemple.** Un import s’interrompt à mi-parcours à cause d’une coupure réseau. À la relance, il repart du même point, sans recréer les questions déjà enregistrées.

**Pourquoi ce rang.** Il alimente le quiz en questions, mais ne tourne que ponctuellement et jamais pendant une partie.

## 14. GitLab CI/CD

**En bref.** GitLab héberge le dépôt Git. Son outil d’intégration continue exécute automatiquement une suite d’étapes, appelée pipeline, à chaque envoi de code.

**Dans le projet.**

- Compiler chaque service avec Maven.
- Lancer tous les tests JUnit.
- Construire les images Docker.
- Déployer la nouvelle version.

**Exemple.** Un test échoue après une modification : le pipeline passe au rouge et la version n’est pas déployée.

**Pourquoi ce rang.** Il n’ajoute rien au jeu lui-même, mais il automatise la vérification et la livraison.

**Hébergement du code retenu.** Le dépôt vit sur GitLab, et chaque commit est copié automatiquement vers GitHub.

## 15. Kubernetes et Helm

**En bref.** Kubernetes est le chef d’orchestre des conteneurs : il les démarre, les surveille, les relance s’ils tombent et en ajoute quand la charge monte. Helm décrit ce déploiement dans des fichiers modèles réutilisables.

**Dans le projet.**

- Un cluster Kubernetes sur le poste local d’abord.
- Un modèle Helm par microservice, avec ses réglages.
- Les mêmes modèles déploient ensuite le site dans le cloud.

**Exemple.** Le service de jeu plante. Kubernetes le remarque grâce au contrôle de santé et le redémarre seul.

**Pourquoi ce rang.** Docker Compose suffit pour jouer en local. Kubernetes ne devient utile qu’au moment de déployer.

## 16. AWS

**En bref.** AWS est un fournisseur de cloud : il loue des machines et des services en ligne.

**Dans le projet.**

- Un cluster Kubernetes géré, où tournent les conteneurs.
- Une base de données gérée.
- Un registre qui stocke les images Docker.
- Une adresse publique pour accéder au site.

**Exemple.** En fin de projet, le pipeline déploie le site dans le cloud. Un lien permet alors à n’importe qui de jouer.

**Pourquoi ce rang.** C’est la dernière étape, payante au-delà des crédits d’essai, et tout le reste se développe sans elle.

**Fournisseur retenu.** AWS.
