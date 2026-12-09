# Portfolio, Maxime Nyadjou

Mon portfolio de développeur Full Stack : présentation, projets, compétences et contact, sur une seule page
responsive et animée.

## Sections

- **Accueil** : présentation, spécialité et technologies principales
- **Projets** : cartes avec description, technologies, liens vers le code et la démo, badge « En cours »
  pour les projets non terminés, halo lumineux qui suit le curseur
- **Compétences** : technologies par domaine (frontend, backend, base de données…) avec leur niveau de maîtrise
- **Contact** : email, LinkedIn, GitHub et formulaire qui prépare le message dans la messagerie du visiteur

## Stack

| Partie | Technologies |
|---|---|
| Frontend | Angular 21 (composants standalone, signals, nouveau control flow), formulaires template-driven |
| Style | SCSS, animations CSS |
| Tests | Vitest |
| Hébergement | Vercel |

## Choix techniques

- **Une seule source pour les infos personnelles** : nom, titre, email et liens sont dans `src/app/profile.ts`
  et réutilisés dans tout le site.
- **Projets décrits par des données** : ajouter un projet revient à ajouter un objet dans
  `src/app/components/projects/projects.ts`. Les boutons « Code » et « Démo » n'apparaissent que si le lien existe.
- **Animations à l'apparition** : la directive `appReveal` s'appuie sur `IntersectionObserver` pour animer
  les éléments quand ils entrent à l'écran, avec un délai réglable pour les effets en cascade.
- **Navigation** : la barre de menu indique la section en cours, change d'aspect au défilement et devient
  un menu déroulant sur mobile.
- **Pas de serveur** : le formulaire de contact ouvre la messagerie du visiteur (`mailto:`) avec le sujet
  et le message déjà remplis.

## Lancer le projet

Prérequis : Node.js 20.19+ (ou 22.12+) et npm.

```bash
git clone https://github.com/nyadjou-maximekevin/Portfolio.git
cd Portfolio
npm install
npm start      # http://localhost:4200
npm run build  # version de production dans dist/portfolio-kevin/browser
npm test
```

## Structure

```
src/app/
├── components/
│   ├── navbar/     barre de navigation
│   ├── hero/       présentation
│   ├── projects/   liste des projets
│   ├── skills/     compétences
│   ├── contact/    coordonnées et formulaire
│   ├── footer/
│   └── icon/       icônes SVG
├── profile.ts            infos personnelles
└── reveal.directive.ts   animation à l'apparition
```

## Auteur

**Maxime Nyadjou**, développeur Full Stack Angular / NestJS
[GitHub](https://github.com/nyadjou-maximekevin) · [LinkedIn](https://www.linkedin.com/in/maxime-nyadjou-a55765396)
