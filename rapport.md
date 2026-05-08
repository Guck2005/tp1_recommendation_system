# Rapport de projet - Ijora

## Informations générales

**Nom du projet :** Ijora  
**Type de projet :** application web de recommandation intelligente  
**Auteur :** GUENANON Kouadio Christday Ulysse  
**Technologies principales :** Python, Streamlit, pandas, NumPy, Plotly  

Ijora est une plateforme de recommandation basée sur le filtrage collaboratif item-item. L'objectif du projet est de permettre à un utilisateur d'importer ou de saisir un jeu de données contenant des utilisateurs, des items et des notes, puis d'obtenir des recommandations d'items similaires à partir d'un item choisi.

L'application a été développée avec Streamlit pour l'interface web, pandas pour la manipulation des données, NumPy pour les calculs numériques et Plotly pour les visualisations. Le coeur de recommandation est séparé de l'interface afin de garder une architecture claire et testable.

## Objectifs du projet

Le projet vise à construire une application capable de :

- charger un fichier CSV, TSV ou TXT contenant des données de notation ;
- permettre une saisie manuelle de données lorsque l'utilisateur ne possède pas encore de fichier ;
- standardiser les colonnes du jeu de données autour du format `user_id`, `item_id`, `rating` ;
- vérifier la validité des notes et signaler les erreurs de données ;
- explorer le jeu de données avec des indicateurs et des graphiques ;
- calculer une matrice de similarité item-item ;
- proposer des recommandations à partir d'un item cible ;
- comparer les approches de similarité Cosinus et Pearson ;
- présenter les résultats sous forme de tableau et de visualisations.

## Architecture du projet

Le projet est organisé en plusieurs dossiers afin de séparer la logique métier, l'interface et les tests.

```text
Ijora/
├── app.py
├── core/
├── ui/
├── tests/
├── data/
├── scripts/
├── requirements.txt
├── pyproject.toml
└── README.md
```

### Point d'entrée

Le fichier `app.py` est le point d'entrée de l'application Streamlit. Il configure la page, applique le thème global et déclare les pages de navigation :

- **Accueil & importation** ;
- **Exploration** ;
- **Métrique de similarité** ;
- **Recommandation**.

La barre latérale rappelle aussi que les données ne sont pas sauvegardées sur le serveur : elles restent en mémoire pendant la session.

### Dossier `core/`

Le dossier `core/` contient la logique métier indépendante de Streamlit. Il regroupe les fonctions de chargement, validation, transformation, calcul de similarité et recommandation.

Les principaux modules sont :

- `ingestion.py` : lecture CSV, saisie manuelle et standardisation des colonnes ;
- `mapping.py` : suggestion automatique du mapping des colonnes ;
- `validation.py` : contrôle de la taille des fichiers, validation des notes et rapport qualité ;
- `eda.py` : calcul des indicateurs d'exploration et préparation de la heatmap ;
- `matrix.py` : construction de la matrice pivot items x utilisateurs ;
- `similarity.py` : calcul des similarités Cosinus et Pearson ;
- `recommender.py` : génération du top-N d'items recommandés ;
- `metrics.py` : métriques d'évaluation hors ligne comme précision, couverture, diversité et biais de popularité ;
- `exporter.py` : export CSV en mémoire des recommandations.

### Dossier `ui/`

Le dossier `ui/` contient l'interface Streamlit :

- `theme.py` : thème visuel, couleurs, typographie et styles CSS ;
- `eda_cached.py` : cache Streamlit pour éviter de recalculer l'exploration ;
- `reco_cache.py` : cache de la matrice de similarité ;
- `pages/` : pages visibles par l'utilisateur.

### Dossier `tests/`

Le dossier `tests/` contient les tests automatisés avec `pytest`. Ils couvrent notamment :

- l'ingestion des données ;
- le mapping des colonnes ;
- la validation des notes ;
- les calculs de similarité ;
- le moteur de recommandation ;
- les métriques d'évaluation ;
- l'export des résultats ;
- les cas réalistes avec fixtures.

## Fonctionnalités réalisées

### 1. Importation des données

L'application propose deux modes d'entrée :

**Mode fichier CSV**

L'utilisateur peut importer un fichier CSV, TSV, TXT ou DAT. Le fichier est lu en mémoire, sans écriture disque. Le système détecte automatiquement l'encodage parmi `utf-8`, `utf-8-sig` et `latin-1`, puis laisse pandas détecter le séparateur. Une limite de taille est appliquée pour éviter les fichiers trop volumineux.

L'utilisateur peut également charger un exemple local de livres contenant 100 lignes.

**Mode saisie manuelle**

