# Feuille de route DT — V2.1

Widget HTML autonome, en lecture seule, destiné à être publié sur GitHub Pages et intégré comme widget personnalisé dans Grist.

## Changement principal

Le bouton **Portefeuille des chantiers** donne désormais accès à **trois pages uniquement** :

1. **Bureau Archi & Ingénierie** : chantiers de la table Architecture, plus ceux d'Ingénierie si cette table existe dans le document.
2. **Bureau Construction SI-G** : chantiers de la table Lot_2.
3. **Bureau Lab & Innovation** : chantiers de la table Lab_Innovation.

Chaque page possède son **Ordre du jour** (écran d'accueil avec quatre indicateurs et quatre tableaux) et sa **roadmap**, avec des lignes regroupées par **Chantier Parent**.

Le tableau d'accueil conserve les rubriques : chantiers prioritaires, jalons dépassés, jalons à risque et alertes ouvertes. Chaque indicateur et chaque tableau propose un lien vers la roadmap filtrée. Le bouton **Retour à l'ordre du jour** permet de revenir au dashboard.

Cette V2.1 a été reconstituée à partir de la base HTML V1.8 disponible dans la conversation, le fichier V2.0 exact n'étant pas disponible comme fichier source dans la session. Le comportement principal du dashboard demandé en V2.0 a été réintégré et adapté aux exports actuels ; contrôler les détails spécifiques à votre V2.0 avant remplacement définitif.

## Tables Grist et identifiants par défaut

| Page / référentiel | Identifiant par défaut |
| --- | --- |
| Archi & Ingénierie / Architecture | `Architecture` |
| Archi & Ingénierie / Ingénierie facultative | découverte automatique si table `Ingenierie` présente |
| Construction SI-G | `Lot_2` |
| Lab & Innovation | `Lab_Innovation` |
| Chantiers centraux | `Chantiers` |
| Alertes | `Alertes` |

Le widget tente également de reconnaître les noms avec le préfixe `Referentiel_`. Si les identifiants réels diffèrent, renseignez-les dans **Menu → Sources Grist**, puis cliquez sur **Enregistrer et recharger**.

Les exports fournis pour cette livraison comportent : **39 lignes Architecture**, **75 lignes Lot_2** et **15 lignes Lab_Innovation**. Ils sont utilisés pour les tests, mais aucune donnée métier n'est embarquée dans `index.html`.

## Mise en place

1. Déposez `index.html` et `.nojekyll` à la racine de votre dépôt GitHub Pages. Le fichier `README.md` est facultatif pour Grist.
2. Publiez GitHub Pages ; dans Grist, indiquez l'URL de cette page comme URL de widget personnalisé.
3. Accordez au widget **Accès complet au document** (niveau requis par `grist.docApi.fetchTable` pour lire plusieurs tables). **Le code livré n'écrit aucune ligne dans Grist** ; il utilise seulement `listTables` et `fetchTable`.
4. Vérifiez les identifiants dans **Menu → Sources Grist** et actualisez. Si vous changez le HTML sous la même URL, utilisez `?v=2.1` (ou `&v=2.1` si un paramètre est déjà présent) pour contourner le cache.

Les noms techniques des colonnes exportées sont identifiés automatiquement, notamment : `Chantier Parent`, `Nom`, `Phase`, `Urgence`, `Responsable Projet`, `Date de début`, `Date de fin`, `Précision début`, `Précision fin`, `Nom du prochain jalon`, `Date du prochain jalon`, `Niveau de risque du prochain jalon`.

**Références Grist** : lorsque `Chantier Parent` est une référence numérique, le widget lit la table `Chantiers` et utilise sa colonne `Nom` pour retrouver le libellé. La même correspondance est appliquée à la colonne `Alertes.Chantier`.

## Lecture de l'ordre du jour

- **Total chantiers** : lignes opérationnelles du bureau affiché (une même ligne Architecture n'est pas comptée une deuxième fois dans la vue Ingénierie).
- **Prioritaires** : lignes dont `Urgence` est `Prioritaire`.
- **Jalons dépassés** : date du prochain jalon strictement antérieure à la date de référence.
- **Jalons à risque** : niveau renseigné comme `à risque`, `très à risque`, `élevé`, `critique`, etc.
- **Alertes levées / à traiter** : alertes non résolues de la table `Alertes` rattachées aux chantiers affichés.

Si aucun jalon ou aucun risque n'est renseigné, l'indicateur concerné affiche un **tiret**, pas un zéro trompeur. Si la table `Alertes` manque, elle est indiquée comme **non connectée**.

Les dates au mois ou à l'année conservent leur niveau de précision ; une date invalide n'est pas corrigée arbitrairement. Les dates de jalon sont attendues au jour. La date de référence est réglable depuis **Menu → Affichage**.

Les alertes rattachées au **chantier parent** apparaissent dans les fiches des chantiers de ce parent, conformément à leur portée au niveau du chantier central. Les alertes ciblant le nom exact d'un sous-chantier sont rapprochées directement.

## Aperçu local, sans connexion Grist

Ouvrez `index.html` en dehors de Grist, puis utilisez **Menu → Importer les CSV de test** :

- `Rýfýrentiel-Architecture-3(2).csv` pour Architecture ;
- `Rýfýrentiel-Lot_2.csv` pour Construction SI-G ;
- `Rýfýrentiel-Lab_Innovation-2.csv` pour Lab & Innovation.

Ces fichiers sont lus uniquement dans le navigateur. Les tests locaux ne vérifient pas les permissions réelles de votre document Grist.

## Contrôles réalisés

- Syntaxe JavaScript vérifiée avec Node 22.
- Navigation des **trois pages uniquement**, import CSV, indicateurs, filtres et lignes de la roadmap vérifiés dans Chromium.
- Comptages attendus obtenus : Architecture **39**, Construction **75**, Lab **15**.
- Test d'intégration simulé de l'API Grist avec `listTables`, `fetchTable`, références numériques vers `Chantiers` et une alerte liée.
- Ouverture au simple clic et retour de la roadmap vers l'Ordre du jour vérifiés.
- Vérification de l'affichage à 1440 px et 390 px ; aucun débordement horizontal de la page sur mobile.

**Limite** : l'intégration et les identifiants exacts des tables n'ont pas été vérifiés dans votre document Grist réel.
