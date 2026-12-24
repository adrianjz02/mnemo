# Mnémo

Un quiz de culture générale en français, jouable dans le navigateur et pensé pour retenir ce qu'on apprend : les questions ratées reviennent jusqu'à ce qu'on y réponde juste.

> **État du projet : version 1 en cours, pas encore jouable.** Le cahier des charges est écrit, le développement des services commence.

Le dépôt principal est sur [GitLab](https://gitlab.com/adrianjz02/mnemo), où se trouvent les merge requests. Le dépôt GitHub en est une copie automatique.

## Le jeu

Onze thèmes, trois paliers de difficulté et 30 secondes par question. La bonne réponse s'affiche dès que le joueur a répondu. On peut jouer en invité, ou créer un compte pour enregistrer ses parties.

- **Classique** : une série de 10 questions sur un thème, au palier de son choix.
- **Revanche** : uniquement les questions ratées en Classique.
- **Arcade** : des questions sans fin, avec trois vies et un combo.
- **Quotidien** : chaque jour, les mêmes 20 questions pour tout le monde.

## Architecture

Le back-end est découpé en trois services, chacun avec sa propre base PostgreSQL.

- **Questions** importe les questions d'Open Trivia Database et les traduit en français avec DeepL.
- **Jeu** déroule la partie : tirage des séries, minuteur, vérification des réponses.
- **Joueurs** gère les comptes, l'historique et les questions ratées.

```mermaid
flowchart LR
    otdb["Open Trivia Database"] --> questions
    deepl["DeepL"] --> questions
    web["Interface Angular"] -->|REST| jeu["Service Jeu"]
    web -->|REST| joueurs["Service Joueurs"]
    jeu -->|"REST (version 1)"| questions["Service Questions"]
    questions -.->|"Kafka (version 2) : question publiée"| jeu
    jeu -.->|"Kafka (version 2) : réponse donnée"| joueurs
```

Les flèches en pointillé arrivent avec la version 2.

## Stack technique

**Version 1**

- Back-end : Java 25, Spring Boot, Spring Data JPA (Hibernate), Spring Security, Spring Batch
- Données : PostgreSQL
- Front-end : Angular
- Tests : JUnit
- Outils : Maven, Docker Compose, GitLab CI/CD

**Prévu ensuite** : Kafka (version 2), puis Kubernetes, Helm et AWS (version 4).

## Feuille de route

- [ ] **Version 1** : une partie Classique se joue de bout en bout
- [ ] **Version 2** : Kafka et le mode Revanche
- [ ] **Version 3** : les modes Arcade et Quotidien
- [ ] **Version 4** : le site est en ligne, avec Kubernetes, Helm et AWS

## Choix techniques

- **Des microservices pour un quiz ?** Une seule application suffirait. Ce découpage est un choix d'apprentissage : il me fait travailler la communication entre services, une base par service et le déploiement.
- **Le temps est compté par le serveur.** Un minuteur géré par le navigateur pourrait être modifié par le joueur. Fermer la page n'arrête donc pas le temps.
- **Les règles sont développées en TDD.** Chaque règle du jeu a son test, écrit avant le code. Les cas limites du cahier des charges fournissent les premiers tests.

## Usage de l'IA

Je construis Mnémo pour progresser, avec Claude Code comme assistant.

- **J'écris moi-même** les règles du jeu, les entités JPA, la configuration de Spring Security, les échanges Kafka, les composants Angular et le premier Dockerfile.
- **L'IA m'aide** pour la structure des projets, le CSS, les classes répétitives, les données de test, les premiers jets de configuration et de documentation, et la relecture. Je relis tout ce qu'elle produit.

Les consignes que je lui donne sont publiques : [CLAUDE.md](CLAUDE.md).

## Documentation

- [Cahier des charges](docs/cahier-des-charges.md) : règles du jeu, architecture et versions
- [Démarche](docs/demarche.md) : les étapes suivies avant la première ligne de code

## Licences

- **Code** : [MIT](LICENSE). Les skills de `.claude/skills/` viennent d'autres auteurs, listés dans [skills-lock.json](skills-lock.json), et gardent leur propre licence.
- **Questions** : elles proviennent d'[Open Trivia Database](https://opentdb.com/), sous licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). Mnémo les traduit en français, et ces traductions restent sous la même licence.

## Contact

Adrian Jimenez : [github.com/adrianjz02](https://github.com/adrianjz02)
