# Lab 2 : Composants, Templates et Data Binding avec Angular

## Objectif

Créer des composants standalone (Header, Sidebar, StudentCard, StudentList) et maîtriser interpolation, property binding, event binding et ngModel.

## Ce que montre le lab

- `HeaderComponent`, `SidebarComponent`, `StudentCardComponent`, `StudentListComponent`
- Interpolation `{{ }}`, property binding `[student]`, event binding `(view)` / `(remove)`
- Two-way binding `[(ngModel)]` pour la recherche
- Mise en page Flexbox et styles responsive

## Lancer le projet

```
cd lab02
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab02
npx ng test --watch=false
```

## Liste des étudiants — composants Header, Sidebar, StudentList et StudentCard
![Liste des étudiants — composants Header, Sidebar, StudentList et StudentCard](screens/01-liste-etudiants.png)

## Filtrage dynamique — recherche « ali »
![Filtrage dynamique — recherche « ali »](screens/02-filtre-recherche.png)

## Two-way binding avec ngModel — recherche « mar »
![Two-way binding avec ngModel — recherche « mar »](screens/03-two-way-binding.png)

## Affichage des détails d'un étudiant sélectionné
![Affichage des détails d'un étudiant sélectionné](screens/04-detail-etudiant.png)
