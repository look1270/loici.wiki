# Architecture

LoiCI est un **site 100 % statique** alimenté par des **fichiers JSON versionnés**. Il n'y a ni serveur, ni base de
données : Git est la base, les pull requests sont le flux d'édition, la CI est le garde-fou.

```
Sites officiels ──(robot quotidien)──▶ pull request ──(relecture humaine + CI)──▶ donnees/*.json
                                                                                       │
                                     npm run generate (GitHub Pages / Cloudflare Pages) ▼
                     Navigateur ◀── /api/v1/*.json + pages statiques ◀── validation + API JSON
```

## Composants

| Dossier | Rôle | Technologie |
|---|---|---|
| [`donnees/`](https://github.com/look1270/loici/tree/main/donnees) | Données (un fichier par objet), licence ODbL | JSON |
| [`schemas/`](https://github.com/look1270/loici/tree/main/schemas) | Schémas de chaque fichier et contrat de l'API | TypeScript + Zod 4 |
| [`scripts/`](https://github.com/look1270/loici/tree/main/scripts) | Validation, contrôles croisés, génération de l'API, vérification des archives | TypeScript (tsx) |
| [`app/`](https://github.com/look1270/loici/tree/main/app) | Site : pages, composants, recherche | Nuxt 4 + Nuxt UI 4 + Tailwind 4 |
| [`robot/`](https://github.com/look1270/loici/tree/main/robot) | Robot de collecte | Python 3.9+ (requests, BeautifulSoup, pdfplumber) |
| [`tests/`](https://github.com/look1270/loici/tree/main/tests) | Tests des schémas, contrôles et recherche | node:test |
| [`.github/`](https://github.com/look1270/loici/tree/main/.github) | CI, robot, publication, gabarits d'issues et de PR | GitHub Actions |
| [`docs/modeles/`](https://github.com/look1270/loici/tree/main/docs/modeles) | Modèles de fichiers à copier | JSON |

## Chaîne de construction

1. **`scripts/construire-api.ts`** (lancé par `npm run dev` et `npm run generate`) :
   - charge chaque fichier de `donnees/` et le valide avec son schéma Zod (`scripts/lib/donnees.ts`) ;
   - applique les contrôles croisés entre fichiers (`scripts/lib/controles.ts`) ;
   - **échoue** à la moindre erreur : un site ne peut pas être construit avec des données invalides ;
   - écrit `public/api/v1/` (non versionné).
2. **`nuxt generate`** pré-rend toutes les pages (`/`, `/methodologie`, `/parlementaires`, une page par texte et par
   parlementaire, listées depuis `donnees/` dans [`nuxt.config.ts`](https://github.com/look1270/loici/blob/main/nuxt.config.ts)) et copie `public/` dans `.output/public/`.

## Le site

- **Rendu** : HTML pré-rendu pour la structure ; **les données sont lues dans le navigateur** à chaque visite
  (`useFetch` avec `server: false`, [`app/composables/useDonnees.ts`](https://github.com/look1270/loici/blob/main/app/composables/useDonnees.ts)).
  Une correction fusionnée est donc visible sans changer le code, et le HTML reste léger.
- **Recherche et filtres** : entièrement côté client sur `textes.json` ([`app/utils/recherche.ts`](https://github.com/look1270/loici/blob/main/app/utils/recherche.ts)),
  insensibles aux accents.
- **Pages** : `index.vue` (liste), `textes/[id].vue` (fiche), `personnalites.vue`, `parlementaires/index.vue` et `[id].vue`,
  `methodologie.vue`, `contribuer.vue`.
- **Personnalités** : déduites de `textes.json` par [`app/utils/personnalites.ts`](https://github.com/look1270/loici/blob/main/app/utils/personnalites.ts)
  (fonction pure, partagée avec le script `npm run chercher`).
- **Liens GitHub** : adresse du dépôt dans `app/app.config.ts` (`depot`), formulaires pré-remplis par `app/utils/github.ts`.
- **Composants principaux** : `BadgeStatut`, `ProgressionStatut`, `FriseEtapes`, `ResultatVote`, `HistoriqueRevisions`,
  `BlocActeurs`, `ListeSources`, `RefsSources`, `BoutonLirePlus`, `BadgeSourceNonOfficielle`, `Valeur` (affiche « Non renseigné »).
- **Sobriété** : télémétrie désactivée, polices système, icônes Lucide intégrées au paquet (aucun appel à l'API Iconify).
- **Préfixe de déploiement** : `app.baseURL` (variable `NUXT_APP_BASE_URL`) — `/loici/` sur GitHub Pages, `/` ailleurs.
  Les appels à l'API passent `baseURL` à `useFetch`.

## Pourquoi ces choix ?

| Choix | Raison |
|---|---|
| Fichiers JSON dans Git | Historique complet et public de chaque modification ; relecture par pull request ; aucun serveur à maintenir. |
| Validation identique en CI et au build | Une seule définition de « valide » ; impossible de publier une donnée refusée. |
| Site statique | Hébergement gratuit, rapide, résistant ; fonctionne sur connexion lente. |
| Données chargées côté client | HTML léger, mise en cache des JSON, API publique gratuite pour les réutilisateurs. |
| Robot qui propose sans publier | La machine trouve, l'humain vérifie. |
| Français partout (code compris) | Les contributeurs sont francophones. |
