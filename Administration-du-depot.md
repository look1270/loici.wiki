# Administration du dépôt

Réservé aux mainteneurs.

## Réglages GitHub

| Réglage | Où | État |
|---|---|---|
| GitHub Pages depuis GitHub Actions | [Settings → Pages](https://github.com/look1270/loici/settings/pages) | ✅ fait |
| Protéger `main` : exiger « Sources et données » et « Tests du robot de collecte » | [Settings → Rules / Branches](https://github.com/look1270/loici/settings/rules) | à vérifier |
| Autoriser Actions à créer des pull requests | [Settings → Actions → General](https://github.com/look1270/loici/settings/actions) → *Allow GitHub Actions to create and approve pull requests* | à vérifier |
| Secret `LOICI_ROBOT_TOKEN` | [Settings → Secrets and variables → Actions](https://github.com/look1270/loici/settings/secrets/actions) | facultatif, recommandé |
| Wiki | Settings → General → Features | ✅ activé |

## Jeton du robot

Par défaut, le robot utilise le jeton GitHub Actions. Une pull request ouverte avec ce jeton **ne déclenche pas la CI**
(limite de GitHub). Pour que la CI tourne sur ses PR :

1. Créer un jeton *fine-grained* limité à ce dépôt, droits **Contents**, **Pull requests** et **Issues** en écriture.
2. L'enregistrer comme secret **`LOICI_ROBOT_TOKEN`**.
3. Ne jamais coller un jeton dans une issue, une discussion ou un fichier du dépôt.

## Relecture et fusion

- Chaque pull request de données doit être relue par une personne qui **ouvre chaque source et son archive**.
- Vérifier la neutralité du résumé et des libellés.
- Fusionner déclenche la publication du site (voir [[Déploiement|Deploiement]]).

## Gabarits

- Issues : [`proposer-texte.yml`](https://github.com/look1270/loici/blob/main/.github/ISSUE_TEMPLATE/proposer-texte.yml),
  [`signaler-erreur.yml`](https://github.com/look1270/loici/blob/main/.github/ISSUE_TEMPLATE/signaler-erreur.yml) ; issues vierges désactivées.
- Pull request : [`PULL_REQUEST_TEMPLATE.md`](https://github.com/look1270/loici/blob/main/.github/PULL_REQUEST_TEMPLATE.md).

## Code de conduite

Voir [`CODE_OF_CONDUCT.md`](https://github.com/look1270/loici/blob/main/CODE_OF_CONDUCT.md). Les signalements liés au code de conduite doivent rester privés.
Contact des mainteneurs : *à définir*.