L'utilisateur peut saisir directement des lignes dans un tableau éditable. Les colonnes attendues sont :

- `user_id` ;
- `item_id` ;
- `rating`.

Un exemple "cold-start" peut être chargé pour tester rapidement l'application.

### 2. Mapping des colonnes

Après l'importation, l'application propose un mapping automatique des colonnes. Elle cherche dans les noms de colonnes des indices comme `user`, `client`, `item`, `product`, `rating`, `note`, `score`, etc.

L'utilisateur peut modifier manuellement les suggestions grâce à trois listes déroulantes :

- colonne utilisateur ;
- colonne item ;
- colonne note.

Le mapping est accepté uniquement si les trois colonnes sélectionnées sont distinctes. Une fois validé, le jeu est standardisé dans un format unique :

```text
user_id | item_id | rating
```

### 3. Validation des notes

L'application vérifie que la colonne des notes est bien numérique. Les valeurs non numériques sont signalées avec leur ligne correspondante. Les cellules vides ou manquantes ne sont pas considérées comme des erreurs de type, mais elles restent visibles dans l'analyse qualité.

Cette étape évite d'exécuter le moteur de recommandation sur des données mal formées.

### 4. Exploration des données

La page **Exploration** permet de comprendre rapidement le jeu de données importé. Elle affiche :

- le nombre d'utilisateurs ;
- le nombre d'items ;
- le nombre d'interactions ;
- la sparsité ;
- la densité ;
- le nombre de doublons ;
- le pourcentage de cellules manquantes ;
- la plage et la moyenne des notes.

Elle propose aussi plusieurs visualisations :

- histogramme de distribution des notes ;
- top 10 des items les plus notés ;
- top 10 des utilisateurs les plus actifs ;
- heatmap items x utilisateurs sur un sous-échantillon.

La heatmap est volontairement limitée aux utilisateurs et items les plus actifs lorsque le jeu devient trop grand, afin de conserver une interface lisible et performante.

### 5. Choix de la métrique de similarité

La page **Métrique de similarité** permet de choisir la méthode utilisée par le moteur de recommandation :

- **Cosinus** ;
- **Pearson**.

Un panneau explicatif décrit la différence entre les deux :

- le Cosinus compare directement les vecteurs de notes ;
- Pearson centre les notes par item avant la comparaison, ce qui permet de mieux comparer les tendances relatives.

Lorsque l'utilisateur change de métrique, les anciennes matrices et recommandations en session sont réinitialisées afin d'éviter d'afficher des résultats calculés avec une ancienne configuration.

### 6. Calcul de similarité item-item

Le système construit d'abord une matrice pivot avec :

- les items en lignes ;
- les utilisateurs en colonnes ;
- les notes comme valeurs.

Les doublons pour un même couple utilisateur-item sont agrégés par moyenne.

La similarité est ensuite calculée entre les lignes de cette matrice, donc entre les items.

**Similarité Cosinus**

La similarité Cosinus mesure l'angle entre deux vecteurs de notes. Les valeurs manquantes sont remplacées par 0 avant le calcul. Une ligne entièrement nulle donne une similarité nulle.

**Similarité Pearson**

La similarité Pearson commence par centrer chaque ligne sur sa moyenne, en ignorant les valeurs manquantes. Le système applique ensuite un cosinus sur les vecteurs centrés.

Ces calculs sont entièrement vectorisés avec NumPy, ce qui rend l'exécution rapide sur les jeux de données manipulés par l'application.

### 7. Recommandation top-N

La page **Recommandation** permet à l'utilisateur de choisir :

- un seuil minimum de similarité ;
- une popularité minimale ;
- le nombre de recommandations à retourner ;
- un item cible.

Lorsque l'utilisateur clique sur **Obtenir les recommandations**, l'application :

1. construit la matrice pivot ;
2. calcule ou récupère depuis le cache la matrice de similarité ;
3. trouve l'indice de l'item cible ;
4. filtre les items selon le seuil de similarité et la popularité ;
5. exclut l'item cible de la liste ;
6. trie les items par score décroissant ;
7. affiche le top-N.

Le résultat contient :

- `item_id` ;
- `similarity_score` ;
- `popularity`.

Si aucun item ne respecte les filtres, l'application propose à l'utilisateur d'assouplir les critères.

### 8. Visualisation des recommandations

Après obtention d'une recommandation, un tableau de bord visuel peut être ouvert. Il affiche :

- un graphique en barres des scores de similarité ;
- une heatmap entre l'item cible et les items recommandés ;
- un radar comparant le profil des notes de l'item cible avec celui des items recommandés.

Ces graphiques aident l'utilisateur à interpréter les recommandations et à comprendre pourquoi certains items sont proches.

