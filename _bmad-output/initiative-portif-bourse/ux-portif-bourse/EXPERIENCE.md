---
name: "Portif Bourse"
status: final
sources:
  - ../initiative-portif-bourse.md
companions:
  - ../architecture-portif-bourse/architecture-portif-bourse.md
updated: 2026-11-26
---

# Portif Bourse — Parcours utilisateur

## Fondations

Application web adaptative, utilisée principalement dans Firefox ou Chrome sur PC, et également sur Android. Le système visuel est défini dans [DESIGN.md](DESIGN.md). Le mode sombre est activé par défaut ; le mode clair est disponible. L’application présente les informations du portefeuille sans recommander d’achat ou de vente.

## Architecture de l’information

| Écran | Accès | Rôle |
|---|---|---|
| Configuration initiale | Premier démarrage | Choisir la devise par défaut et saisir, facultativement, un apport initial de liquidités |
| Portefeuille | Ouverture de l’application | Valeur actuelle du portefeuille, liquidités, graphique de répartition et tableau des positions |
| Ajouter une opération | Action principale depuis le portefeuille | Ajouter un apport initial de liquidités ou enregistrer un achat |
| Transactions | Navigation depuis le portefeuille | Consulter les opérations enregistrées |
| Recherche d’instrument | Formulaire d’achat | Rechercher un ticker, examiner les informations de marché et choisir une correspondance |
| Détail d’un instrument | Sélection d’une position | Consulter le cours et l’historique du premier achat à aujourd’hui |
| Préférences | Navigation | Choisir la devise par défaut et le mode d’affichage |

Les intitulés et l’emplacement exacts de la navigation restent à confirmer. Sur ordinateur, le premier écran regroupe le résumé et le graphique côte à côte, puis le tableau des positions. Sur téléphone, la synthèse reste en haut, suivie du tableau des positions puis du graphique de répartition.

→ Maquette du tableau de bord à l’état vide : [version HTML](mockups/portfolio-dashboard.html), [capture PC](mockups/portfolio-desktop.png), [capture Android](mockups/portfolio-android.png). Les autres écrans sont spécifiés dans les tableaux, sans maquette dédiée.

## Ton et rédaction

Les textes de l’interface sont factuels, brefs et neutres. Employer les termes financiers de façon cohérente : portefeuille, liquidités, position, valeur actuelle, cours, date du dernier cours, performance. Indiquer la date des données anciennes et distinguer une donnée indisponible d’une valeur nulle. Ne pas suggérer de recommandation.

| À privilégier | À éviter |
|---|---|
| « Valeur actuelle estimée » | « Votre portefeuille vaut exactement… » |
| « Dernier cours connu au 24 nov. » | Masquer l’ancienneté d’un cours |
| « Hausse de 12,40 € (+3,2 %) » | Communiquer une performance uniquement par la couleur |
| « Aucun cours disponible » | Présenter une valeur manquante comme 0 € |

## Comportement des composants

| Composant | Écran | Règles de comportement |
|---|---|---|
| Synthèse du portefeuille | Portefeuille | Affiche la valeur actuelle totale estimée, liquidités comprises, dans la devise par défaut. Précise qu’elle repose sur les derniers cours et taux de change connus lorsque des positions existent. |
| Graphique de répartition | Portefeuille | Affiche le pourcentage de chaque position et des liquidités. Chaque segment possède une légende lisible avec son pourcentage et sa valeur ; aucune catégorie n’est indiquée uniquement par sa couleur. |
| Graphique historique d’un instrument | Détail d’un instrument | Représente l’évolution du cours depuis le premier achat jusqu’à aujourd’hui, avec des dates et valeurs consultables. |
| Tableau des positions | Portefeuille | Liste l’instrument, la quantité, le dernier cours connu, sa date, la valeur actuelle, le poids dans le portefeuille, le coût d’acquisition et la plus ou moins-value latente en montant et en pourcentage. Affiche le prix moyen recalculé après un achat. |
| Carte de position mobile | Portefeuille sur téléphone | Présente chaque position sous forme de carte avec un libellé textuel associé à chaque valeur : instrument, quantité, dernier cours, valeur, poids, coût d’acquisition et performance. Le focus et l’ordre de lecture suivent ces libellés. |
| Indicateur de fraîcheur | Synthèse et position | Indique la date du dernier cours lorsque celui-ci date de plus de deux jours ouvrés de marché. Signale explicitement les cours manquants ou indisponibles. |
| Formulaire d’opération | Ajouter une opération | Distingue l’apport de liquidités de l’achat. Pour un achat, recueille la place boursière, la recherche et le choix du ticker, la quantité, le prix unitaire et la date. Si la devise est étrangère, affiche la devise d’origine et le montant converti dans la devise par défaut. |
| Résultat d’instrument | Recherche d’instrument | Affiche assez d’informations d’identification (nom, ticker, place, type et devise de cotation) pour distinguer les résultats avant d’en choisir un. |
| Ligne de transaction | Transactions | Affiche le type d’opération, l’instrument ou les liquidités, la date, le montant et la devise d’origine. Pour une opération en devise étrangère, affiche aussi le montant converti. |
| Réglages du thème et de la devise | Préférences | Permet de changer le mode d’affichage et la devise par défaut sans modifier les montants d’origine conservés pour les transactions. |
| Bouton principal | Toutes les vues | Identifie explicitement l’action principale et son focus clavier reste visible. |
| Lien | Navigation et tableaux | Possède un libellé explicite, un focus visible et ne dépend pas uniquement de sa couleur pour être identifiable. |
| État vide | Portefeuille, transactions, historique | Explique l’absence de contenu et indique l’action suivante quand elle existe ; ne présente aucune donnée fictive. |
| Indicateur de focus clavier | Toutes les vues | Rend visible l’élément interactif ciblé au clavier sans déplacer le contenu ni dépendre de la couleur seule. |

