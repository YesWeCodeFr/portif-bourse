# Spine Pair Review — Portif Bourse

## Overall verdict

The pair communicates the accepted visual direction and dashboard layout well enough to review, but it is not yet a complete implementation contract. Several initiative requirements have no corresponding journey or screen, and the component and state specifications do not yet line up across both spines.

## 1. Flow coverage — thin

Checked the initiative requirements against both Key Flows. The two journeys cover portfolio inspection and purchase entry, but several required outcomes have no journey or explicit screen behavior.

### Findings
- **high** R1, R2, R6, R7, R11, and R12 are not fully represented in Key Flows or IA (EXPERIENCE.md, Architecture de l’information; Parcours clés). Missing details include recalculated average price, viewing instrument price history, selecting the default currency and optional initial cash at first use, the six supported exchanges, percentage performance, and later access to persisted quote and FX histories. *Fix:* add the required behaviors to the relevant screens and flows, or explicitly identify a requirement as intentionally out of UX scope.
- **medium** Flow 1 has no failure path for a market-data refresh failure, although that state is specified separately (EXPERIENCE.md, États de l’interface; Parcours clés). *Fix:* add the user-visible result of opening the portfolio when refresh fails.

## 2. Token completeness — adequate

All declared color tokens have hexadecimal values; typography, rounded, spacing, and component token shapes are valid. Referenced color, spacing, and radius tokens resolve. Light and dark text pairings and contrast expectations are stated.

### Findings
- **medium** Several component tokens define only dark-mode values (`portfolio-card`, `positive-value`, `negative-value`) although the system supports both themes (DESIGN.md, frontmatter `components`). *Fix:* add light-mode values or make the theme-dependent mapping explicit for each component token.
- **low** The contrast table states ratios for primary pairings but does not cover border, focus-ring, and all component states (DESIGN.md, Colors). *Fix:* verify and record contrast for interactive focus and status treatments when those component states are settled.

## 3. Component coverage — broken

Compared component names in both documents and checked for both visual and behavioral rules.

### Findings
- **high** The component inventories do not align (DESIGN.md, Components; EXPERIENCE.md, Comportement des composants). Experience components such as the freshness indicator, operation form, instrument result, transaction row, and theme/currency settings have no visual specification in DESIGN.md. Conversely, buttons, links, cards, and the empty state are visually specified or shown in the mock without matching behavioral rows in EXPERIENCE.md. *Fix:* use one shared component vocabulary and give every load-bearing component a visual row and a behavioral row.

## 4. State coverage — thin

Walked each IA surface: Portefeuille, Ajouter une opération, Transactions, Recherche d’instrument, and Préférences. Portfolio and purchase/search states are substantially covered.

### Findings
- **medium** Transactions and Préférences have no empty, loading, save, or failure states (EXPERIENCE.md, États de l’interface). Instrument search has no loading or provider-failure treatment specific to the search results. *Fix:* define the states that affect these surfaces, or record that a state is intentionally out of scope.
- **low** The first-use state does not cover selecting a default currency or optionally entering an initial cash amount (EXPERIENCE.md, États de l’interface; initiative R6). *Fix:* include those controls in the first-use flow or preferences setup.

## 5. Visual reference coverage — adequate

The `.working` folder contains one HTML portfolio dashboard plus desktop and Android PNG captures. Both spines link to the HTML and captures; the documents identify the mock as the empty first-start state. There are no files in `mockups/`, `wireframes/`, or `imports/` yet.

### Findings
- **medium** The pair does not state that the spines take precedence over visual mockups, and the only references remain in `.working` (DESIGN.md, Components; EXPERIENCE.md, Architecture de l’information). *Fix:* state the spines-win-on-conflict rule once and promote the accepted mock to `mockups/` at finalization.

## 6. Bloat & overspecification — adequate

The pair is concise for the scope and does not materially restate the initiative. The open UX decisions are useful to implementation planning. No cuts are recommended.

## 7. Inheritance discipline — thin

The `sources` and `companions` paths resolve. Most terminology aligns with the initiative and the EXPERIENCE token reference to DESIGN resolves.

### Findings
- **medium** The Key Flows are not mapped to the initiative’s requirement IDs, and several component names differ between the two documents (EXPERIENCE.md, Parcours clés and Comportement des composants; DESIGN.md, Components). *Fix:* cite the relevant `R<n>` IDs in flows and normalize the component names across both files.
- **low** The sample protagonist is explicitly marked illustrative, but no user-supplied persona or protagonist exists in the source (EXPERIENCE.md, Parcours clés). *Fix:* keep the illustrative label until a real persona is confirmed, or replace it with a user-approved protagonist.

## 8. Shape fit — adequate

DESIGN.md follows the canonical section order. EXPERIENCE.md includes the required foundation, IA, voice, component behavior, states, interactions, accessibility, key flows, and responsive sections. Responsive behavior is required and present. An Inspiration section is not necessary because no reference product or rejected pattern was supplied.

### Findings
- **low** DESIGN.md uses English headings (`Colors`, `Typography`, `Layout & Spacing`, `Elevation & Depth`, `Shapes`, `Components`, `Do's and Don'ts`) while its body and the companion spine are French (DESIGN.md, section headings). *Fix:* retain canonical headings if required by the downstream parser; otherwise translate consistently to honor the configured French artifact language.

## Mechanical notes

- `EXPERIENCE.md` source `../initiative-portif-bourse.md` and companion `../architecture-portif-bourse/architecture-portif-bourse.md` resolve from the UX workspace.
- Color and radius references in DESIGN.md prose resolve to frontmatter tokens.
- DESIGN.md status is `draft`; EXPERIENCE.md status is `draft`.
- The mobile mock places the summary first, then positions, then allocation chart, matching the user-confirmed order.
- The current mock contains the initial empty portfolio state and does not invent holding data.
