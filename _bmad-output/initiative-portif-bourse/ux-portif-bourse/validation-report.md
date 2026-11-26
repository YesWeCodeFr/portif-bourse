# Rapport de validation UX — Portif Bourse

- **DESIGN.md :** `DESIGN.md`
- **EXPERIENCE.md :** `EXPERIENCE.md`
- **Exécuté le :** 2026-11-26
- **Revues sources :** `review-rubric.md`, `review-accessibility.md`

## Résultat général

Les revues initiales ont relevé des lacunes de couverture des exigences, des états, de cohérence entre les composants et d’accessibilité mobile. Les documents et la maquette ont été révisés pour couvrir les parcours manquants, aligner les composants, expliciter les états et définir les cartes de positions sur téléphone. Aucun point bloquant connu ne reste après ces corrections. Les choix mineurs de navigation et de copie restent à affiner au moment de l’implémentation.

## Verdicts des catégories

- Couverture des parcours — initialement thin ; exigences R1–R16 désormais rattachées aux surfaces, composants ou parcours concernés.
- Complétude des tokens — adequate ; variantes clair/sombre et contraste du focus documentés.
- Couverture des composants — initialement broken ; composants visuels et comportementaux harmonisés dans les deux spines.
- Couverture des états — initialement thin ; états de configuration initiale, recherche, transactions et préférences ajoutés.
- Références visuelles — adequate ; maquette acceptée promue dans `mockups/`, précédence des spines explicitée.
- Concision et précision — adequate ; pas de modification requise.
- Cohérence avec l’initiative — initialement thin ; parcours référencés par IDs d’exigences et composants normalisés.
- Forme des documents — adequate ; titres anglais de DESIGN.md conservés conformément au plan canonique du skill.

## Constats initiaux, classés par sévérité et traités

### Élevé (2, résolus)

- Couverture des exigences dans les parcours : ajout des parcours de configuration initiale et d’historique d’instrument, des places boursières V1, du prix moyen, des performances en pourcentage, des conversions et des historiques persistés.
- Cohérence des composants : mêmes noms et règles visuelles/comportementales ajoutés aux deux documents.

### Moyen (5, résolus)

- Échec de rafraîchissement des cours : résultat visible et possibilité de réessayer documentés.
- Tokens dépendant du thème : les composants concernés portent désormais leurs variantes claire et sombre.
- États Transactions, Préférences et recherche : états vides, chargement et échec ajoutés.
- Maquette et précédence des contrats : maquette acceptée promue ; les spines prévalent en cas de divergence.
- Correspondance exigences/parcours : IDs R cités ; composants harmonisés.

### Faible (4, résolus ou conservés comme convention)

- Ratios des associations de focus et d’états : ajoutés au tableau de contraste.
- Configuration de première utilisation : devise et apport initial facultatif ajoutés au parcours R6.
- Protagoniste illustratif : conservé explicitement comme exemple, faute de persona fournie.
- Titres canoniques anglais de DESIGN.md : conservés selon la convention structurelle du skill ; le contenu reste en français.

## Revue accessibilité

- Le tableau mobile est spécifié comme cartes avec libellés textuels associés à chaque valeur ; le tableau sémantique reste utilisé sur PC.
- Le graphique vide ne dessine plus de cercle ressemblant à une répartition réelle.
- Le focus clavier est visible, avec contour bleu en clair et cyan en sombre.
- Le message sur les derniers cours n’apparaît plus dans le portefeuille vide.
- Les combinaisons textuelles testées respectent AA ; la sarcelle de référence `#007F8C` reste réservée au graphisme sur ivoire et sa variante textuelle `#00727C` est documentée.

## Références

- Maquette : `mockups/portfolio-dashboard.html`
- Captures : `mockups/portfolio-desktop.png`, `mockups/portfolio-android.png`
- Revue rubric : `review-rubric.md`
- Revue accessibilité : `review-accessibility.md`
