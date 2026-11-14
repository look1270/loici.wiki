# Validation et CI

La règle « zéro donnée sans source » est **appliquée par la machine**. La même validation tourne à trois endroits :
en local (`npm run valider`), dans la CI de chaque pull request, et à la construction du site.

## Niveau 1 — Schémas (fichier par fichier)

[`schemas/`](https://github.com/look1270/loici/tree/main/schemas), Zod 4, messages en français. Exemples de refus :

- champ manquant ou champ inconnu (objets stricts) ;
- identifiant, date, URL ou lien d'archive mal formé ;
- `source_ids` vide ou en double ;
- lien d'archive qui ne correspond pas à l'adresse de la source ;
- étape au Parlement sans chambre, vote hors commission/plénière, vote « adopté » avec plus de contre que de pour ;
- étapes hors ordre chronologique, statut du texte ≠ statut de la dernière étape, changement après promulgation ;
- numéro de loi sur un texte non promulgué ; auteur incompatible avec le type de texte.

Toutes les erreurs de tous les fichiers sont rassemblées en une fois ([`scripts/lib/donnees.ts`](https://github.com/look1270/loici/blob/main/scripts/lib/donnees.ts)).

## Niveau 2 — Contrôles croisés

[`scripts/lib/controles.ts`](https://github.com/look1270/loici/blob/main/scripts/lib/controles.ts), fonction pure testée dans `tests/controles.test.ts`.

**Erreurs (bloquantes) :**

- référence vers une source, un parlementaire, un parti, une commission, une législature ou un thème inexistant ;
- source « officielle » hors des domaines officiels, ou « presse » sur un domaine officiel ;
- même URL décrite par deux sources (sauf deux versions d'un PDF aux empreintes différentes) ;
- chambre d'un mandat ≠ chambre de sa législature ; commission d'une autre chambre que l'étape ;
- date dans le futur.

**Avertissements (non bloquants) :** source jamais citée ; texte sans aucune source officielle.

## Niveau 3 — Archives en ligne

Sur les pull requests seulement, [`scripts/verifier-archives.ts`](https://github.com/look1270/loici/blob/main/scripts/verifier-archives.ts) vérifie que la copie
Wayback Machine de **chaque source ajoutée ou modifiée** existe vraiment.

## Workflows GitHub Actions

| Workflow | Déclencheur | Jobs |
|---|---|---|
| [`validation.yml`](https://github.com/look1270/loici/blob/main/.github/workflows/validation.yml) — *Validation des données* | chaque PR, push sur `main` | **Sources et données** : valider, tests, types (scripts + pages), construction · **Tests du robot de collecte** · **Archives des sources modifiées** (PR) |
| [`pages.yml`](https://github.com/look1270/loici/blob/main/.github/workflows/pages.yml) — *Publication GitHub Pages* | push sur `main`, manuel | valider → générer avec `/loici/` → déployer |
| [`robot.yml`](https://github.com/look1270/loici/blob/main/.github/workflows/robot.yml) — *Robot de collecte* | tous les jours 05 h 17 UTC, manuel | collecte → validation → PR ou issue |

La validation n'utilise **aucun secret** : elle tourne aussi sur les contributions venant de forks.

## Lire un échec de CI

1. Ouvrez l'onglet **Checks** de la pull request, puis le job en échec.
2. Chaque erreur est **annotée sur le fichier et le champ concernés** (`donnees/textes/x.json › etapes[2].chambre : …`).
3. Corrigez, poussez : la CI repart automatiquement.

Les messages les plus fréquents sont expliqués dans [[Ajouter un texte|Ajouter-un-texte#erreurs-fréquentes]].
