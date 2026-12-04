# Lab 3 : Directives, Pipes et Communication entre composants avec Angular

## Objectif

Contrôle de flux moderne (@if/@for/@switch), directive d'attribut, pipes intégrés et personnalisés, communication parent-enfant.

## Ce que montre le lab

- `@if / @else`, `@for` avec `track`, `@switch / @default`
- Directive `appHighlight` (surlignage selon la note)
- Pipes `uppercase`, `number`, `date` + pipe personnalisé `gradeLabel`
- Instrument `input()` / `output()`, filtre par statut et état vide

## Lancer le projet

```
cd lab03
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab03
npx ng test --watch=false
```

## Pipes et directive de surlignage — notes formatées et badge de statut
![Pipes et directive de surlignage — notes formatées et badge de statut](screens/01-pipes-directive-statuts.png)

## Filtre par statut (Échec) — affichage conditionnel
![Filtre par statut (Échec) — affichage conditionnel](screens/02-filtre-statut.png)

## État vide — aucun étudiant ne correspond à la recherche
![État vide — aucun étudiant ne correspond à la recherche](screens/03-etat-vide.png)
