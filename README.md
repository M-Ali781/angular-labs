# Angular — Développement d'applications Web avec Angular

Cours MLIAEdu — 8 laboratoires pratiques sur le projet fil rouge **EduManager**.

> Dépôt : <https://github.com/M-Ali781/angular-labs>

Chaque dossier `labXX/` est un **projet Angular autonome et exécutable** (même application, code cumulé jusqu'au lab concerné), avec ses captures dans `screens/` et son `README.md`.

Le dossier `edumanager/` contient la version de référence complète.

| Lab | Projet | Captures |
| --- | --- | --- |
| [Lab 1 : Installation et première application Angular](lab01/README.md) | [lab01/](lab01/) | 4 |
| [Lab 2 : Composants, Templates et Data Binding avec Angular](lab02/README.md) | [lab02/](lab02/) | 4 |
| [Lab 3 : Directives, Pipes et Communication entre composants avec Angular](lab03/README.md) | [lab03/](lab03/) | 3 |
| [Lab 4 : Signals, Gestion de l'état réactif et Cycle de vie des composants avec Angular](lab04/README.md) | [lab04/](lab04/) | 3 |
| [Lab 5 : Services, Injection de dépendances et Communication HTTP avec Angular](lab05/README.md) | [lab05/](lab05/) | 2 |
| [Lab 6 : Routing et Navigation dans les applications SPA avec Angular](lab06/README.md) | [lab06/](lab06/) | 3 |
| [Lab 7 : Formulaires réactifs et Validation avec Angular](lab07/README.md) | [lab07/](lab07/) | 3 |
| [Lab 8 : Authentification, Sécurité, Tests et Déploiement avec Angular](lab08/README.md) | [lab08/](lab08/) | 6 |

## Démarrage rapide (pour n'importe quel lab)

```
cd lab04
npm install
npx ng serve        # http://localhost:4200
npx ng build        # dist/lab04
npx ng test --watch=false
```

> Les `node_modules` sont déjà installés et chaque projet a été vérifié : build OK et 8 tests unitaires passés.

> Les QCM de la plateforme n'ont pas été modifiés.