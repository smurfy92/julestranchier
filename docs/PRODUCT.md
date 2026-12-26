# Produit

## Pour qui

Les recruteurs et les clients qui envisagent de travailler avec Jules Tranchier, développeur full-stack freelance.

## À quoi ça sert

Comprendre en une visite qui est Jules, ce qu'il sait faire et où il l'a fait, puis le contacter.

- `/` : présentation, compétences, expériences, projets, témoignages, contact.
- `/cv` : le même parcours en version imprimable, à enregistrer en PDF depuis le navigateur.
- `/mentions-legales` : éditeur, hébergeur, données personnelles.

## Principes

1. **Mener au contact.** Les liens de contact restent visibles en haut de page, et l'appel à l'action principal du site est « Me contacter » (déduit du code, à confirmer).
2. **Ne rien collecter.** Ni cookie, ni traceur, ni formulaire. C'est un engagement public des mentions légales : tout changement qui le contredit modifie cette page dans le même commit.
3. **Un seul contenu pour le site et le CV.** Les expériences et les compétences viennent de `src/data/content.ts` et alimentent les deux pages. Quelques coordonnées font encore exception (voir `CLAUDE.md`).
4. **Le CV s'imprime proprement.** Format A4, deux colonnes, couleurs claires même si le visiteur est en thème sombre.
5. **Être trouvé par l'accueil.** L'accueil est indexé, avec image de partage et données structurées ; `/cv` et `/mentions-legales` demandent à ne pas l'être (raison à confirmer).
6. **Rester statique.** Toutes les pages sont générées au build, sans base de données ni service à maintenir (déduit du code, à confirmer).

## Ce que le site ne fait pas

- Pas de formulaire : le contact passe par e-mail ou par un lien de rendez-vous externe.
- Pas de mesure d'audience.
- Pas d'interface d'administration : changer un texte demande un commit et un déploiement.
- Pas de compte ni d'espace client.
- Pas de version anglaise ni de blog (constat ; choix à confirmer).
