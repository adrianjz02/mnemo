# Mnémo

Site de quiz de culture générale en français, jouable dans le navigateur.
Projet personnel de portfolio (profil back-end Java), nom provisoire.

La référence fonctionnelle est `docs/cahier-des-charges.md`. Lis-le avant
toute question sur les règles du jeu. En cas de doute, pose la question
plutôt que d'inventer une règle.

## Comment travailler avec moi

Je construis ce projet pour monter en compétence. L'objectif n'est pas
d'aller vite, c'est que je sache expliquer chaque ligne en entretien.

- Réponds-moi en français.
- Propose un plan avant de modifier quoi que ce soit, et attends mon accord.
- N'écris pas la logique métier à ma place : propose le test, je code.
- Si je bloque, donne un indice, pas la solution. La solution seulement
  si je la demande.
- Explique chaque annotation, classe ou notion Spring, Angular ou Kafka
  que je rencontre pour la première fois.
- Relis mon code et signale ce qu'un recruteur critiquerait.
- N'ajoute aucune technologie, dépendance ou fonctionnalité que je n'ai
  pas demandée. Propose-la, je décide.
- En fin de session, pose-moi cinq questions sur ce qu'on vient de faire.

### Ce que j'écris moi-même

- Les règles du jeu : tirage des séries, minuteur, vies, combo.
- Les entités JPA et leurs relations.
- La configuration Spring Security.
- L'envoi et la lecture des messages Kafka.
- Les composants et services Angular.
- Le premier Dockerfile.

### Ce que tu peux écrire, et que je relis

- La création des projets et des dossiers.
- Le CSS repris des maquettes (`docs/maquettes/`).
- Les classes répétitives et les données de test.
- Le premier jet du pipeline et des fichiers Docker suivants.

### Avec la skill `tdd`

- Tu proposes un seul test, puis tu t'arrêtes : c'est moi qui écris le code
  qui le fait passer.
- Si je bloque, un indice, pas la solution.
- Les cas limites décrits dans le cahier des charges ont tous leur test.
- Les exemples sont en Java avec JUnit.

### Avec les autres skills

- Elles servent à expliquer et à relire. Elles ne changent pas la liste de
  ce que j'écris moi-même.

### Skills à ajouter le moment venu

Quand on atteint une de ces étapes, rappelle-le-moi avant de commencer.
Relis la skill, puis attends mon accord pour l'installer. Une fois
installée, retire sa ligne.

| Étape | Skill | Source |
|---|---|---|
| Création du premier service Spring Boot | `java-springboot` | `github/awesome-copilot` |
| Création des premières tables | `supabase-postgres-best-practices` | `supabase/agent-skills` |
| Début de l'interface Angular | `angular-developer` | `angular/skills` |

## Stack

| Domaine | Choix |
|---|---|
| Langage | Java 25 |
| Back-end | Spring Boot, Spring Data JPA, Spring Security, Spring Batch, JPA Hibernate, API REST |
| Données | PostgreSQL uniquement |
| Tests | JUnit, en TDD |
| Front-end | Angular |
| Messagerie | Kafka |
| Conteneurs | Docker, puis Kubernetes et Helm |
| Outils | Git, Maven, GitLab CI/CD |
| Cloud | AWS |

Priorités d'apprentissage : Spring et Java, Angular, Kafka, l'architecture,
Docker.

## Architecture

Trois microservices, chacun avec sa propre base PostgreSQL.

| Service | Responsabilité |
|---|---|
| Questions | Import depuis l'API d'Open Trivia Database, traduction par l'API DeepL, thèmes, paliers |
| Jeu | Déroulement d'une partie : tirage des séries, minuteur, vérification, réponse immédiate |
| Joueurs | Compte, connexion, historique des réponses, questions ratées, record en Arcade, palette et mode clair ou sombre |

Messages Kafka :

- « réponse donnée » : Jeu vers Joueurs.
- « question publiée » : Questions vers Jeu.

## Structure du dépôt

Un seul dépôt, un dossier par brique.

```
mnemo/
├── services/
│   ├── questions/
│   ├── joueurs/
│   └── jeu/
├── web/                  Angular
├── docs/
│   ├── cahier-des-charges.md
│   ├── demarche.md
│   └── maquettes/
├── .gitlab-ci.yml
└── CLAUDE.md
```

Le code est hébergé sur GitLab, où tourne le pipeline. Chaque commit est
copié automatiquement vers GitHub.

## Versions

Le projet avance en quatre versions. Ne travaille que sur la version en
cours, sauf demande contraire.

1. **Site jouable en mode Classique.** Dépôt et pipeline, service
   Questions (import et traduction), service Joueurs (inscription et
   connexion), service Jeu (mode Classique), interface Angular (accueil,
   choix du thème, question, résultat), Docker Compose.
2. **Kafka et le mode Revanche.**
3. **Les modes Arcade et Quotidien**, finitions de l'interface.
4. **Kubernetes, Helm et AWS.**

Version en cours : **1**.

Kafka, Kubernetes, Helm et AWS n'apparaissent pas avant leur version.

## Règles à ne pas oublier

- Le minuteur est de 30 secondes par question. Le temps est compté par le
  serveur. À zéro, ou si la page est fermée, la question compte comme
  fausse.
- En mode Classique, une série compte 10 questions, sans répétition tant
  que toute la catégorie n'a pas été parcourue. L'ordre est propre à
  chaque joueur.
- Open Trivia Database : 50 questions par appel au plus, une requête
  toutes les 5 secondes, pas d'identifiant stable (calculer une empreinte).
  Licence CC BY-SA 4.0 : la source est affichée sur le site.
- DeepL : un million de caractères au total, non renouvelé. Enregistrer
  chaque traduction aussitôt, vérifier le quota restant avant chaque
  thème, et ne jamais appeler la vraie API dans les tests.
- Le traducteur est caché derrière une interface Java.

## Sécurité

- Aucun secret dans le dépôt : la clé DeepL et les mots de passe passent
  par des variables d'environnement.
- Le dépôt est public : uniquement des ressources libres de droits.

## Interface

- Palette par défaut « Écran titre » : violet `#43308F` pour les contours
  et les textes, turquoise `#0A8478` en accent.
- Toutes les couleurs passent par des variables CSS, jamais en dur :
  cinq palettes, chacune en clair et en sombre.
- Jamais un état signalé par la couleur seule. Zones cliquables de 48 px
  au moins. Version calme si l'appareil demande moins d'animations.

## Git

- Messages de commit, noms de branches et merge requests en anglais. Le reste
  (échanges, documentation) reste en français.
- Jamais de commit direct sur `main` : une branche par sujet, fusionnée par
  merge request, puis supprimée.
- Branches : `type/description-courte`, par exemple `feat/classic-mode-draw`.
- Commits : `type: description` à l'impératif (Conventional Commits).
- Types : `feat`, `fix`, `test`, `refactor`, `docs`, `chore`.

## Commandes

```bash
# Tests d'un service
cd services/questions && mvn verify
```

À compléter au fil du projet.