## États de l’interface

| État | Écran | Traitement |
|---|---|---|
| Configuration initiale | Premier démarrage | Demande la devise par défaut ; l’apport initial est facultatif. Si le montant est omis, les liquidités restent à zéro. |
| Première utilisation / portefeuille vide | Portefeuille | Indique qu’aucune position n’existe et propose l’action prise en charge suivante : apporter des liquidités ou enregistrer un achat. N’affiche pas de valeurs fictives. |
| Chargement | Portefeuille, recherche | Préserve la structure de l’écran avec des indicateurs de chargement explicites ; ne laisse pas croire que le solde est nul. |
| Cours indisponible | Position, portefeuille | Signale que la valeur ne peut pas être calculée et conserve visibles la quantité et le coût d’acquisition ; ne remplace jamais silencieusement l’absence de cours par zéro. |
| Cours ancien | Position, portefeuille | Utilise la dernière valeur connue et en affiche la date lorsqu’elle date de plus de deux jours ouvrés de marché. |
| Échec des données de marché | Portefeuille, recherche | Préserve les observations en cache si elles existent, indique que l’actualisation a échoué et propose de réessayer. |
| Aucun résultat de recherche | Recherche d’instrument | Indique qu’aucun instrument ne correspond et permet de modifier la recherche. |
| Chargement ou échec de recherche | Recherche d’instrument | Signale le chargement ; en cas d’échec du fournisseur, indique que les résultats n’ont pas pu être récupérés et permet de réessayer. |
| Erreur de validation | Formulaire d’opération | Affiche le problème près du champ concerné, conserve les valeurs saisies et indique comment le corriger. |
| Liquidités insuffisantes | Formulaire d’achat | Explique avant l’enregistrement que le solde dérivé des liquidités est insuffisant ; la règle exacte reste soumise à la décision métier définie dans l’initiative ou l’implémentation. |
| Échec de l’enregistrement | Formulaire d’opération | Conserve les données saisies, indique que l’opération n’a pas été enregistrée et permet de réessayer sans laisser croire qu’elle a réussi. |
| Hors ligne | Portefeuille et formulaires | Distingue les valeurs en cache des données en direct. Ne confirme pas l’enregistrement d’une opération sans confirmation de la persistance. |
| Historique indisponible | Détail d’un instrument | Préserve l’historique stocké s’il existe ; sinon explique qu’aucun historique n’est disponible et permet de réessayer plus tard. Les cours déjà récupérés restent consultables lors des sessions suivantes. |
| Transactions vides | Transactions | Indique qu’aucune transaction n’est enregistrée et renvoie vers l’ajout d’un apport ou d’un achat. |
| Échec d’enregistrement des préférences | Préférences | Conserve la préférence précédente, indique que le changement n’a pas été appliqué et permet de réessayer. |
| Chargement ou échec de chargement | Transactions, Préférences | Signale le chargement ; en cas d’échec, indique que les informations n’ont pas pu être récupérées et permet de réessayer. |

## Interactions

- Chaque contrôle possède un libellé explicite et un focus visible ; toutes les actions sont accessibles au clavier.
- Les résultats de recherche sont sélectionnables au clavier et au toucher. Le choix d’un instrument est explicite avant l’envoi des détails de l’achat.
- Après une opération réussie, afficher une confirmation concise de l’instrument, de la quantité, de la date et du montant, puis actualiser la vue dérivée du portefeuille.
- Le tri et le filtrage du tableau des positions ne sont pas encore spécifiés ; ne pas les considérer comme requis pour la V1.
- La V1 ne comprend pas d’interactions pour les ventes, les retraits, les dividendes, les frais, la répartition sectorielle ou les conseils d’investissement.

## Accessibilité

- Viser le niveau AA de WCAG 2.2 pour le contraste du texte et des contrôles dans les deux thèmes.
- Exprimer les variations avec du texte et des signes en plus de la couleur ; fournir une légende et des valeurs textuelles accessibles pour les segments du graphique.
- Rendre les cibles interactives utilisables au clavier, à la souris et au toucher ; conserver un focus visible qui suit l’ordre de lecture.
- Utiliser des en-têtes de tableau sémantiques. Sur mobile, toute autre présentation conserve les mêmes libellés et relations entre données.
- Sur téléphone, chaque position apparaît sous forme d’une carte structurée en paires de libellé et de valeur ; l’ordre de lecture suit cet ordre. Sur ordinateur, utiliser un tableau sémantique avec en-têtes associés aux cellules.
- Associer les erreurs de formulaire aux champs concernés et les annoncer aux technologies d’assistance. Annoncer les changements d’état, comme la réussite d’un enregistrement ou l’actualisation des données, sans déplacer le focus.
- Respecter le zoom du navigateur et l’agrandissement du texte sur Android ; les actions principales ne doivent pas nécessiter de défilement horizontal.

