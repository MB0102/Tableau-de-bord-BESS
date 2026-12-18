# Tableau de bord – Parc de stockage raccordé (RPT / RPD)

Le tableau de bord du parc raccordé tient dans un seul fichier HTML, avec **deux habillages** :

- **Version Tufte** (par défaut) : redesign selon les principes d'Edward Tufte (*The Visual Display of Quantitative Information*) ;
- **Version classique** (sombre) : le tableau de bord historique.

Le bouton en haut à droite (« Version classique » / « Version Tufte ») bascule entre les deux ; le choix est mémorisé (localStorage) et la sélection de millésime et de réseaux est conservée d'une version à l'autre. Les données, la métrique « puissance raccordée » et la synchronisation sont strictement identiques dans les deux habillages.

## Ce que change la version Tufte

- **Papier blanc, serif, encre minimale** : plus aucun dégradé, halo, ombre, bordure de panneau ou grille décorative. L'encre restante porte les données (VDQI, « Erase non-data-ink », p.105).
- **Chapeau en prose** : les chiffres clés du millésime sélectionné sont intégrés dans une phrase, complétés par une barre de proportion à étiquettes directes.
- **Supertable au lieu du donut** : la répartition par réseau (RPT / RPD Enedis / RPD autres GRD) est un tableau — réseau, MW, part, installations, durée — car « a table is nearly always better than a dumb pie chart » (VDQI p.56).
- **Lignes étiquetées au lieu d'aires empilées** : l'évolution pluriannuelle se lit en trois lignes fines, chacune étiquetée à son extrémité dans sa propre couleur ; plus de légende séparée (VDQI p.28 sq.).
- **Axes range-frame** : chaque axe s'arrête exactement aux bornes des données et n'affiche que le minimum et le maximum observés (VDQI pp.130–132).
- **Dot plot de Cleveland pour les régions** : position sur une échelle commune à base zéro, valeur directement sur le point.
- **Palette daltonienne** (rouge sombre / bleu / gris, jamais rouge-vert pour un contraste essentiel) et une couleur constante par catégorie réseau dans toute la page (VDQI p.183).

## Ouvrir

Télécharger le fichier HTML du tableau de bord, puis l'ouvrir dans n'importe quel navigateur (double-clic, aucune installation ni serveur requis). La page embarque une photo des données réelles ODRÉ (synchronisée le 28/11/2026) : elle affiche donc des chiffres réels dans tous les contextes. Ouverte dans un navigateur, elle se synchronise en plus automatiquement avec l'API. Le tableau de bord est publié sur GitHub Pages : https://mb0102.github.io/Tableau-de-bord-BESS/

## File d’attente avec stockage

La page autonome [file-attente.html](file-attente.html), également liée depuis l’accueil, présente la file d’attente Enedis des projets avec stockage au **30 septembre 2026** (publication du 20 octobre 2026) :

- deux cartes en small multiples pour la **BT estimée** et la **HTA estimée**, avec une échelle commune ;
- filtres par **filière** et par mesure (**MW** ou **affaires de raccordement**) ;
- détail au survol, au clic et au clavier, puis tableaux des filières et des 94 départements ;
- **12 997 affaires** et **4 906,8018 MW** au total, réconciliés avec le jeu national Enedis à 0,0006 MW près (arrondis).

Source : [répartition départementale historique de la file d’attente producteur](https://opendata.enedis.fr/datasets/repartition-de-la-file-dattente-producteur-par-departement-historique), Licence Ouverte 2.0. La source ne déclare pas la tension : les tranches ≤ 250 kW sont classées en BT estimée et celles > 250 kW en HTA estimée, en assimilant kW et kVA. Le compteur `FA_en_cours_nbr` approxime des sites/projets par des affaires de raccordement. La Corse (2A/2B), absente du jeu, est indiquée hors périmètre. Cette page embarque sa photo de données et ne se synchronise pas automatiquement.

## Données et mise à jour

- Source : ODRÉ (opendata.reseaux-energies.fr), API Opendatasoft v2, « Registre national des installations de production et de stockage d'électricité » (filière *Stockage non hydraulique*, technologie **Batterie** uniquement), millésimes annuels 2017→2025 + registre courant.
- Photo de données réelle embarquée dans le fichier : même sans accès réseau, la page montre les vrais chiffres.
- Synchronisation live à chaque ouverture dans un navigateur : découverte automatique des jeux millésimés via le catalogue, puis export **installation par installation** (endpoint `exports/json`) et calcul de la métrique raccordée côté client. Nouvelle année publiée = apparaît sans modifier le fichier.
- Bouton « Actualiser » et rechargement automatique toutes les 24 h ; dernier état live conservé en cache localStorage.
- Classement réseau : gestionnaire RTE → RPT · Enedis → RPD Enedis · tout autre GRD → RPD autres GRD.
- Unités : puissance en kW (convertie en MW), énergie stockable en kWh.

## Filtres

- **Millésime** : frise des toutes les années disponibles ; le graphique d'évolution est aussi cliquable année par année (dans les deux habillages).
- **Catégorie réseau** : RPT / RPD Enedis / RPD autres GRD (cumulables ; la dernière catégorie active ne peut pas être retirée).
- Les filtres se répercutent sur tous les chiffres et graphiques, quel que soit l'habillage choisi.

## Puissance : une seule métrique, raccordée

Une seule métrique est affichée partout : la **puissance raccordée**, calculée en cascade **installation par installation** :

1. **`puismaxrac`** — puissance de raccordement en décharge (la capacité réelle au point de livraison) ;
2. à défaut **`puismaxraccharge`** — raccordement en charge ;
3. à défaut **`puismaxinstallee`** — en dernier recours uniquement.

La puissance installée est parfois fausse ou surestimante (elle surestime le parc d'environ 6 % en cumul) ; la cascade récupère en revanche les installations raccordées sans `puismaxrac`. Résultat 2026 : **2 305 MW** raccordés (RPT 991 MW · RPD Enedis 1 252 MW · autres GRD 62 MW).

## Durée des batteries

- Évolution année par année et par catégorie réseau de la durée moyenne pondérée.
- Calcul : Σ énergie stockable (kWh) / Σ puissance raccordée (kW), moyenne pondérée par la puissance.
- **Gardes de robustesse** : toute énergie manifestement aberrante (durée > 8 h par agrégat) est écartée ; un point n'est affiché que si le parc atteint au moins **100 MW** (les années 2017-2020, trop petites, sont donc exclues).
- Si le parc est insuffisant ou l'énergie stockable trop peu renseignée, le bloc affiche un message d'indisponibilité plutôt qu'un chiffre trompeur.

## Limites connues

- Le nombre d'installations est fiable si l'API expose un champ d'agrégation (`nombre_installations`) ; sinon il compte des lignes agrégées et sous-estime les installations de moins de 36 kW.
- L'agrégation s'appuie sur les libellés du champ `gestionnaire` : un renommage par l'ODRÉ (ex. « RTE ») modifierait le classement RPT/RPD.
- Pas de carte dans le tableau de bord du parc raccordé : les données régionales y sont présentées en classement (top 7) ; la file d’attente dispose de sa propre page cartographique.
- La photo embarquée agrège par région et catégorie : appliquée ligne par ligne sur les données live, la garde « > 8 h » peut écarter légèrement d'autres points, d'où de possibles petites différences entre l'aperçu (photo) et le navigateur (live).
- Aperçu intégré sur mobile : l'app peut rendre l'aperçu à une largeur desktop puis le réduire visuellement ; la page le détecte et se reformate en colonne unique. Ouvrir le fichier téléchargé dans un navigateur reste l'expérience de référence.

