# Tableau de bord – Parc de stockage raccordé (RPT / RPD / RPD Enedis)

## Ouvrir

Télécharger le fichier HTML du tableau de bord depuis la canvas, puis l'ouvrir dans n'importe quel navigateur (double-clic, aucune installation ni serveur requis). La page embarque une photo des données réelles ODRÉ (synchronisée le 28/11/2026) : elle affiche donc des chiffres réels dans tous les contextes, y compris l'aperçu intégré. Ouverte dans un navigateur, elle se synchronise en plus automatiquement avec l'API. Le tableau de bord est aussi publié sur GitHub Pages : dépôt GitHub « Tableau-de-bord-BESS » → https://mb0102.github.io/Tableau-de-bord-BESS/

## Données et mise à jour

- Source : ODRÉ (opendata.reseaux-energies.fr), API Opendatasoft v2, « Registre national des installations de production et de stockage d'électricité » (filière *Stockage non hydraulique*, technologie **Batterie** uniquement), millésimes annuels 2017→2025 + registre courant.
- Photo de données réelle embarquée dans le fichier : même sans accès réseau, la page montre les vrais chiffres (badge « Photo ODRÉ du … »).
- Synchronisation live à chaque ouverture dans un navigateur : découverte automatique des jeux millésimés via le catalogue, puis export **installation par installation** (endpoint `exports/json`, ~930 lignes par millésime) et calcul de la métrique raccordée côté client. Nouvelle année publiée = apparaît sans modifier le fichier.
- Bouton « Actualiser » et rechargement automatique toutes les 24 h ; dernier état live conservé en cache localStorage.
- Classement réseau : gestionnaire RTE → RPT · Enedis → RPD Enedis · tout autre GRD → RPD autres GRD.
- Unités : puissance en kW (convertie en MW), énergie stockable en kWh.

## Filtres

- **Millésime** : frise des toutes les années disponibles ; les barres du graphique d'évolution sont aussi cliquables.
- **Catégorie réseau** : RPT / RPD Enedis / RPD autres GRD (cumulables).
- Les filtres se répercutent sur tous les KPI, le graphique d'évolution, le donut et le top régions.

## Puissance : une seule métrique, raccordée

Une seule métrique est affichée partout : la **puissance raccordée**, calculée en cascade **installation par installation** :

1. **`puismaxrac`** — puissance de raccordement en décharge (la capacité réelle au point de livraison, l'analogue de la puissance de production) ;
2. à défaut **`puismaxraccharge`** — raccordement en charge (quand les deux existent, elle est égale à la décharge dans la quasi-totalité des cas : ratio médian 1,000) ;
3. à défaut **`puismaxinstallee`** — en dernier recours uniquement.

Pourquoi ce choix (analyse menée sur les 931 batteries du registre courant + millésimes) :

- La puissance installée, bien que renseignée à 100 %, est **parfois fausse ou surestimante** : correction d'un facteur 6,5 entre deux millésimes (Boralex 14 MW → 2,16 MW), un site RTE à 153,65 MW installés pour 120 MW raccordés, de nombreux POD avec 2 à 10× d'écart. En cumul, elle surestime le parc raccordé d'environ 6 %.
- La raccordée en décharge est absente pour 40 batteries (337 MW, 14 % du parc : Grandpuits, Fortelet, Synthèse, Flins, outre-mer EDF-SEI…) alors que ces installations **sont raccordées** (dates de raccordement présentes) : la cascade récupère 21 d'entre elles via la charge, le reste via l'installée.
- Effet secondaire bénéfique : sur les anciens millésimes (2020-2021), l'installée était souvent vide pour les petits POD Enedis alors que le raccordement en charge était déclaré ; la cascade répare une sous-estimation de ces années-là (2020 : 12 MW → 87 MW ; 2021 : 145 → 303 MW).

Résultat 2026 : **2 305 MW** raccordés (RPT 991 MW · RPD Enedis 1 252 MW · autres GRD 62 MW), au lieu de 2 444 MW affichés avec l'ancienne métrique installée.

## Durée des batteries

- Bloc « Durée moyenne des batteries » : évolution année par année, et par catégorie réseau (RPT, RPD Enedis, RPD autres GRD), de la durée moyenne pondérée.
- Calcul : Σ énergie stockable (kWh) / Σ puissance raccordée (kW), moyenne pondérée par la puissance.
- **Gardes de robustesse, à deux niveaux** : (1) au niveau de chaque installation, toute énergie manifestement aberrante (donnant une durée > 8 h, ex. 724 MWh déclarés sur un POD de 1,25 MW) est écartée du calcul dès la construction des agrégats ; (2) un point n'est affiché que si le parc atteint au moins **100 MW** (les années 2017-2020, trop petites, sont donc exclues). Valeurs réelles vérifiées : 2021 : 0,95 h · 2022 : 0,82 h · 2023 : 0,87 h · 2024 : 0,91 h · 2025 : 1,10 h · 2026 : 1,39 h.
- La durée de l'année sélectionnée est rappelée par catégorie sous le graphique, avec la même règle (seuil 100 MW par catégorie) ; les filtres (catégories réseau) s'y appliquent aussi.
- Si le parc est insuffisant ou l'énergie stockable trop peu renseignée, le bloc affiche un message d'indisponibilité plutôt qu'un chiffre trompeur.

## Limites connues

- Le nombre d'installations est fiable si l'API expose un champ d'agrégation (`nombre_installations`) ; sinon il compte des lignes agrégées et sous-estime les installations de moins de 36 kW.
- L'agrégation s'appuie sur les libellés du champ `gestionnaire` : un renommage par l'ODRÉ (ex. « RTE ») modifierait le classement RPT/RPD.
- Pas de carte : les données régionales sont présentées en classement (top 7).
- Aperçu intégré sur mobile : l'app peut rendre l'aperçu à une largeur desktop puis le réduire visuellement. La page le détecte (largeur de rendu >> largeur d'écran) et se reformate alors en colonne unique avec un zoom adapté. Ouvrir le fichier téléchargé dans un navigateur reste l'expérience de référence.
