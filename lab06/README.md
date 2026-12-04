# Lab 6 : Routing et Navigation dans les applications SPA avec Angular

## Objectif

Mettre en place le routeur, les routes paramétrées, le lazy loading et la protection des routes.

## Ce que montre le lab

- `provideRouter()` + `router-outlet`, navigation `routerLink` / `routerLinkActive`
- Routes paramétrées `/students/:id` et `/formations/:id`
- Lazy loading avec `loadComponent`
- Route 404 + gardes `authGuard` / `adminGuard`

## Lancer le projet

```
cd lab06
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab06
npx ng test --watch=false
```

## Navigation avec le routeur — page Formations
![Navigation avec le routeur — page Formations](screens/01-navigation-routing.png)

## Gestion des routes inconnues — page 404
![Gestion des routes inconnues — page 404](screens/02-page-404.png)

## Protection des routes avec CanActivateFn — redirection vers /login
![Protection des routes avec CanActivateFn — redirection vers /login](screens/03-garde-authentification.png)
