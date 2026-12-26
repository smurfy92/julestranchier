# Sécurité

Site vitrine statique, sans compte, base de données, formulaire ni secret applicatif. Le modèle de menace est proportionné à cela.

## Ce qui est protégé

- **L'intégrité du site** : personne d'autre ne doit pouvoir changer ce qu'il affiche ni ses liens de contact.
- **Les visiteurs** : pas de script tiers, pas de suivi, pas d'affichage du site dans un cadre piégé.
- **Le dépôt, qui est public** : tout ce qui y est poussé est publié, historique compris.

## Contre qui

- Une dépendance npm compromise ou vulnérable : c'est le risque principal, et l'essentiel des correctifs de l'historique.
- Une prise de contrôle du compte GitHub ou Vercel : un push sur `main` met en ligne.
- Une page tierce qui tenterait d'encadrer le site ou d'y injecter du code.

## Ce qui est en place

- En-têtes sur toutes les routes (`next.config.ts`) : CSP, HSTS, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`.
- JSON-LD échappé (`<` devient `\u003c`) avant insertion dans la page.
- CI en lecture seule (`contents: read`) : lint, types, tests et build.

## Ce qui est accepté

- `'unsafe-inline'` pour les scripts et les styles : requis par les scripts de Next.js et les styles de Framer Motion, selon le commentaire de `next.config.ts`. `'unsafe-eval'` reste réservé au développement.
- La CSP autorise des domaines Vercel Analytics que le site n'utilise pas (écart connu, à trancher).
- Les coordonnées professionnelles et les mentions légales sont publiques par nature.
- Un déni de service relève de l'hébergeur (déduit du code, à confirmer).

## Règles à tenir

1. Aucun secret dans le dépôt ; les fichiers `.env*` restent ignorés par git.
2. Aucune donnée personnelle au-delà de ce que le site publie déjà, y compris dans la documentation et les commits.
3. Pas de script, traceur ou formulaire tiers sans mettre à jour la CSP **et** les mentions légales dans le même changement.
4. Appliquer vite les correctifs de sécurité de Next.js et React ; contrôler avec `npm audit --omit=dev`.
5. `dangerouslySetInnerHTML` seulement pour le JSON-LD, toujours échappé.
6. Ne pas affaiblir un en-tête sans en écrire la raison dans `next.config.ts`.

## Signaler une faille

Écrire à l'adresse de contact des [mentions légales](https://julestranchier.com/mentions-legales), sans ouvrir d'issue publique.
