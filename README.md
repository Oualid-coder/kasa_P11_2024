# Kasa

Application web de consultation d'annonces de location de logements, réalisée avec React. Projet de formation OpenClassrooms (projet 11).

L'application est entièrement côté client : les annonces sont lues depuis un fichier JSON local, sans API ni base de données.

## Fonctionnalités

- **Accueil** : bannière et galerie de cartes, une par logement (20 logements dans le jeu de données).
- **Fiche logement** : carrousel de photos en boucle avec compteur (flèches masquées s'il n'y a qu'une photo), titre, localisation, tags, hôte, note sur 5 étoiles, description et équipements dans des panneaux dépliables.
- **À propos** : panneaux dépliables alimentés par un fichier JSON.
- **Page d'erreur** pour toute route inconnue ; un identifiant de logement inexistant redirige vers cette page.

## Stack

| Élément | Version (package.json) |
|---|---|
| React / React DOM | ^18.3.1 |
| React Router DOM | ^6.26.2 |
| react-scripts (Create React App) | 5.0.1 |
| Sass | ^1.79.4 |

Les icônes Font Awesome 6.3.0 sont chargées par CDN dans `public/index.html`. Les photos des logements sont des URL externes référencées dans le jeu de données.

## Architecture

```
.
├── public/
│   └── index.html            # Gabarit HTML
└── src/
    ├── index.js              # Point d'entrée, montage de <App />
    ├── App.js                # Routes (HashRouter)
    ├── pages/                # Home, About, HouseForm (fiche logement), NoPage (erreur)
    ├── components/           # Header, Nav, Footer, Banner, Gallery, Card, Collapse,
    │                         #   houseForm/ (Carrousel, Host, Rate, Tag, HouseFormView), error/
    ├── datas/
    │   ├── logement.json     # Annonces
    │   └── collapses.json    # Contenu de la page À propos
    ├── assets/images/        # Logos, bannières, étoiles, flèches
    └── styles/               # SCSS : app.scss, base/, components/, layout/, utils/
```

### Routes

Le routage utilise `HashRouter` : les chemins sont placés après `#` dans l'URL.

| Route | Page |
|---|---|
| `/` | Redirection vers `/accueil` |
| `/accueil` | Accueil |
| `/about` | À propos |
| `/logement/:id` | Fiche logement |
| `*` | Page d'erreur |

## Prérequis

- Node.js et npm (aucune version imposée dans `package.json`).

## Installation

```bash
git clone https://github.com/Oualid-coder/kasa_P11_2024.git
cd kasa_P11_2024
npm install
```

## Lancement

```bash
npm start         # serveur de développement
npm run build     # build de production dans build/
```

## Tests

Le script `npm test` (`react-scripts test`) est présent et les bibliothèques Testing Library sont déclarées, mais le dépôt ne contient aucun fichier de test.

## Variables d'environnement

Aucune.

## Déploiement / CI

Aucune configuration de déploiement ni d'intégration continue dans le dépôt.

## Points à confirmer

- `public/index.html` référence `favicon.ico`, `logo192.png` et `manifest.json`, qui ne sont pas présents dans `public/`.
- Dans `Rate.js`, les noms des imports d'étoiles sont inversés par rapport aux noms de fichiers (`emptyStar` importe `startRempli.png` et inversement) ; le rendu réel des notes est à vérifier à l'écran.
