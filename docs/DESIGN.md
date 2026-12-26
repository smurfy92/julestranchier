# Design

Principes tirés du code. Les valeurs font foi dans `src/app/globals.css` ; en cas d'écart, corriger ce document.

## Couleurs

Toujours passer par les jetons (`bg-background`, `text-accent`…), jamais par une couleur en dur dans un composant : c'est ce qui fait marcher le thème sombre. Exceptions actuelles : le blanc sur fond d'accent, le motif du Hero et l'image Open Graph.

| Jeton | Clair | Sombre | Usage |
| --- | --- | --- | --- |
| `background` | `#ffffff` | `#0b1120` | fond de page |
| `foreground` | `#0f172a` | `#e2e8f0` | titres, texte fort |
| `accent` | `#4f46e5` | `#818cf8` | actions, repères, liens actifs |
| `accent-light` | `#e0e7ff` | `#1e1b4b` | fond des étiquettes et icônes |
| `muted` | `#f8fafc` | `#1e293b` | sections alternées, survol |
| `muted-foreground` | `#64748b` | `#94a3b8` | texte courant et secondaire |
| `border` | `#e2e8f0` | `#1e293b` | contours |
| `card` | `#ffffff` | `#0f172a` | cartes |

Un seul accent, l'indigo ; le reste est neutre (déduit du code, à confirmer).

## Typographie

- **Space Grotesk** (`font-heading`) pour les titres, **Inter** pour le texte, servies par `next/font`.
- Titre du Hero : `text-5xl` puis `text-7xl`. Titres de section : `text-3xl` puis `text-4xl`.
- Le CV est plus dense : `text-xs` et `text-sm`, intertitres en capitales espacées.

## Composants

- `SectionWrapper` : largeur `max-w-6xl`, marges verticales, fond alterné (`alternate`), apparition au défilement.
- `SectionHeading` : titre, sous-titre et trait d'accent. À utiliser pour toute nouvelle section.
- `Button` : un lien en pilule, `primary` (accent plein) ou `secondary` (contour).
- Cartes : `rounded-2xl border border-border bg-card`, ombre au survol si besoin. Étiquettes : `rounded-full`, petites.
- Icônes : Heroicons en contour ; SVG en ligne pour les logos de réseaux.

## Mouvement

Discret et unique : une apparition en fondu avec un léger décalage (0,5 à 0,6 s), jouée une seule fois. `prefers-reduced-motion` est respecté en CSS et dans Framer Motion (`reducedMotion="user"`).

## Accessibilité

- Icône décorative : `aria-hidden="true"` (testé dans `a11y.test.tsx`). Lien ou bouton sans texte visible : `aria-label`.
- Anneau de focus clavier visible partout, blanc sur le bandeau d'accent.
- Menu mobile : `aria-expanded` et `aria-controls`.
- Contraste visé : 4,5:1 pour le texte (WCAG AA ; seuil à confirmer). Les paires de jetons calculées le tiennent, **sauf le blanc sur l'accent en thème sombre (2,98:1)** : bandeau du haut et boutons principaux. Écart connu, non corrigé.

## Impression

`/cv` force la palette claire, le format A4 et les deux colonnes. Les éléments d'écran portent `print:hidden`, et une expérience ne se coupe pas entre deux pages.
