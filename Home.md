# LoiCI — Observatoire citoyen des lois de Côte d'Ivoire

**LoiCI** recense les textes législatifs ivoiriens — projets de loi, propositions de loi, ratifications d'ordonnances,
lois promulguées — et suit leur parcours au Parlement : déposés, en commission, adoptés, rejetés, retirés ou promulgués.

🌐 **Site :** https://look1270.github.io/loici/
📦 **Données ouvertes (JSON, ODbL) :** https://look1270.github.io/loici/api/v1/textes.json
💻 **Code :** https://github.com/look1270/loici

## Pour qui ?

Citoyens, journalistes, étudiants, chercheurs. Le site est pensé d'abord pour le **téléphone** et les **connexions lentes**.

## La promesse

Sans créer de compte :

- trouver une loi **en moins de 3 clics** ;
- comprendre son **statut en 5 secondes** ;
- voir **qui l'a portée** et **ce qui a été modifié** ;
- **vérifier chaque information** en cliquant sur sa source, archivée sur la Wayback Machine.

## Les six principes

| Principe | En pratique |
|---|---|
| **Accès libre** | Aucun compte, aucun paiement, aucune publicité, aucun traceur. |
| **Zéro donnée sans source** | Chaque texte, étape, vote, révision et parlementaire cite au moins une source, avec sa copie archivée. |
| **Aucun document stocké** | Seul un index léger est conservé ; les textes restent sur les sites officiels. |
| **Ne jamais inventer** | Une information inconnue s'affiche « Non renseigné ». |
| **Neutralité** | Résumés factuels, aucune couleur partisane, aucun commentaire. |
| **Sources officielles d'abord** | Assemblée nationale, Sénat, Journal officiel, Conseil constitutionnel, Gouvernement ; la presse ensuite. |

Détails : [[Principes et méthodologie|Principes-et-methodologie]].

## Par où commencer ?

| Je veux… | Page |
|---|---|
| Utiliser le site | [[Guide du lecteur|Guide-du-lecteur]] |
| Proposer une loi ou signaler une erreur sans toucher au code | [[Contribuer sans GitHub|Contribuer-sans-GitHub]] |
| Ajouter une loi sourcée moi-même | [[Ajouter un texte|Ajouter-un-texte]] |
| Relire les propositions du robot | [[Robot de collecte|Robot-de-collecte]] |
| Réutiliser les données | [[API JSON|API-JSON]] |
| Comprendre le format des fichiers | [[Modèle de données|Modele-de-donnees]] |
| Comprendre comment le projet est construit | [[Architecture]] |
| Lancer le projet sur ma machine | [[Développement local|Developpement-local]] |
| Comprendre les contrôles automatiques | [[Validation et CI|Validation-et-CI]] |
| Publier ou administrer le site | [[Déploiement|Deploiement]] · [[Administration du dépôt|Administration-du-depot]] |
| Voir les ministres et parlementaires et leurs textes | [Personnalités](https://look1270.github.io/loici/personnalites) |
| Signaler une erreur ou un bug | [Contribuer](https://look1270.github.io/loici/contribuer) |
| Une question | [[FAQ]] |

## État du projet

- **P0 (fait)** : liste avec recherche et filtres, fiche texte (statut, parcours, votes, révisions, sources, « Lire plus »),
  fiche parlementaire, méthodologie, CI de validation, robot de collecte, publication sur GitHub Pages,
  recherche par année et par personnalité, page Personnalités, page Contribuer, bouton « Signaler une erreur ».
- **P1** : fiche parti, export CSV, collecteur du Sénat, allègement des pages.
- **P2** : flux RSS par texte et par thème, statistiques par législature, mode hors ligne (PWA).

## Licences

Code sous [MIT](https://github.com/look1270/loici/blob/main/LICENSE) · Données sous [ODbL 1.0](https://github.com/look1270/loici/blob/main/donnees/LICENSE.md).
Les documents officiels et articles cités restent la propriété de leurs auteurs ; LoiCI n'en conserve que les références.
