---
name: "Portif Bourse"
description: "Interface de suivi de portefeuille, claire et attentive aux données financières."
status: final
updated: 2026-11-26
colors:
  surface-base: '#F8F7F2'
  surface-raised: '#FFFFFF'
  surface-sunken: '#EFEEE8'
  ink-primary: '#06132D'
  ink-secondary: '#45516A'
  ink-muted: '#657086'
  border: '#D9DCE2'
  accent: '#056AEC'
  accent-secondary: '#007F8C'
  accent-secondary-text: '#00727C'
  positive: '#176B3A'
  negative: '#B42336'
  focus-ring: '#056AEC'
  surface-base-dark: '#030A18'
  surface-raised-dark: '#0B1629'
  surface-sunken-dark: '#071122'
  ink-primary-dark: '#FDFDFD'
  ink-secondary-dark: '#C3CDDC'
  ink-muted-dark: '#9AA8BC'
  border-dark: '#25334A'
  accent-dark: '#3BECFF'
  accent-secondary-dark: '#44E6F0'
  positive-dark: '#56D68B'
  negative-dark: '#FF7585'
  focus-ring-dark: '#3BECFF'
typography:
  page-title:
    fontFamily: "system-ui, sans-serif"
    fontSize: 1.75rem
    fontWeight: 650
    lineHeight: 1.2
  section-title:
    fontFamily: "system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.35
  body:
    fontFamily: "system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.5
  financial-value:
    fontFamily: "system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 550
    lineHeight: 1.4
  metadata:
    fontFamily: "system-ui, sans-serif"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.4
rounded:
  sm: 6px
  md: 10px
  lg: 14px
spacing:
  '1': 4px
  '2': 8px
  '3': 12px
  '4': 16px
  '5': 24px
  '6': 32px
  '7': 48px
components:
  primary-button:
    background-light: '{colors.accent}'
    foreground-light: '{colors.surface-raised}'
    background-dark: '{colors.accent-dark}'
    foreground-dark: '{colors.surface-base-dark}'
    radius: '{rounded.md}'
  portfolio-card:
    background-light: '{colors.surface-raised}'
    background-dark: '{colors.surface-raised-dark}'
    border-light: '{colors.border}'
    border-dark: '{colors.border-dark}'
    radius: '{rounded.lg}'
  positive-value:
    foreground-light: '{colors.positive}'
    foreground-dark: '{colors.positive-dark}'
  negative-value:
    foreground-light: '{colors.negative}'
    foreground-dark: '{colors.negative-dark}'
  focus-outline:
    color-light: '{colors.focus-ring}'
    color-dark: '{colors.focus-ring-dark}'
    width: 3px
    offset: 3px
---

## Brand & Style

Portif Bourse est un outil de consultation et de suivi. Son interface doit rendre les chiffres faciles à lire et les états du portefeuille faciles à comprendre. Le mode sombre est activé par défaut ; le mode clair est également pris en charge. Les couleurs vives signalent les actions et les données qui méritent l'attention, sans couvrir les grandes surfaces.

## Colors

- En mode clair, l'ivoire `{colors.surface-base}` est le fond général ; les surfaces élevées sont blanches.
- En mode sombre, le bleu nuit `{colors.surface-base-dark}` constitue le fond général et `{colors.surface-raised-dark}` distingue les cartes.
- Les textes principaux utilisent `{colors.ink-primary}` ou `{colors.ink-primary-dark}`. Les textes secondaires utilisent les tokens secondaires avec un contraste lisible sur chaque surface.
- Le bleu digital `{colors.accent}` et le cyan `{colors.accent-dark}` indiquent les actions primaires, les liens et les éléments de marque. La sarcelle et le turquoise sont des accents secondaires, réservés aux graphiques ou états non sémantiques.
- Sur fond ivoire, la sarcelle de référence `{colors.accent-secondary}` est réservée aux détails graphiques ; pour du texte, utiliser sa variante plus sombre `{colors.accent-secondary-text}` afin de conserver un contraste AA.
- Les hausses utilisent `{colors.positive}` / `{colors.positive-dark}` ; les baisses `{colors.negative}` / `{colors.negative-dark}`. Ces couleurs ne servent pas d'accents de marque. Les grands fonds restent neutres ; les variations sont également exprimées par un signe, un libellé ou une flèche.
- Les graphiques de composition utilisent les couleurs de marque. Le camembert inclut les liquidités comme catégorie distincte ; il n'utilise pas le vert et le rouge pour coder la performance.
- Ratios calculés sur les associations principales (seuil AA pour le texte courant : 4,5:1) :

  | Association | Contraste |
  |---|---:|
  | Texte principal clair `{colors.ink-primary}` sur ivoire `{colors.surface-base}` | 17,19:1 |
  | Texte secondaire clair `{colors.ink-secondary}` sur ivoire | 7,42:1 |
  | Texte atténué clair `{colors.ink-muted}` sur ivoire | 4,64:1 |
  | Accent bleu clair `{colors.accent}` sur ivoire | 4,57:1 |
  | Texte sarcelle `{colors.accent-secondary-text}` sur ivoire | 5,29:1 |
  | Focus bleu `{colors.focus-ring}` sur ivoire | 4,57:1 |
  | Hausse `{colors.positive}` / baisse `{colors.negative}` sur ivoire | 6,12:1 / 6,05:1 |
  | Texte blanc sur bouton bleu `{colors.accent}` | 4,91:1 |
  | Texte principal sombre `{colors.ink-primary-dark}` sur fond bleu nuit `{colors.surface-base-dark}` | 19,47:1 |
  | Texte secondaire sombre `{colors.ink-secondary-dark}` sur fond bleu nuit | 12,34:1 |
  | Accent cyan `{colors.accent-dark}` / turquoise `{colors.accent-secondary-dark}` sur fond bleu nuit | 13,79:1 / 13,03:1 |
  | Focus cyan `{colors.focus-ring-dark}` sur bleu nuit | 13,79:1 |
  | Hausse `{colors.positive-dark}` / baisse `{colors.negative-dark}` sur fond bleu nuit | 10,74:1 / 7,67:1 |

  Les associations de texte indiquées dépassent le seuil AA de 4,5:1. Le ratio concerne les valeurs exactes listées ; vérifier aussi les états réels des composants lors de l'implémentation.

