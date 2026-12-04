# Lab 1 : Installation et première application Angular

## Objectif

Installer Node.js, Angular CLI, générer le projet EduManager et créer la première interface.

## Ce que montre le lab

- Node.js et npm installés (`node --version`, `npm --version`)
- Angular CLI disponible (`ng version`)
- Projet généré (`ng new edumanager --standalone --style=css --routing=false`) puis démarré avec `ng serve`
- Structure explorée, modèle `Student` créé, composant racine + template + CSS
- Exercice : filtre de recherche (non inclus ici, voir Lab 3 pour le filtrage)

## Lancer le projet

```
cd lab01
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab01
npx ng test --watch=false
```

## Node.js et npm — versions installées
![Node.js et npm — versions installées](screens/01-node-npm-versions.png)

## Angular CLI — installation et version
![Angular CLI — installation et version](screens/02-angular-cli-version.png)

## Structure du projet EduManager
![Structure du projet EduManager](screens/03-structure-projet.png)

## Application EduManager — tableau de bord
![Application EduManager — tableau de bord](screens/04-application-dashboard.png)
