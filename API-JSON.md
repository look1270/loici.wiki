# API JSON

Les données de LoiCI sont publiées en **fichiers JSON statiques**, en lecture libre, sans clé ni limite,
sous **licence [ODbL 1.0](https://github.com/look1270/loici/blob/main/donnees/LICENSE.md)**. Le site lui-même ne lit rien d'autre.

**Base :** `https://look1270.github.io/loici/api/v1/`

| Fichier | Contenu |
|---|---|
| [`meta.json`](https://look1270.github.io/loici/api/v1/meta.json) | Date de génération, licence, effectifs. |
| [`textes.json`](https://look1270.github.io/loici/api/v1/textes.json) | Liste légère de tous les textes (statut, dates, éléments de filtre). |
| `textes/<id>.json` | Fiche complète d'un texte **avec toutes ses sources**. |
| [`parlementaires.json`](https://look1270.github.io/loici/api/v1/parlementaires.json) | Parlementaires et mandats. |
| `parlementaires/<id>.json` | Fiche d'un parlementaire avec ses sources. |
| [`partis.json`](https://look1270.github.io/loici/api/v1/partis.json) | Partis. |
| [`referentiels.json`](https://look1270.github.io/loici/api/v1/referentiels.json) | Législatures, commissions, thèmes, domaines officiels. |

Le contrat est défini dans [`schemas/api.ts`](https://github.com/look1270/loici/blob/main/schemas/api.ts) : toute modification de ce fichier est une modification
de l'API publique. Un changement incompatible donnera lieu à un nouveau chemin (`/api/v2/`).

## `textes.json` — entrée de liste

```jsonc
{
  "id": "loi-2019-870-representation-femme-assemblees-elues",
  "titre_officiel": "…",
  "numero_depot": null,
  "numero_loi": "2019-870",
  "type": "projet_de_loi",
  "nature": "ordinaire",
  "statut": "promulgue",
  "legislature_id": null,
  "annee": 2019,                    // année de la première étape datée
  "date_depot": "…",                // première étape « depose »
  "chambre_depot": "assemblee_nationale",
  "date_promulgation": "2019-10-14",
  "date_derniere_etape": "…",       // tri « activité la plus récente »
  "themes": ["elections-et-vie-politique"],
  "commission_ids": [],
  "auteurs_gouvernement": [{ "ministre": null, "ministere": "…" }],
  "parlementaires": [{ "id": "…", "role": "rapporteur" }],
  "parti_ids": [],                  // vide si la législature est inconnue : jamais deviné
  "source_officielle": true,        // false → badge « Source non officielle »
  "mis_a_jour_le": "2026-11-14"
}
```

## `textes/<id>.json` — fiche complète

Le texte complet (voir [[Modèle de données|Modele-de-donnees]]) plus un objet `sources` indexé par identifiant :

```jsonc
{
  "id": "…", "titre_officiel": "…", "etapes": [ … ], "revisions": [ … ], "source_ids": ["src-…"],
  "sources": { "src-…": { "url": "…", "url_archive": "…", "type": "officielle", … } }
}
```

## `meta.json`

```json
{ "genere_le": "2026-11-14T14:11:39.000Z", "licence": "ODbL-1.0",
  "effectifs": { "textes": 3, "parlementaires": 0, "partis": 0, "sources": 15 } }
```

## Exemples

```bash
# Tous les textes promulgués
curl -s https://look1270.github.io/loici/api/v1/textes.json | jq '.[] | select(.statut=="promulgue") | .titre_officiel'

# Les sources officielles d'un texte
curl -s https://look1270.github.io/loici/api/v1/textes/plf-2027-budget-etat.json \
  | jq '.sources[] | select(.type=="officielle") | {titre, url, url_archive}'
```

```js
const textes = await fetch("https://look1270.github.io/loici/api/v1/textes.json").then((r) => r.json());
const enCours = textes.filter((t) => !["promulgue", "rejete", "retire", "declare_non_conforme"].includes(t.statut));
```

## Réutilisation

- Citez **« LoiCI, sous licence ODbL »** avec un lien vers le site.
- L'ODbL impose de partager sous la même licence une base dérivée que vous rediffusez.
- Les fichiers sont mis en cache par le navigateur ; `meta.json` indique la date de génération.
- Les données brutes, avec leur historique complet, sont aussi dans le dépôt : [`donnees/`](https://github.com/look1270/loici/tree/main/donnees).