## Typography

Utiliser une police système sans empattement pour une lecture rapide dans le navigateur. Les titres de page et de section établissent la hiérarchie ; les chiffres financiers restent alignés et suffisamment distincts du texte descriptif. Les montants gardent leur devise et leur précision métier. Les valeurs et libellés ne sont pas tronqués sans moyen d'accéder au contenu complet.

## Layout & Spacing

Utiliser une grille régulière de 4 à 48 px. Les groupes d'information proches utilisent les espacements courts ; les sections majeures sont séparées par 32 ou 48 px. L'expérience est responsive : sur PC, le résumé et le graphique s'affichent côte à côte au-dessus du tableau ; sur téléphone, la synthèse précède le tableau des positions, puis le graphique. La présentation des lignes de position sur petit écran reste à confirmer.

## Elevation & Depth

La hiérarchie vient d'abord des surfaces tonales et de l'espacement. Les cartes utilisent un fond légèrement distinct et une bordure discrète ; les ombres restent faibles et ne remplacent pas les contrastes.

## Shapes

Les contrôles utilisent des coins légèrement arrondis (`{rounded.sm}` à `{rounded.md}`) ; les cartes peuvent utiliser `{rounded.lg}`. Éviter les formes très pillées qui réduisent l'impression de précision d'un outil financier.

## Components

Les spines `DESIGN.md` et `EXPERIENCE.md` prévalent sur les maquettes en cas de divergence. Le tableau de bord est la seule surface maquetée ; les autres écrans sont décrits dans la spine d’expérience.

→ Aperçu du tableau de bord en mode sombre, PC et Android : [maquette HTML](mockups/portfolio-dashboard.html), [capture PC](mockups/portfolio-desktop.png), [capture Android](mockups/portfolio-android.png). Maquette de l'état vide du premier démarrage.

- **Bouton principal** — fond `{colors.accent}` en clair, `{colors.accent-dark}` en sombre ; texte à contraste élevé. Une action principale dominante par zone. Le focus clavier est visible.
- **Lien** — accent de marque, souligné au survol et visible au clavier. En clair, le texte sarcelle utilise `{colors.accent-secondary-text}`.
- **Synthèse du portefeuille** — surface élevée, titre descriptif, grande valeur actuelle, devise et indication de fraîcheur lorsque la donnée est ancienne.
- **Tableau des positions** — valeurs alignées, intitulés explicites, lignes séparées par `{colors.border}` / `{colors.border-dark}`. Les hausses et baisses suivent les règles sémantiques ci-dessus.
- **Carte de position mobile** — surface élevée, nom de l’instrument en tête, chaque valeur est précédée d’un libellé lisible ; bordures discrètes séparent les paires libellé-valeur.
- **Graphique de répartition** — couleurs de marque distinctes entre catégories, légende lisible et pourcentages accessibles hors du seul encodage couleur ; inclut les liquidités.
- **Graphique historique d’un instrument** — ligne de cours sur une surface neutre ; axes, périodes et valeurs utilisent du texte secondaire à contraste suffisant.
- **Indicateur de fraîcheur** — texte secondaire avec date explicite ; ne dépend pas d'une couleur seule et ne s'affiche que lorsqu'une donnée est ancienne ou indisponible.
- **Formulaire d’opération** — surface élevée, champs clairement séparés, libellés persistants, erreurs placées sous le champ concerné.
- **Configuration initiale** — mêmes règles visuelles que le formulaire d’opération, avec choix de devise et montant facultatif.
- **Résultat d’instrument** — ligne ou carte séparée par une bordure discrète, nom et ticker mis en évidence, marché et devise en texte secondaire.
- **Ligne de transaction** — date, type et montant hiérarchisés par typographie ; devise toujours accolée au montant.
- **Réglages du thème et de la devise** — commandes standard de formulaire dans une carte simple, avec choix sélectionné identifiable par texte et focus.
- **État vide** — icône secondaire et texte explicite ; aucun graphique neutre ne doit pouvoir être interprété comme une donnée.
- **Indicateur de focus clavier** — contour de 3 px avec 3 px de décalage autour du contrôle ciblé, bleu en mode clair et cyan en mode sombre selon `{components.focus-outline}`.

## Do's and Don'ts

- Faire du mode sombre le choix initial et proposer le mode clair.
- Garder les fonds majoritairement ivoire ou bleu nuit ; réserver les couleurs vives aux accents.
- Montrer le signe et la valeur, pas uniquement la couleur, pour toute performance.
- Ne pas employer vert/rouge comme palette de marque ou comme couleurs de grandes surfaces.
- Ne pas confondre la valeur actuelle estimée avec le montant investi initialement.
