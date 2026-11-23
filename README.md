# Feuille de route DT — V1.9 (retour à la roadmap V1.8)

Widget **Grist en lecture seule**, destiné à être publié sur **GitHub Pages**. Cette version est fondée sur la V1.8 : **pas de dashboard**, **pas de gestion des alertes** et **pas de lecture de la table centrale `Chantiers`**.

## Publication

Publier `index.html` et `.nojekyll` à la racine du dossier GitHub Pages, avec ce README si souhaité. Aucune compilation n'est nécessaire. Après remplacement du HTML, actualiser le paramètre d'URL du widget vers `?v=1.9` (ou `&v=1.9` lorsqu'il existe déjà d'autres paramètres).

## Portefeuille : trois pages, trois tables opérationnelles

| Page du portefeuille | Table Grist par défaut | Lignes dans les exports de test |
| --- | --- | ---: |
| Bureau Archi & Ingénierie | `Architecture` | 39 |
| Bureau Construction SI-G | `Lot_2` | 75 |
| Bureau Lab & Innovation | `Lab_Innovation` | 15 |

**Important :** « Archi & Ingénierie » est ici le nom de la page du portefeuille. **Seule la table Architecture est lue pour cette page** : aucune quatrième table Ingénierie n'est chargée. Les trois pages affichent directement la roadmap (aucune page de dashboard).

Le widget essaie de reconnaître aussi les identifiants `Referentiel_Architecture`, `Referentiel_Lot_2` et `Referentiel_Lab_Innovation`, ainsi que leurs variantes. Si les identifiants sont différents, utiliser **Menu → Sources Grist** pour les renseigner exactement. Les valeurs enregistrées sont locales au navigateur, par `instance` d'URL.

## Permissions

Avec un widget personnalisé Grist, accepter **Accès complet** (`requiredAccess: 'full'`) pour permettre `grist.docApi.listTables()` et `grist.docApi.fetchTable()` sur trois tables. Le code fourni **ne modifie aucune table** et n'utilise aucune action d'écriture. Si l'accès est refusé, les trois pages ne peuvent pas être alimentées automatiquement.

## Présentation et navigation

- La **roadmap complète** du bureau sélectionné est affichée, sans passer par un dashboard et sans charger de chantiers fictifs.
- La colonne **Chantier Parent** provenant de la table opérationnelle sert de **séparateur visuel** entre les lignes. Elle ne provoque aucune lecture ou agrégation depuis une table centrale.
- Le bouton **Portefeuille des chantiers** ne comporte **que trois entrées**, une par bureau.
- Les boutons **← / Groupe suivant →** parcourent les séparateurs du bureau actif et les raccourcis Page précédente / Page suivante restent disponibles.
- Le **prochain jalon**, sa date et son niveau de risque restent visibles sur les lignes lorsqu'ils sont renseignés ; les losanges indiquent leur position dans le calendrier.
- Cliquer sur une ligne (nom, barre ou fond de ligne) ouvre sa fiche au **clic simple**. Un double-clic rapide ne la referme pas accidentellement.
- Les **couleurs V1.8** sont conservées : bleu (Mineur), jaune translucide (Intermédiaire), framboise translucide (Prioritaire) et gris bleuté (À qualifier).
- La recherche, les filtres, l'affichage, l'actualisation, l'export SVG et l'impression restent dans le menu de la V1.8 ; les filtres sont réinitialisés lors du passage à un autre bureau.

## Colonnes attendues dans chacune des trois tables

La source doit comporter `Nom`, et, pour obtenir toute la présentation, les colonnes suivantes (reconnues aussi via leurs identifiants techniques usuels) :

`Chantier Parent`, `Dépendance directions`, `Phase`, `Urgence`, `Responsable Projet`, `Commentaires`, `Date de début`, `Précision début`, `Date de fin`, `Précision fin`, `Ordre`, `Nom du prochain jalon`, `Date du prochain jalon`, `Niveau de risque du prochain jalon`.

Les champs absents ne sont pas inventés : dates et jalons vides restent à préciser. Les dates au mois ou à l'année gardent leur précision, et les barres hachurées signalent la précision annuelle.

**Attention si `Chantier Parent` est une colonne de type Référence Grist :** `fetchTable()` peut fournir l'identifiant numérique du chantier parent au lieu de son intitulé. Sans lire la table centrale, le widget ne peut pas convertir cet identifiant en nom. Il affichera alors « Référence #… » et un avertissement. Pour conserver de vrais libellés tout en ne lisant que les trois tables opérationnelles, ajouter dans chacune une colonne texte d'affichage telle que **`Libellé chantier parent`** : le widget la privilégie automatiquement si elle existe. Si l'on utilise une référence vers Chantiers dans Grist, cette colonne peut être une formule de présentation qui récupère le nom ; cela ne nécessite pas de lire la table Chantiers depuis le widget.

## Aperçu hors Grist

Ouvrir `index.html` directement dans un navigateur : sélectionner un bureau, puis **Menu → Ouvrir un CSV local** pour charger son export. Le CSV est lu dans le navigateur ; aucune donnée n'est intégrée au fichier HTML ou envoyée vers un serveur par cette fonction.

## Vérifications

- Syntaxe validée pour les deux blocs JavaScript.
- Tests Chromium avec **simulation de l'API Grist** sur les trois exports : 39 / 75 / 15 lignes, exactement trois pages de portefeuille, navigation, recherche, filtres, ouverture de fiche, protection contre la fermeture immédiate, paramètres des sources.
- **72 contrôles d'interface réussis** sur les formats **1440 × 900, 760 × 880 et 390 × 844**, plus des tests ciblés sur les trois lectures Grist, l'import CSV local, les jalons et le cas des références numériques.
- Ces essais ne remplacent pas un test final dans ton document Grist réel, notamment pour les types de colonnes et les permissions.

Cette archive ne contient **aucune donnée métier** : ni CSV réel, ni alerte, ni table de chantiers centraux.
