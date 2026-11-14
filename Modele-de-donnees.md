# Modèle de données

Toutes les données vivent dans [`donnees/`](https://github.com/look1270/loici/tree/main/donnees), **un fichier JSON par objet**, versionné dans Git.
Les schémas exacts sont dans [`schemas/`](https://github.com/look1270/loici/tree/main/schemas) (Zod) ; cette page les décrit en français.

```
donnees/
├── textes/            un fichier par texte législatif       → schemas/texte.ts
├── sources/           un fichier par source                 → schemas/source.ts
├── parlementaires/    un fichier par député ou sénateur     → schemas/acteurs.ts
├── partis/            un fichier par parti                  → schemas/acteurs.ts
├── referentiels/      listes partagées                      → schemas/referentiels.ts
│   ├── legislatures.json
│   ├── commissions.json
│   ├── themes.json
│   └── domaines-officiels.json
└── LICENSE.md         licence ODbL
```

## Conventions communes

- **Tous les champs sont obligatoires.** Inconnu → `null` (affiché « Non renseigné »). Champ absent → refus.
- **Aucun champ supplémentaire** n'est accepté (objets stricts) : une faute de frappe dans un nom de champ est détectée.
- **Identifiants** : minuscules, chiffres et tirets (`^[a-z0-9]+(-[a-z0-9]+)*$`). Le fichier s'appelle `<id>.json`.
- **Dates** : `AAAA-MM-JJ` complètes. Une date imprécise s'écrit `null`. Aucune date dans le futur.
- **`source_ids`** : au moins une source, sans doublon, chacune existant dans `donnees/sources/`.

## Source (`donnees/sources/<id>.json`)

| Champ | Type | Règle |
|---|---|---|
| `id` | identifiant | Préfixe `src-` par convention. |
| `url` | URL http(s) | Unique parmi toutes les sources (sauf deux versions d'un même PDF aux empreintes différentes). |
| `titre` | texte 3–400 | Recopié tel quel. |
| `nom` | texte 2–150 | Émetteur. |
| `type` | `officielle` \| `presse` | Doit correspondre à `domaines-officiels.json`. |
| `format` | `page_web` \| `pdf` | |
| `date_publication` | date \| null | ≤ `date_consultation`. |
| `date_consultation` | date | |
| `url_archive` | lien Wayback | `https://web.archive.org/web/AAAAMMJJhhmmss/<url>` — même adresse que `url`. |
| `empreinte_sha256` | hex 64 \| null | Réservée aux PDF. |

## Texte (`donnees/textes/<id>.json`)

| Champ | Type | Règle |
|---|---|---|
| `id` | identifiant | `pl-`, `ppl-`, `plf-`, `loi-<numéro>-`… |
| `titre_officiel` | texte 10–600 | Intitulé exact. |
| `numero_depot` | texte \| null | |
| `type` | `projet_de_loi` \| `proposition_de_loi` \| `projet_de_loi_ratification_ordonnance` | Détermine l'auteur attendu. |
| `nature` | `ordinaire` \| `organique` \| `constitutionnelle` \| `finances` \| null | |
| `statut` | statut | = statut de la dernière étape qui en porte un. |
| `legislature_id` | identifiant \| null | Dans `legislatures.json`. |
| `resume` | texte 150–700 | Neutre. |
| `themes` | identifiants | Dans `themes.json`. |
| `numero_loi` | texte \| null | Uniquement si `statut = promulgue`. |
| `document_principal_source_id` | identifiant | Ouvert par « Lire plus » ; doit figurer dans `source_ids`. |
| `acteurs` | liste d'acteurs | Au moins un `auteur`. |
| `etapes` | liste d'étapes | Au moins une, dans l'ordre chronologique. |
| `revisions` | liste de révisions | Peut être vide. |
| `source_ids` | sources | |
| `mis_a_jour_le` | date | Aucune étape datée après. |

### Acteur

```json
{ "role": "auteur", "acteur": { "genre": "gouvernement", "ministre": "…", "ministere": "…" },
  "commission_id": null, "source_ids": ["src-…"] }
{ "role": "rapporteur", "acteur": { "genre": "parlementaire", "parlementaire_id": "…" },
  "commission_id": "…", "source_ids": ["src-…"] }
```

- `role` : `auteur`, `rapporteur` ou `cosignataire`.
- Projet de loi / ratification → auteur `gouvernement` (une seule fois). Proposition de loi → auteur `parlementaire`.
- Rapporteur et cosignataire sont toujours des parlementaires ; seul le rapporteur a un `commission_id`.

### Étape

| Champ | Règle |
|---|---|
| `id` | Unique dans le texte. |
| `date` | date \| null ; les dates connues sont croissantes. |
| `statut` | statut atteint à l'issue de l'étape, ou `null` (ex. Conseil des ministres). |
| `organe` | `gouvernement`, `bureau`, `commission`, `pleniere`, `conseil_constitutionnel`, `presidence`. |
| `chambre` | `assemblee_nationale` \| `senat` — obligatoire pour bureau/commission/plénière, `null` ailleurs. |
| `commission_id` | Seulement si `organe = commission` ; commission de la même chambre. |
| `libelle` | Description courte et factuelle. |
| `vote` | Seulement en commission ou en plénière, sinon `null`. |

Aucun changement de statut n'est possible après `promulgue` ou `retire`.

### Vote

| Champ | Règle |
|---|---|
| `resultat` | `adopte` \| `rejete` ; cohérent avec le statut de l'étape. |
| `pour`, `contre`, `abstention`, `votants` | entiers ≥ 0 ou `null` ; un texte « adopté » a plus de pour que de contre. |
| `unanimite` | `true` seulement si la source l'écrit ; incompatible avec des voix contre. |

### Révision

| Champ | Règle |
|---|---|
| `type` | `amendement` ou `version`. |
| `numero`, `date`, `article_vise` | ou `null`. |
| `etape_id` | Étape du même texte, ou `null`. |
| `auteur` | acteur ou `null`. |
| `description` | 10–600 caractères. |
| `extrait_avant`, `extrait_apres` | Citations ≤ 1 500 caractères, ou `null`. |
| `sort` | `adopte`/`rejete`/`retire` — amendements seulement. |
| `empreinte_sha256` | Versions seulement (PDF de la nouvelle version). |

## Parlementaire (`donnees/parlementaires/<id>.json`)

`id`, `nom`, `prenoms` (ou `null`), `mandats` (au moins un, une législature au plus une fois), `source_ids`.

Chaque **mandat** : `legislature_id`, `chambre` (= chambre de la législature), `mode_designation` (`elu`/`nomme`/`null` ;
un nommé n'a pas de circonscription), `circonscription`, `parti_id`, `groupe_parlementaire`, `date_debut`, `date_fin`, `source_ids`.

## Parti (`donnees/partis/<id>.json`)

`id`, `nom`, `sigle` (ou `null`), `source_ids`.

## Référentiels

| Fichier | Contenu |
|---|---|
| `legislatures.json` | `id`, `chambre`, `libelle`, `date_debut`, `date_fin`, `source_ids` |
| `commissions.json` | `id`, `chambre`, `nom`, `sigle`, `source_ids` |
| `themes.json` | `id`, `libelle` |
| `domaines-officiels.json` | `domaine` (ex. `assnat.ci`, sous-domaines inclus), `institution` |

Les modèles à copier sont dans [`docs/modeles/`](https://github.com/look1270/loici/tree/main/docs/modeles).
