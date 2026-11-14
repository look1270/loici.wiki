# Développement local

## Prérequis

- **Node.js 22+** (24 recommandé, voir [`.nvmrc`](https://github.com/look1270/loici/blob/main/.nvmrc)) — `nvm use` le sélectionne.
- **Python 3.9+** pour le robot.
- Git.

## Installation

```bash
git clone https://github.com/look1270/loici.git
cd loici
npm install          # lance aussi « nuxt prepare »
```

## Commandes

| Commande | Effet |
|---|---|
| `npm run dev` | Génère l'API puis lance le site sur http://localhost:3000 (rechargement à chaud). |
| `npm run valider` | Valide toutes les données (mêmes règles que la CI), liste toutes les erreurs. |
| `npm test` | Tests TypeScript (schémas, contrôles croisés, recherche). |
| `npm run verifier:types` | Vérification des types des scripts et schémas. |
| `npx nuxt typecheck` | Vérification des types des pages. |
| `npm run chercher -- <termes>` | Recherche dans `donnees/` (titre, année, numéro, ministre, parlementaire) ; sans terme, liste tous les textes. |
| `npm run chercher -- --personnalites [nom]` | Personnalités et nombre de textes portés. Ajoutez `--json` pour une sortie JSON. |
| `npm run importer -- <fichier.json>` | Transforme une extraction automatique externe en file de relecture dans `import/<nom>/` (`RELECTURE.md` + `candidats.json`). Rien n'est publié. |
| `npm run api` | Génère seulement `public/api/v1/`. |
| `npm run generate` | Construit le site statique dans `.output/public/`. |
| `npm run preview` | Sert le site généré. |
| `npm run verifier:archives -- donnees/sources/<id>.json` | Vérifie en ligne que les archives Wayback existent. |

Tester le préfixe GitHub Pages :

```bash
NUXT_APP_BASE_URL=/loici/ npm run generate
mkdir -p /tmp/site && cp -R .output/public /tmp/site/loici
python3 -m http.server -d /tmp/site 8000     # http://localhost:8000/loici/
```

## Robot

```bash
python -m pip install -r robot/requirements.txt
PYTHONPATH=robot python -m loici_robot --essai
(cd robot && python -m unittest -v)
```

Voir [[Robot de collecte|Robot-de-collecte]].

## Conventions

- **Français** pour l'interface, les commentaires, les noms de variables et de fonctions.
- **Commentaires** : expliquer le *pourquoi*, surtout pour les règles liées aux sources.
- **Accessibilité** : WCAG AA (contrastes, libellés, clavier ; la couleur n'est jamais la seule information).
- **Légèreté** : site consulté surtout sur téléphone ; pas de dépendance superflue.
- **Toute nouvelle règle de validation s'accompagne d'un test.**
- Une modification de [`schemas/api.ts`](https://github.com/look1270/loici/blob/main/schemas/api.ts) est une modification de l'API publique.

## Structure d'une modification typique

| Je veux… | Fichiers |
|---|---|
| Ajouter un champ à un texte | `schemas/texte.ts`, `docs/modeles/texte.json`, tous les `donnees/textes/*.json`, tests, affichage dans `app/` |
| Ajouter une règle croisée | `scripts/lib/controles.ts` + `tests/controles.test.ts` |
| Ajouter un domaine officiel | `donnees/referentiels/domaines-officiels.json` |
| Ajouter un thème | `donnees/referentiels/themes.json` |
| Modifier un libellé de statut | `app/utils/libelles.ts` |
| Ajouter un collecteur | `robot/loici_robot/collecteurs/` + tests |
