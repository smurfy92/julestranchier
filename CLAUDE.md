@AGENTS.md

# julestranchier.com

Site personnel statique : Next.js 16 (App Router), React 19, Tailwind CSS v4, Framer Motion.

## Commandes

- `npm ci` : installer
- `npm run dev` : développer
- `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` : ce que la CI exécute (Node 22)
- skill `/verify` : construire, démarrer et contrôler les vraies pages, avant de livrer un changement de comportement

## Structure

- `src/data/content.ts` : le contenu ; `src/types/index.ts` : ses types
- `src/app/` : routes `/`, `/cv`, `/mentions-legales`, sitemap, robots, image Open Graph
- `src/components/` : `sections/` (accueil), `cv/`, `layout/`, `ui/`
- `next.config.ts` : en-têtes de sécurité
- `.omm/` : architecture détaillée, avec les écarts connus (`concern.md`)

## Pièges

- Un push sur `main` met le site en ligne (Vercel).
- L'e-mail, le lien Calendly et l'URL du site sont aussi écrits en dur hors de `content.ts` (`Contact.tsx`, `CVHeader.tsx`, `mentions-legales/page.tsx`, `layout.tsx`, `sitemap.ts`, `robots.ts`) : chercher toutes les occurrences avant d'en changer une.
- Les `href` de `navigation` doivent correspondre aux `id` passés à `SectionWrapper`, sinon le menu ne suit plus le défilement.
- Le thème est lu au chargement du module `ThemeProvider` : dans un test, le réimporter après avoir simulé `localStorage`.
- Les tests de composants commencent par `// @vitest-environment jsdom`.
- `.claude/` est ignoré par git : un nouveau fichier à versionner demande `git add -f`.

## Documents

- [docs/PRODUCT.md](docs/PRODUCT.md) : pour qui, pour quoi, et ce que le site ne fait pas
- [docs/DESIGN.md](docs/DESIGN.md) : principes visuels
- [SECURITY.md](SECURITY.md) : modèle de menace et règles à tenir
