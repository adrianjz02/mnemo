# Démarche

Cette page retrace l’ordre dans lequel j’ai abordé le projet et la raison de chaque étape, pour pouvoir réutiliser la méthode sur un prochain projet. Elle s’arrête au 23 décembre 2026, avant la première ligne de code.

## Les étapes suivies

Dix étapes ont précédé le code, chacune avec sa raison.

1. **Partir de mon objectif, pas d’une idée.** J’ai commencé par mon CV et par la stack que je veux maîtriser, puis j’ai cherché un projet qui les mette en valeur.

   *Pourquoi.* Un projet de portfolio sert d’abord à montrer des compétences précises à un recruteur.
2. **Comparer plusieurs idées avant de choisir.** J’ai passé en revue plus d’une dizaine d’idées et écarté celles qui faisaient « jouet ». J’ai retenu le quiz de culture générale : il remplace mon ancien projet Python et il me servira personnellement.

   *Pourquoi.* Un projet que j’utilise moi-même a plus de chances d’être terminé.
3. **Remettre le design à plus tard.** J’ai d’abord voulu commencer par l’écran d’accueil et ses animations. J’ai finalement fixé le style en quelques lignes, puis je suis passé au fond.

   *Pourquoi.* Le design peut absorber un temps illimité sans rien prouver du back-end.
4. **Écrire un cahier des charges avant de coder.** Je n’y inscris que ce qui est décidé. Les idées non tranchées vont dans une liste de pistes d’amélioration.

   *Pourquoi.* Séparer le décidé du possible empêche le périmètre de gonfler.
5. **Comprendre le rôle de chaque technologie.** Pour chacune, j’ai noté à quoi elle sert dans ce projet, puis je les ai classées de la plus essentielle à la moins essentielle.

   *Pourquoi.* Une technologie sans usage réel est de la décoration, et un recruteur le voit.
6. **Trancher les choix techniques un par un.** Java 25, PostgreSQL seul, des comptes joueurs, trois services, deux messages Kafka, AWS. J’ai aussi vérifié ce qui est gratuit dans la stack.

   *Pourquoi.* Ces choix conditionnent tout le reste, et chacun se décide vite une fois les options posées.
7. **Regarder les données avant de définir le jeu.** Pour Open Trivia Database, j’ai vérifié l’accès, la licence et la maintenance, lu un échantillon de vraies questions, puis compté les questions par catégorie et par difficulté.

   *Pourquoi.* Ces chiffres ont dicté les onze thèmes, les trois catégories écartées et la taille des séries.
8. **Vérifier les limites des services externes à la source.** J’ai comparé les façons de traduire les questions. Le quota gratuit de DeepL, que je croyais mensuel, est en réalité d’un million de caractères au total. J’ai retenu DeepL, ma machine étant trop faible pour un modèle local.

   *Pourquoi.* Une information périmée sur un quota aurait faussé tout le plan d’import.
9. **Définir les règles du jeu en cherchant les cas limites.** J’ai décrit les quatre modes et le tirage des questions, puis les cas particuliers : la série à cheval sur deux cycles, la partie abandonnée, le doublon au remélange.

   *Pourquoi.* Ces cas deviennent directement les premiers tests à écrire.
10. **Dessiner les maquettes avant le back-end.** J’ai décidé de dessiner les écrans clés avant de coder quoi que ce soit.

    *Pourquoi.* L’écran de question dit exactement ce que l’API doit renvoyer. Changer d’avis sur une maquette coûte une minute, contre une journée sur du code.

## Principes à réutiliser

Neuf règles se dégagent de cette démarche et valent pour un autre projet.

- Partir de l’objectif et du public visé, puis chercher l’idée.
- Écrire avant de coder, et ne noter que ce qui est décidé.
- Tenir une liste de pistes pour tout ce qui n’est pas décidé.
- Donner à chaque technologie un usage réel.
- Vérifier chaque chiffre à la source : quotas, tarifs, volumes.
- Regarder les vraies données avant de fixer les règles.
- Tester sur un petit échantillon avant d’engager une ressource limitée.
- Chercher les cas limites dès la conception.
- Dessiner l’interface avant de la coder.

## La suite prévue

Trois étapes sont prévues, dans cet ordre.

1. Les maquettes des trois écrans clés : l’accueil, la question et la fin de partie.
2. Le back-end, en commençant par l’import des questions et le service Jeu.
3. L’interface Angular, à partir des maquettes validées.

Cette page sera complétée au fil du projet.
