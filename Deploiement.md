# Déploiement

Le site est **100 % statique** : `npm run generate` produit `.output/public/` (pages + `api/v1/`), à servir tel quel.
Aucun serveur, aucune base de données.

## GitHub Pages (hébergement actuel)

🌐 **https://look1270.github.io/loici/**

Le workflow [`.github/workflows/pages.yml`](https://github.com/look1270/loici/blob/main/.github/workflows/pages.yml) publie le site **à chaque push sur `main`**
(donc à chaque fusion de pull request) :

1. `npm ci`
2. `npm run valider` — aucune donnée invalide n'est publiée ;
3. `npm run generate` avec `NUXT_APP_BASE_URL=/<nom-du-dépôt>/` ;
4. ajout de `.nojekyll` (pour que GitHub serve le dossier `_nuxt/`) ;
5. envoi et déploiement via `actions/upload-pages-artifact` et `actions/deploy-pages`.

Délai entre la fusion et la mise en ligne : environ une minute. Suivi : [Actions → Publication GitHub Pages](https://github.com/look1270/loici/actions/workflows/pages.yml).

**Configuration** (déjà faite) : [*Settings → Pages*](https://github.com/look1270/loici/settings/pages) → *Source* : **GitHub Actions**.

**Redéployer à la main** : *Actions → Publication GitHub Pages → Run workflow*.

### Domaine personnalisé

1. Dans *Settings → Pages → Custom domain*, saisir le domaine (ex. `loici.ci`) ; créer l'enregistrement DNS indiqué.
2. Dans `pages.yml`, remplacer `NUXT_APP_BASE_URL: /${{ github.event.repository.name }}/` par `NUXT_APP_BASE_URL: /`.
3. Mettre à jour les liens du wiki et du README.

## Cloudflare Pages (alternative)

| Réglage | Valeur |
|---|---|
| Commande de build | `npm run generate` |
| Dossier publié | `.output/public` |
| Variable d'environnement | `NODE_VERSION` = `24` |

Le site est alors servi à la racine (`/`) : ne pas définir `NUXT_APP_BASE_URL`.

## Autre hébergeur statique

N'importe quel serveur de fichiers convient (Netlify, S3, nginx…) :

```bash
npm ci
NUXT_APP_BASE_URL=/ npm run generate     # ou /sous-dossier/ si le site n'est pas à la racine
# publier .output/public/
```

## Vérifier un déploiement

```bash
curl -s https://look1270.github.io/loici/api/v1/meta.json      # « genere_le » = date de la dernière construction
```

Le pied de page du site affiche aussi « Données générées le … ».
