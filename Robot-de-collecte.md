# Robot de collecte

Le robot ([`robot/`](https://github.com/look1270/loici/tree/main/robot), Python) lit chaque jour les sources officielles et **propose** de nouvelles sources
par pull request. **Il ne publie jamais directement** : un humain relit et fusionne.

## Ce qu'il fait

```
05 h 17 UTC (tous les jours, workflow robot.yml)
   │
   ├─ 1. Collecteurs : repèrent les pages nouvelles
   │     • gouv.ci — communiqués du Conseil des ministres (adoption des projets de loi et d'ordonnances)
   │     • assnat.ci — articles de l'Assemblée nationale (activités parlementaires, lois) et leurs PDF
   │
   ├─ 2. Pour chaque découverte : archive Wayback Machine (réutilisée si < 30 jours),
   │     empreinte SHA-256 des PDF, écriture de donnees/sources/<id>.json
   │
   ├─ 3. Veille : revérifie les sources existantes (rotation sur 7 jours)
   │     → nouvelle version d'un PDF (empreinte changée), lien mort
   │
   ├─ 4. Validation : npm run valider (mêmes règles qu'une contribution humaine)
   │
   └─ 5. Pull request « Robot de collecte : propositions à relire » sur la branche robot/collecte
         ou issue si un site a changé de structure / si les propositions sont invalides
```

Le robot ne propose que des **sources**. Relier une source à un texte (nouvelle étape, nouveau texte, révision)
reste un travail humain, car il demande de lire et de comprendre le document.

## Politesse envers les sites

Réglages dans [`robot/loici_robot/config.py`](https://github.com/look1270/loici/blob/main/robot/loici_robot/config.py) :

| Réglage | Valeur | Variable |
|---|---|---|
| Respect de `robots.txt` (y compris `Crawl-delay`) | toujours | — |
| Pause minimale entre deux requêtes vers un même site | 3 s | `LOICI_PAUSE` |
| Délai de réponse maximal | 45 s | — |
| Essais en cas d'erreur réseau ou 5xx | 3 | — |
| Taille maximale d'un PDF téléchargé | 50 Mo | — |
| Pages nouvelles examinées par collecteur et par exécution | 15 | `LOICI_MAX_PAGES` |
| Rotation de la veille | 7 jours | — |

Le robot s'identifie clairement : `LoiCI-robot/<version> (observatoire citoyen open source …; +<adresse du dépôt>)`.
Les PDF sont téléchargés, analysés (empreinte, métadonnées) puis **supprimés** : aucun document n'est conservé.

## Relire une pull request du robot

Pour chaque case de la liste :

1. ouvrez l'adresse **et** son archive ; vérifiez le titre et la date ;
2. reliez la source au texte concerné (nouveau texte, nouvelle étape, nouvelle révision) — voir [[Ajouter un texte|Ajouter-un-texte]] ;
3. supprimez les sources sans intérêt législatif.

⚠️ **Ne poussez pas de commit sur `robot/collecte`** tant que le robot la met à jour : il ne l'écraserait pas, mais
cesserait de la mettre à jour. Fusionnez d'abord, puis complétez dans une nouvelle pull request.

## Quand le robot ouvre une issue

| Issue | Signification | Action |
|---|---|---|
| « un site source a changé » | La structure HTML d'un site a évolué ; le collecteur ne la reconnaît plus. | Adapter le collecteur dans `robot/loici_robot/collecteurs/` et sa fixture de test. |
| « propositions invalides » | Le robot a produit des données refusées par la validation. | Lire l'extrait de validation, corriger le robot. |

Codes de sortie : `0` normal · `2` un site a changé ou un collecteur a échoué · `1` erreur du robot.

## Lancer le robot en local

```bash
python -m pip install -r robot/requirements.txt
PYTHONPATH=robot python -m loici_robot --essai                 # n'archive rien, n'écrit rien
PYTHONPATH=robot python -m loici_robot --collecteurs assnat --sans-veille --max-pages 3
(cd robot && python -m unittest -v)                             # tests hors ligne (fixtures HTML)
```

| Option | Effet |
|---|---|
| `--essai` | Aucune demande d'archive, aucun fichier écrit. |
| `--collecteurs …` | Limite aux collecteurs nommés (`gouv_conseil_ministres`, `assnat`). |
| `--sans-veille` | Ne revérifie pas les sources existantes. |
| `--veille-complete` | Revérifie toutes les sources (au lieu de la rotation). |
| `--max-pages N` | Pages nouvelles examinées par collecteur. |
| `--racine`, `--rapport`, `--issue` | Chemins du dépôt, du rapport et du texte d'issue. |

Lancer manuellement dans GitHub : [Actions → Robot de collecte → Run workflow](https://github.com/look1270/loici/actions/workflows/robot.yml) (case « Essai » disponible).

## Ajouter un collecteur

1. Créer `robot/loici_robot/collecteurs/<site>.py` avec une fonction `collecter(ctx)` qui produit des `Decouverte`.
2. Lever `StructureChangee` si la page attendue n'a plus la forme prévue (déclenche une issue, jamais une donnée fausse).
3. L'enregistrer dans `COLLECTEURS` de [`__main__.py`](https://github.com/look1270/loici/blob/main/robot/loici_robot/__main__.py).
4. Ajouter des fixtures HTML dans `robot/tests/fixtures/` et des tests : **aucun test ne contacte un site réel**.

Prochain collecteur prévu : **senat.ci** (P1).
