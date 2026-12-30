# KARI Part III : PHP orienté objet

Gestion de location de voitures (clients, véhicules, réservations, paiements), refaite avec des classes PHP.

## User stories et branches

A faire dans cet ordre : chaque story utilise les classes des précédentes.

| Story | Sujet | Branche |
| --- | --- | --- |
| US-01 | Ma première classe | `us-01-classe-client` |
| US-02 | Un objet qui protège ses données | `us-02-client-protege` |
| US-03 | Les vraies pages des clients | `us-03-pages-clients` |
| US-04 | Les véhicules | `us-04-vehicules` |
| US-05 | Les réservations | `us-05-reservations` |
| US-06 | Les paiements | `us-06-paiements` |

## Workflow

1. Déplacer la story dans **In progress** (une seule à la fois).
2. Aller sur sa branche et récupérer le travail déjà terminé :

   ```bash
   git fetch origin
   git switch us-01-classe-client
   git merge origin/main
   ```

3. Coder par petites étapes, avec des commits clairs : `US-01: ajouter nomComplet`.
4. Vérifier chaque point « C'est bon si » de l'issue.
5. Ouvrir une pull request vers `main` avec `Closes #numéro` et passer la story en **In review**.
6. Fusionner : l'issue se ferme. Passer à la story suivante.