## Adaptation aux écrans et plateformes

| Contexte | Comportement |
|---|---|
| Navigateur sur PC (usage principal) | La synthèse, le graphique de répartition et le tableau des positions composent un tableau de bord cohérent. Le tableau est la vue détaillée principale. |
| Navigateur Android (usage secondaire) | Conserve les mêmes informations et actions dans une mise en page étroite. Après la synthèse, affiche le tableau des positions avant le graphique de répartition. La transformation des lignes du tableau reste à préciser pour les positions réelles. |
| Firefox / Chrome | S’appuie sur les conventions natives du navigateur pour le focus, les formulaires et le clavier ; aucun comportement propre à un navigateur n’est requis. |

## Parcours clés

### Parcours 1 — Consulter le portefeuille (prénom du protagoniste illustratif)

Exigences couvertes : R3, R4, R10, R11, R16.

1. Alex ouvre Portif Bourse dans un navigateur sur ordinateur.
2. La synthèse affiche la valeur actuelle estimée dans la devise par défaut, liquidités comprises.
3. Le graphique de répartition montre les positions et les liquidités sous forme de pourcentages légendés.
4. Alex parcourt le tableau pour consulter les quantités, les derniers cours connus, les valeurs, le poids des positions, les coûts d’acquisition et les performances latentes en montant et en pourcentage.
5. Si un cours est ancien ou indisponible, sa date ou son état manquant apparaît près de la valeur concernée.
6. **Point culminant :** Alex comprend la composition actuelle du portefeuille et la fraîcheur de son évaluation, sans la confondre avec le montant initial investi ni recevoir de recommandation d’achat ou de vente.

En cas d’échec de l’actualisation des données de marché, Alex voit que les données affichées proviennent du dernier historique conservé et peut réessayer ; aucune valeur manquante n’est présentée comme zéro.

### Parcours 2 — Enregistrer un achat (prénom du protagoniste illustratif)

Exigences couvertes : R1, R7, R8, R9, R13, R14, R15.

1. Alex ouvre le formulaire d’ajout d’opération depuis le portefeuille.
2. Alex choisit une place boursière parmi Euronext Paris, Xetra, Borsa Italiana, London Stock Exchange, NYSE et Nasdaq, puis recherche un ticker.
3. Alex compare les informations des instruments trouvés et choisit la correspondance voulue.
4. Alex saisit la quantité, le prix unitaire et la date de l’opération ; si nécessaire, le formulaire conserve la devise d’origine et indique le taux historique appliqué à la date de l’opération ainsi que le montant converti.
5. L’application valide les données requises et les liquidités dérivées disponibles selon la règle métier retenue.
6. Alex confirme l’achat.
7. **Point culminant :** une confirmation atteste l’enregistrement de l’achat ; la quantité, le prix moyen recalculé et le solde de liquidités dérivé sont visibles dans le portefeuille. L’opération apparaît aussi dans l’historique des transactions.

En cas d’échec de l’enregistrement, le formulaire conserve les valeurs saisies et indique clairement que la transaction n’a pas été enregistrée. Si la recherche ne trouve aucun instrument, Alex peut la modifier sans perdre les autres données du formulaire.

### Parcours 3 — Configurer le portefeuille (prénom du protagoniste illustratif)

Exigence couverte : R6.

1. Au premier démarrage, Alex choisit EUR ou USD comme devise par défaut.
2. Alex peut saisir un apport initial de liquidités ou laisser le montant vide.
3. **Point culminant :** l’application ouvre le portefeuille dans la devise choisie ; si aucun montant n’a été saisi, les liquidités affichent zéro.

### Parcours 4 — Consulter l’historique d’un instrument (prénom du protagoniste illustratif)

Exigences couvertes : R2, R12.

1. Alex sélectionne une position depuis le portefeuille.
2. L’écran de détail présente l’évolution du cours depuis le premier achat jusqu’à aujourd’hui.
3. Lors d’une visite ultérieure, les historiques de cours et de taux de change déjà récupérés sont conservés et réutilisés automatiquement pour l’évolution et les conversions.
4. **Point culminant :** Alex peut consulter l’évolution de la valeur dans le temps, avec les dates et les cours correspondants.

## Décisions UX encore ouvertes

- Présentation des lignes de positions réelles sur mobile ; chaque donnée conserve son libellé textuel comme défini dans « Carte de position mobile ».
- Présence éventuelle du tri ou du filtrage dans le tableau pour la V1.
- Emplacement et libellés définitifs de la navigation.
- Textes définitifs et présentation exacte de la fraîcheur des cours.
