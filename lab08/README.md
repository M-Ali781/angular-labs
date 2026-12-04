# Lab 8 : Authentification, Sécurité, Tests et Déploiement avec Angular

## Objectif

Authentification JWT simulée, gestion des rôles, tests unitaires, build de production et déploiement.

## Ce que montre le lab

- `AuthService` avec `signal()` (état de session, rôles ADMIN/USER)
- Forme de connexion réactive + gardes `CanActivateFn`
- Tests unitaires `TestBed` (services + App) : `npx ng test --watch=false`
- Build de production `npx ng build` et lancement `npx ng serve`

## Lancer le projet

```
cd lab08
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab08
npx ng test --watch=false
```

## Page de connexion (Reactive Forms)
![Page de connexion (Reactive Forms)](screens/01-page-connexion.png)

## Session ouverte — utilisateur ADMIN connecté
![Session ouverte — utilisateur ADMIN connecté](screens/02-session-admin-role.png)

## Garde d'authentification — accès protégé
![Garde d'authentification — accès protégé](screens/03-garde-canactivate.png)

## Tests unitaires — npx ng test
![Tests unitaires — npx ng test](screens/04-tests-unitaires.png)

## Compilation de production — npx ng build
![Compilation de production — npx ng build](screens/05-build-production.png)

## Validation de l'application — npx ng serve
![Validation de l'application — npx ng serve](screens/06-ng-serve-validation.png)
