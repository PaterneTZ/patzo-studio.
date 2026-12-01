# Patzo Studio — site vitrine

Site portfolio responsive de Paterne TOZO, développé avec React et Vite.

## Démarrer sur Windows
Dans le dossier du projet, ouvre le terminal puis lance :

```powershell
npm.cmd install
npm.cmd run dev
```

Ouvre ensuite l’adresse affichée (généralement http://localhost:5173).

## Construire le site

```powershell
npm.cmd run build
```

Le dossier `dist` contient la version prête à être publiée.

## Architecture
- `src/main.jsx` : assemblage des sections.
- `src/data/content.js` : textes, expertises, parcours et projets modifiables.
- `src/style.css` : identité visuelle et responsive.
- `public/patzo-mark.svg` : logo vectoriel fourni.
- `public/images/projects/` : emplacement des visuels originaux.

## À compléter
Les visuels des projets sont des compositions typographiques provisoires. Ajouter les créations originales dans `public/images/projects/`, les liens sociaux réels et confirmer l’adresse e-mail de contact avant publication.
