# Lab 7 : Formulaires réactifs et Validation avec Angular

## Objectif

Construire un formulaire réactif typé avec validations et messages d'erreur en temps réel.

## Ce que montre le lab

- `FormBuilder` + `FormGroup` typé (`nonNullable`)
- Validators : `required`, `email`, `min`, `max`
- Messages d'erreur conditionnels et bouton désactivé si invalide
- Soumission → ajout de l'étudiant puis redirection

## Lancer le projet

```
cd lab07
npm install
npx ng serve      # http://localhost:4200
npx ng build      # build de production -> dist/lab07
npx ng test --watch=false
```

## Formulaire réactif de création d'un étudiant
![Formulaire réactif de création d'un étudiant](screens/01-formulaire-reactif.png)

## Validation en temps réel — messages d'erreur
![Validation en temps réel — messages d'erreur](screens/02-messages-validation.png)

## Soumission d'un formulaire valide — étudiant ajouté
![Soumission d'un formulaire valide — étudiant ajouté](screens/03-ajout-etudiant-valide.png)
