# Principes et méthodologie

LoiCI ne commente pas : il rapporte des faits, chacun relié à sa source. Cette page détaille les règles appliquées
à chaque donnée. La version destinée au grand public se trouve sur le site : [Méthodologie et sources](https://look1270.github.io/loici/methodologie).

## 1. Zéro donnée sans source

Chaque **texte**, **étape**, **vote**, **révision** et **fiche de parlementaire** cite au moins une source.
Une source décrit :

- son **adresse** (page web ou PDF) et son **titre** recopié tel quel ;
- son **émetteur** (Assemblée nationale, Gouvernement, AIP…) ;
- son **type** : `officielle` ou `presse` ;
- sa **date de publication** et la **date de consultation** ;
- un **lien d'archive Wayback Machine** de la même adresse — obligatoire ;
- pour un PDF, son **empreinte SHA-256**, qui permet de détecter une nouvelle version sans stocker le fichier.

La règle est appliquée par la machine, pas seulement par les relecteurs : une donnée sans source valide
est refusée par la CI **et** par la construction du site (voir [[Validation et CI|Validation-et-CI]]).

## 2. Sources officielles d'abord

Une source est `officielle` si et seulement si son adresse appartient à un **domaine officiel** listé dans
[`donnees/referentiels/domaines-officiels.json`](https://github.com/look1270/loici/blob/main/donnees/referentiels/domaines-officiels.json)
(assnat.ci, senat.ci, gouv.ci et ses sous-domaines, Journal officiel, Conseil constitutionnel…).
Le type est **vérifié automatiquement** : impossible de déclarer « officielle » un article de presse.

La presse (AIP, Fraternité Matin, Abidjan.net, Koaci…) complète les sources officielles, par exemple pour dater une
étape que le Parlement n'a pas publiée. Un texte qui n'a **aucune** source officielle porte le badge
**« Source non officielle »**.

## 3. Ne jamais inventer

- Dans les fichiers, **tous les champs sont obligatoires** ; un fait inconnu s'écrit explicitement `null`.
  On distingue ainsi « on ne sait pas » (`null`) de « on a oublié » (champ absent → refus).
- Le site affiche `null` comme **« Non renseigné »**.
- Une date approximative (« en octobre 2019 ») s'écrit `null`, jamais `2019-10-01`.
- `unanimite: true` seulement si la source écrit « à l'unanimité ».
- Aucune date dans le futur n'est acceptée.

## 4. Aucun document stocké

LoiCI ne conserve **aucun PDF ni aucune page**. Le dépôt ne contient qu'un index : métadonnées, adresses,
liens d'archive et empreintes. Le bouton **« Lire plus »** ouvre le document sur le site officiel, ou son archive si
le site ne répond plus. Les extraits « avant / après » des révisions sont des citations courtes (1 500 caractères au plus).

## 5. Neutralité

- Résumés de 3 à 5 lignes (150 à 700 caractères), dont chaque fait se trouve dans les sources.
- Aucun adjectif évaluatif (« ambitieux », « controversé », « historique »…), aucune opinion.
- Aucune couleur partisane : les partis ne sont distingués que par leur nom et leur sigle.

## 6. Relecture humaine

Le [[robot de collecte|Robot-de-collecte]] **propose** des sources ; il ne publie jamais. Chaque ajout passe par une
pull request relue par une personne de l'équipe, qui ouvre chaque source avant de fusionner.

## 7. Accès libre, sans traceur

Pas de compte, pas de publicité, pas de mesure d'audience, pas de police ni d'icône chargée depuis un service tiers.
La télémétrie Nuxt est désactivée. Les seules requêtes du navigateur vont vers le site lui-même.

## Limites connues

- La couverture est **partielle** : seuls les textes saisis ou proposés par le robot apparaissent.
- Les sites officiels ne publient pas toujours les votes détaillés ni les dates de commission : ces champs sont alors « Non renseigné ».
- Le Sénat n'a pas encore de collecteur automatique (prévu en P1).