### 9. Cache et performance

Le projet utilise `st.cache_data` pour éviter les recalculs inutiles :

- les indicateurs d'exploration sont mis en cache ;
- la matrice de similarité est mise en cache selon le fichier, la signature du dataset, la métrique choisie et le pivot.

Une signature du dataset est calculée avec un hash afin d'invalider proprement le cache lorsque les données changent.

## Interfaces de l'application

### Accueil & importation

Cette page présente le projet et guide l'utilisateur en trois étapes :

1. importer ou saisir des données ;
2. mapper les colonnes ;
3. accéder automatiquement à la recommandation après validation.

Elle contient le mode CSV, le mode saisie manuelle, le mapping des colonnes et l'aperçu du jeu chargé.

### Exploration

Cette page joue le rôle de tableau de bord d'analyse exploratoire. Elle permet de vérifier la qualité et la structure du jeu de données avant de lancer les recommandations.

### Métrique de similarité

Cette page sert à sélectionner la méthode de calcul. Elle garde l'interface simple, tout en donnant une explication claire sur Cosinus et Pearson.

### Recommandation

Cette page est le coeur fonctionnel de l'application. Elle permet de paramétrer le filtrage, de choisir un item, de générer les recommandations et de visualiser les résultats.

## Parcours utilisateur

Le parcours principal est le suivant :

1. L'utilisateur lance l'application avec `streamlit run app.py`.
2. Il arrive sur la page **Accueil & importation**.
3. Il choisit un mode d'ingestion : fichier CSV ou saisie manuelle.
4. Il charge ses données ou utilise l'exemple fourni.
5. Il vérifie l'aperçu du tableau.
6. Il mappe les colonnes vers `user_id`, `item_id` et `rating`.
7. Il valide le mapping.
8. L'application enregistre les données standardisées en session et redirige vers la page **Recommandation**.
9. L'utilisateur peut aller sur **Exploration** pour analyser le dataset.
10. Il peut aller sur **Métrique de similarité** pour choisir Cosinus ou Pearson.
11. Sur **Recommandation**, il règle les filtres, choisit un item cible et clique sur **Obtenir les recommandations**.
12. Il consulte les items recommandés dans un tableau.
13. Il peut ouvrir le tableau de bord visuel pour interpréter les résultats.

## Choix techniques

### Séparation entre interface et logique métier

La logique de calcul est placée dans `core/`, sans dépendance à Streamlit. Cela rend le code plus propre, plus réutilisable et plus facile à tester.

### Données conservées en session

Les données importées sont stockées dans `st.session_state`. Elles ne sont pas sauvegardées sur disque par l'application. Ce choix limite les risques de persistance involontaire des données côté serveur.

### Similarité item-item

Le filtrage collaboratif choisi est orienté item-item. Ce choix est adapté à une interface où l'utilisateur sélectionne un item cible et souhaite obtenir des items proches.

### Visualisations Plotly

Plotly est utilisé pour produire des graphiques interactifs dans Streamlit : histogrammes, barres, heatmaps et radar.

### Tests automatisés

Le projet utilise `pytest` pour vérifier les modules principaux. La configuration du projet est présente dans `pyproject.toml`, avec également une configuration Ruff pour la qualité du code.

## Limites actuelles

Le projet est fonctionnel, mais certaines limites existent :

- les données restent en mémoire et ne sont pas persistées dans une base de données ;
- la recommandation dépend fortement de la densité du jeu de données ;
- les valeurs manquantes sont traitées simplement dans les similarités ;
- il n'y a pas encore de système d'authentification utilisateur ;
- l'application ne gère pas encore un historique multi-sessions ;
- l'évaluation avancée des modèles existe dans le code, mais elle n'est pas exposée comme page principale de l'interface.

## Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- ajouter une page d'évaluation des recommandations avec précision, couverture, diversité et biais de popularité ;
- permettre l'export direct des recommandations depuis l'interface ;
- ajouter une base de données pour conserver les datasets et les résultats ;
- améliorer la gestion des très grands fichiers ;
- ajouter un module d'explication détaillée pour chaque recommandation ;
- proposer d'autres métriques de similarité ;
- ajouter une authentification pour un usage réellement SaaS.

## Conclusion

Ijora est une application web complète de recommandation item-item. Elle couvre tout le parcours utilisateur : importation des données, mapping, validation, exploration, choix de métrique, génération de recommandations et visualisation des résultats.

Le projet met l'accent sur une architecture claire, une interface simple en français et une logique métier testable. Les fonctionnalités principales attendues pour un système de recommandation pédagogique sont présentes et organisées de manière cohérente.
