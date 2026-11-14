# Ajouter un texte

Ce guide pas à pas résume [CONTRIBUTING.md](https://github.com/look1270/loici/blob/main/CONTRIBUTING.md), qui fait foi. Le format exact de chaque champ est
décrit dans [[Modèle de données|Modele-de-donnees]].

> Vérifiez d'abord que le texte n'est pas déjà recensé : cherchez-le sur le [site](https://look1270.github.io/loici/) ou dans
> [`donnees/textes/`](https://github.com/look1270/loici/tree/main/donnees/textes).

> **Une file de relecture existe** : [`import/donnees_lois_ci/RELECTURE.md`](https://github.com/look1270/loici/blob/main/import/donnees_lois_ci/RELECTURE.md)
> liste environ 80 textes repérés par une extraction automatique, à vérifier puis saisir. Choisissez-en un, suivez ce guide,
> et cochez sa case dans la même pull request. Ne recopiez jamais un statut ou une date de la file sans le vérifier.

## Étape 1 — Trouver la source officielle

Cherchez le texte sur le site de l'Assemblée nationale, du Sénat, du Gouvernement (communiqués du Conseil des ministres)
ou dans le Journal officiel. Notez l'adresse exacte de la page ou du PDF.

## Étape 2 — Archiver la source

Ouvrez <https://web.archive.org/save>, collez l'adresse, lancez l'archivage, puis copiez le lien obtenu :

```
https://web.archive.org/web/20261114040658/https://www.gouv.ci/…
```

Le lien d'archive doit pointer vers **la même adresse** que la source. Sans archive, la source est refusée.
La CI vérifie en ligne que l'archive existe vraiment.

## Étape 3 — Créer le fichier de la source

Copiez [`docs/modeles/source.json`](https://github.com/look1270/loici/blob/main/docs/modeles/source.json) vers `donnees/sources/<id>.json` :

```json
{
  "id": "src-gouv-ccm-2026-10-14",
  "url": "https://www.gouv.ci/_actualite-article.php?recordID=…",
  "titre": "Communiqué du Conseil des ministres du mercredi 14 octobre 2026",
  "nom": "Gouvernement de Côte d'Ivoire",
  "type": "officielle",
  "format": "page_web",
  "date_publication": "2026-10-14",
  "date_consultation": "2026-11-14",
  "url_archive": "https://web.archive.org/web/20261114040658/https://www.gouv.ci/…",
  "empreinte_sha256": null
}
```

- Le **nom du fichier** doit être exactement `<id>.json`.
- `type` : `officielle` si le domaine figure dans `domaines-officiels.json`, sinon `presse`.
- Pour un PDF, `format: "pdf"` et son empreinte : `shasum -a 256 fichier.pdf` (macOS/Linux) ou
  `certutil -hashfile fichier.pdf SHA256` (Windows).
- Une source déjà présente se **réutilise** : la CI refuse deux fichiers décrivant la même adresse.

## Étape 4 — Créer le fichier du texte

Copiez [`docs/modeles/texte.json`](https://github.com/look1270/loici/blob/main/docs/modeles/texte.json) vers `donnees/textes/<id>.json`.

Conventions d'identifiant :

| Type | Préfixe | Exemple |
|---|---|---|
| Projet de loi | `pl-` | `pl-2026-plan-national-developpement-2026-2030` |
| Proposition de loi | `ppl-` | `ppl-2026-…` |
| Projet de loi de finances | `plf-` | `plf-2027-budget-etat` |
| Loi promulguée | `loi-<numéro>-` | `loi-2019-870-representation-femme-assemblees-elues` |

Remplissez ensuite :

1. **l'identité** : titre officiel exact, type, nature, numéros (ou `null`), législature, thèmes ;
2. **le résumé** : 3 à 5 lignes neutres ;
3. **les acteurs** : Gouvernement (ministre, ministère) ou parlementaire auteur ; rapporteur et commission ;
4. **le parcours** (`etapes`), dans l'ordre chronologique, chaque étape avec ses sources ;
5. **les révisions**, s'il y en a ;
6. `document_principal_source_id` : la source ouverte par « Lire plus » (de préférence le PDF ou le Journal officiel) ;
7. `mis_a_jour_le` : la date du jour.

Le `statut` du texte doit être celui de la **dernière étape qui en porte un**.

## Étape 5 — Vérifier en local (conseillé)

```bash
npm install
npm run valider   # liste toutes les erreurs, fichier par fichier
npm run dev       # voir la fiche sur http://localhost:3000
```

## Étape 6 — Ouvrir la pull request

Remplissez le gabarit proposé. La CI vérifie vos données et l'existence des archives ; chaque erreur est annotée sur le
fichier concerné. Corrigez, poussez à nouveau. Une personne de l'équipe relit **chaque source** avant de fusionner.
Après fusion, le site est republié automatiquement.

## Erreurs fréquentes

| Message | Cause | Solution |
|---|---|---|
| `Toute donnée factuelle doit citer au moins une source` | `source_ids` vide | Ajouter au moins une source. |
| `Lien d'archive Wayback Machine attendu` | Lien d'archive mal formé | Format `https://web.archive.org/web/AAAAMMJJhhmmss/<adresse>`. |
| Source « officielle » hors des domaines officiels | Article de presse déclaré officiel | Mettre `"type": "presse"`. |
| Référence vers une source inexistante | Faute de frappe dans un identifiant | Vérifier que `donnees/sources/<id>.json` existe. |
| Date dans le futur | Erreur de saisie | Corriger la date. |
| Identifiant invalide | Majuscules, accents ou espaces | Minuscules, chiffres et tirets uniquement. |
| Champ manquant | Champ supprimé au lieu de `null` | Remettre le champ avec la valeur `null`. |
