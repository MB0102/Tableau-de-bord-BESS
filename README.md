# Tableau de bord – Parc de stockage raccordé (RPT / RPD / RPD Enedis)

## Ouvrir

Télécharger le fichier HTML du tableau de bord depuis la canvas, puis l'ouvrir dans n'importe quel navigateur (double-clic, aucune installation ni serveur requis). La page embarque une photo des données réelles ODRÉ (synchronisée le 27/11/2026) : elle affiche donc des chiffres réels dans tous les contextes, y compris l'aperçu intégré. Ouverte dans un navigateur, elle se synchronise en plus automatiquement avec l'API.

## Données et mise à jour

- Source : ODRÉ (opendata.reseaux-energies.fr), API Opendatasoft v2, « Registre national des installations de production et de stockage d'électricité » (filière *Stockage non hydraulique*, technologie **Batterie** uniquement), millésimes annuels 2017→2025 + registre courant.
- Photo de données réelle embarquée dans le fichier : même sans accès réseau, la page montre les vrais chiffres (badge « Photo ODRÉ du … »).
- Synchronisation live à chaque ouverture dans un navigateur : découverte automatique des jeux millésimés via le catalogue, puis agrégation par région × gestionnaire (le registre n'est jamais téléchargé en entier). Nouvelle année publiée = apparaît sans modifier le fichier.
- Bouton « Actualiser » et rechargement automatique toutes les 24 h ; dernier état live conservé en cache localStorage.
- Classement réseau : gestionnaire RTE → RPT · Enedis → RPD Enedis · tout autre GRD → RPD autres GRD.
- Unités : puissance en kW (convertie en MW), énergie stockable en kWh.

## Filtres

- **Millésime** : frise des toutes les années disponibles ; les barres du graphique d'évolution sont aussi cliquables.
- **Catégorie réseau** : RPT / RPD Enedis / RPD autres GRD (cumulables).
- Les filtres se répercutent sur tous les KPI, le graphique d'évolution, le donut et le top régions.

## Puissance : une seule métrique, installée

Une seule métrique est affichée partout : la **puissance installée** (Σ `puismaxinstallee`). Le registre expose en réalité plusieurs colonnes de puissance non cohérentes entre elles : installée ≠ raccordée sur ~14 % des lignes, raccordée non renseignée sur ~4 % des installations (dont plusieurs grosses batteries), charge absente sur ~10 %. La puissance installée est la seule colonne renseignée pour 100 % des installations : c'est la métrique la plus robuste, et la plus stable dans le temps. Les autres colonnes ont été retirées de l'interface pour éviter toute confusion.

## Durée des batteries

- Bloc « Durée moyenne des batteries » : évolution année par année, et par catégorie réseau (RPT, RPD Enedis, RPD autres GRD), de la durée moyenne pondérée.
- Calcul : Σ énergie stockable (kWh) / Σ puissance installée (kW), moyenne pondérée par la puissance.
- **Gardes de robustesse** : un point n'est affiché que si le parc atteint au moins **100 MW** (les petites années 2017-2020, aux données très incomplètes, sont donc exclues), et les agrégats de durée manifestement aberrante (**> 8 h**) sont écartés. Valeurs réelles vérifiées : 2021 : 1,79 h · 2022 : 1,10 h · 2023 : 0,98 h · 2024 : 1,01 h · 2025 : 1,16 h · 2026 : 1,40 h.
- La durée de l'année sélectionnée est rappelée par catégorie sous le graphique, avec la même règle (seuil 100 MW par catégorie) ; les filtres (catégories réseau) s'y appliquent aussi.
- Si le parc est insuffisant ou l'énergie stockable trop peu renseignée, le bloc affiche un message d'indisponibilité plutôt qu'un chiffre trompeur.

## Limites connues

- Le nombre d'installations est fiable si l'API expose un champ d'agrégation (`nombre_installations`) ; sinon il compte des lignes agrégées et sous-estime les installations de moins de 36 kW.
- L'agrégation s'appuie sur les libellés du champ `gestionnaire` : un renommage par l'ODRÉ (ex. « RTE ») modifierait le classement RPT/RPD.
- Pas de carte : les données régionales sont présentées en classement (top 7).
- Aperçu intégré sur mobile : l'app peut rendre l'aperçu à une largeur desktop puis le réduire visuellement. La page le détecte (largeur de rendu >> largeur d'écran) et se reformate alors en colonne unique avec un zoom adapté. Ouvrir le fichier téléchargé dans un navigateur reste l'expérience de référence.
