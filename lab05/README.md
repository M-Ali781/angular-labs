# Lab 5 : Services, Injection de dépendances et Communication HTTP avec Angular

## Objectif

Services et injection de dépendances, communication parent-enfant, préparation à la communication HTTP.

## Ce que montre le lab

- Services `inject()` : `StudentService`, `FormationService`
- Composant `StudentDetailComponent` recevant un étudiant via `input()`
- Événement `output()` de suppression remonté au parent
- NB : les appels HTTP réels nécessitent le backend Spring Boot du cours (hors périmètre de ce dépôt)

## Lancer le projet

```
cd lab05
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab05
npx ng test --watch=false
```

## Sélection d'un étudiant via input() et output()
![Sélection d'un étudiant via input() et output()](screens/01-detail-etudiant-selectionne.png)

## Suppression d'un étudiant — communication enfant vers parent
![Suppression d'un étudiant — communication enfant vers parent](screens/02-suppression-etudiant.png)
