# Revue d’accessibilité — Portif Bourse

Périmètre : `DESIGN.md`, `EXPERIENCE.md`, maquette `.working/key-portfolio.html` et captures PC / Android. Évaluation de conception, pas un audit d’implémentation.

## Résultat

La palette est globalement lisible dans les combinaisons de texte testées. La règle de couleur seule, les noms de colonnes sémantiques sur ordinateur, les états vides explicites et les grandes cibles d’action sont bien pris en compte. **Un point empêche encore de considérer l’accessibilité mobile du tableau comme réglée : la maquette ne montre pas comment les cellules d’une position réelle gardent leur association avec les intitulés à 390 px.**

## Points bloquants avant de figer le contrat mobile

1. **Tableau mobile avec des positions réelles non spécifié** — `EXPERIENCE.md`, « Adaptation aux écrans et plateformes » ; `.working/key-portfolio.html`, règle `@media(max-width:640px)`.
   - La maquette masque les `<thead>` sur téléphone (`thead{display:none}`) et ne définit pas d’alternative pour les six colonnes d’une ligne réelle. L’état vide masque ce problème dans la capture ; lorsque des positions existent, les valeurs risquent d’être visuellement compressées et leurs intitulés absents à l’écran.
   - **À décider avant implémentation :** conserver un tableau sémantique avec défilement horizontal annoncé et utilisable, ou transformer chaque position en groupe mobile où chaque valeur conserve son libellé (par exemple Instrument, Quantité, Dernier cours, Valeur, Coût, Plus/moins-value). Vérifier que les en-têtes restent associés aux cellules pour lecteur d’écran.

## Améliorations recommandées

1. **Rendre l’état vide du graphique visuellement non ambigu** — `.working/key-portfolio.html`, `.ring` et `.chart-empty`.
   - Le cercle monochrome complet ressemble à un segment occupant 100 % alors qu’aucune répartition n’existe. Le libellé accessible dit qu’il n’y a rien à afficher, mais le dessin peut tout de même être interprété comme une donnée.
   - Remplacer le cercle par une illustration ou un contour de remplissage neutre explicitement présenté comme état vide, ou retirer le graphique décoratif jusqu’à ce qu’il y ait des positions ou des liquidités à répartir. Garder la phrase d’état vide et le libellé accessible synchronisés.

2. **Rendre le focus clavier explicite dans le contrat visuel** — `DESIGN.md`, « Components » ; `.working/key-portfolio.html`, styles des liens et boutons.
   - Aucun style `:focus-visible` dédié n’est défini. Les navigateurs fourniront généralement un indicateur natif, mais son apparence et son contraste ne sont pas contractualisés sur les cartes sombres et le bouton cyan.
   - Ajouter un token ou une règle de focus-visible (contour cyan en sombre, bleu en clair, avec décalage suffisant) et garder l’indicateur visible sur navigation, actions, réglages et contrôles de recherche.

3. **Éviter le message de cours dans l’état sans position** — `.working/key-portfolio.html`, `.delta` sous « Valeur actuelle estimée ».
   - Dans l’état vide, « À partir des derniers cours connus » suggère que la valeur zéro a été calculée à partir de cotations, alors qu’aucun actif n’est détenu. La note de pied de page laisse entendre la même chose.
   - Masquer les mentions de cours dans ce cas et afficher uniquement le solde de zéro et l’absence de positions. Quand des actifs existent, garder la date des cours et l’étiquette de valeur estimée.

## Contrastes vérifiés

Seuil AA visé pour le texte courant : 4,5:1. Les ratios notés dans `DESIGN.md` pour les fonds de base dépassent ce seuil : texte principal/secondaire/atténué clair (17,19 / 7,42 / 4,64), accent bleu clair (4,57), hausse/baisse claires (6,12 / 6,05), et textes principaux/secondaires, accents cyan/turquoise et hausse/baisse sombres (7,67 à 19,47). Le texte blanc sur bouton bleu donne 4,91:1 ; le texte bleu nuit sur bouton cyan 13,79:1.

Exception correctement relevée dans `DESIGN.md` : `{colors.accent-secondary}` `#007F8C` sur ivoire donne 4,43:1, juste sous AA pour du texte courant. L’usage graphique reste lisible comme élément non textuel ; `{colors.accent-secondary-text}` `#00727C` fournit 5,29:1 pour les liens ou libellés sarcelle. Les valeurs de hausse et de baisse sont prévues avec des signes ou libellés, en complément de la couleur.

## Éléments satisfaisants

- Le mode sombre et les couleurs de hausse / baisse ont un contraste élevé ; les documents demandent signes, libellés et légendes, pas un encodage par couleur seule.
- La navigation de la maquette utilise des liens nommés, l’élément actif a `aria-current="page"`, la page a une zone principale et le tableau dispose de véritables en-têtes de colonnes sur ordinateur.
- Les cibles principales sont des boutons et l’ordre de lecture suit le contenu. L’interface conserve les mêmes informations dans l’ordre mobile confirmé : synthèse, positions, graphique.
- L’état vide n’invente pas de positions ou de cours ; le solde initial à zéro correspond à l’initiative.
