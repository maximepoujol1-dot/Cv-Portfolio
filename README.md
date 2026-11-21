# Portfolio / CV - Maxime Collette Poujol

Portfolio personnel de Maxime Collette Poujol, étudiant en informatique et développeur junior.
Le site présente mon profil, mon parcours, mes compétences, mes projets et les moyens de me contacter.

## Aperçu

- Présentation personnelle et parcours
- CV détaillé avec formations, expérience, compétences et centres d'intérêt
- Galerie de projets filtrable par date ou par type
- Interface disponible en français et en anglais
- Navigation animée entre les pages
- Interface responsive basée sur Tailwind CSS et DaisyUI

## Pages

| Route | Description |
| --- | --- |
| `/` | Page d'accueil |
| `/Portfolio` | Liste et filtres des projets |
| `/Cv` | Présentation, formations, compétences et centres d'intérêt |
| `/Contact` | Coordonnées et réseaux professionnels |
| `*` | Page 404 |

## Technologies

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS 4
- DaisyUI
- i18next et i18next-browser-languagedetector
- Motion
- React Icons

## Prérequis

- Node.js 20 ou une version ultérieure
- npm

## Installation

Depuis le dossier `maxime_portfolio_cv` :

```bash
npm install
```

## Lancement en développement

```bash
npm run dev
```

Vite affiche ensuite l'adresse locale du serveur, généralement `http://localhost:5173`.

## Scripts disponibles

| Commande | Action |
| --- | --- |
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Vérifie les types puis crée le build de production |
| `npm run lint` | Analyse le code avec ESLint |
| `npm run preview` | Lance un aperçu local du build |

## Production

```bash
npm run build
npm run preview
```

Les fichiers optimisés sont générés dans le dossier `dist`.

## Internationalisation

Les traductions françaises et anglaises sont centralisées dans `src/i18n.js`.

La langue est détectée automatiquement depuis le navigateur ou la valeur enregistrée dans `localStorage` sous la clé `language`. Elle peut être modifiée depuis le sélecteur présent dans la navigation.

## Structure principale

```text
src/
├── component/       # Composants réutilisables
├── view/            # Pages principaux
├── utility/         # Types et classes utilitaires
├── App.tsx          # Routes et animation des pages
├── i18n.js          # Traductions FR/EN
├── main.tsx         # Point d'entrée React
├── App.css
└── index.css        # Import Tailwind CSS et DaisyUI
```

## Auteur

- **Nom :** Maxime Collette Poujol
- **GitHub :** [github.com/maximepoujol1-dot](https://github.com/maximepoujol1-dot)
- **LinkedIn :** [Profil LinkedIn](https://www.linkedin.com/in/maxime-collette-poujol-40b0483a1/)
