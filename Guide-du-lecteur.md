# Guide du lecteur

Ce guide explique comment lire le site [LoiCI](https://look1270.github.io/loici/). Aucun compte n'est nécessaire.

## 1. Trouver un texte

La page d'accueil liste **tous les textes recensés**. En haut :

- **Recherche instantanée** : les résultats s'affichent pendant la saisie. Vous pouvez taper :
  - des mots du titre (`budget`, `femme`) ;
  - une **année** (`2019`) : début du parcours, dépôt, promulgation ou dernière étape ;
  - un numéro de loi (`2019-870`) ou de dépôt ;
  - le nom d'une **personnalité** : ministre porteur ou parlementaire (`Coulibaly`) ;
  - ou les combiner (`budget 2027`), dans n'importe quel ordre.

  La recherche ignore les accents et les majuscules (« representation femme » trouve « représentation de la femme »).
  Dès 3 lettres, les **personnalités correspondantes** sont proposées sous la barre de recherche.
- **Tous les textes** : sans recherche ni filtre, la liste affiche l'ensemble des textes recensés ;
  « Afficher tous les textes » efface la recherche.
- **Filtres** : statut, type de texte, thème, législature, année. Ils se combinent.

Chaque carte montre le titre officiel, le statut, le type et la date la plus récente connue.

## 2. Lire une fiche texte

Une fiche (`/textes/<identifiant>`) contient, dans l'ordre :

| Bloc | Ce qu'il montre |
|---|---|
| **Statut** | Où en est le texte, avec une barre de progression du parcours normal. |
| **Résumé** | 3 à 5 lignes factuelles, sans opinion. |
| **Acteurs** | Qui porte le texte : le Gouvernement (ministre, ministère) ou un parlementaire ; le rapporteur et sa commission. |
| **Parcours** | Frise chronologique des étapes : Conseil des ministres, dépôt, commission, plénière, Sénat, Conseil constitutionnel, promulgation. |
| **Votes** | Pour / contre / abstentions / votants, quand la source les publie. « À l'unanimité » seulement si la source l'écrit. |
| **Révisions** | Amendements et nouvelles versions, avec de courts extraits « avant / après ». |
| **Sources** | Toutes les sources, avec émetteur, type, dates et lien d'archive. |
| **Lire plus** | Ouvre le document original sur le site officiel, ou son archive si le site ne répond plus. |

Les petites références numérotées à côté d'une information renvoient aux sources qui la prouvent.

## 3. Comprendre les statuts

Parcours normal :

| Code | Libellé | Signification |
|---|---|---|
| `depose` | Déposé | Le texte a été déposé au bureau d'une chambre. |
| `en_commission` | En commission | Il est examiné par une commission permanente. |
| `adopte_en_commission` | Adopté en commission | La commission l'a adopté. |
| `adopte_en_pleniere` | Adopté en plénière | Une chambre l'a voté en séance plénière. |
| `au_senat` | Au Sénat | Il est transmis à la seconde chambre. |
| `adopte_definitivement` | Adopté définitivement | Le Parlement a terminé son examen. |
| `promulgue` | Promulgué | Le Président de la République l'a promulgué : c'est une loi. |

Sorties possibles : **Rejeté** (`rejete`), **Retiré** (`retire`), **Déclaré non conforme** par le Conseil constitutionnel (`declare_non_conforme`).

## 4. Types de texte

- **Projet de loi** : proposé par le Gouvernement (adopté d'abord en Conseil des ministres).
- **Proposition de loi** : proposée par un ou plusieurs parlementaires.
- **Ratification d'ordonnance** : projet de loi qui ratifie une ordonnance prise par le Président.

## 5. Les badges et mentions

- **« Non renseigné »** : l'information n'a pas été trouvée dans une source. LoiCI ne devine jamais.
- **« Source non officielle »** : le texte n'est appuyé que par la presse ; aucune source officielle n'a encore été trouvée.
  Prudence : l'information reste à confirmer.
- **« Données générées le … »** : date de la dernière génération du site.

## 6. Fiches parlementaires

`/parlementaires` liste les députés et sénateurs recensés, avec leurs mandats (chambre, législature, circonscription,
parti) et les textes qu'ils ont portés. Chaque mandat est lui aussi sourcé.

## 7. Personnalités

`/personnalites` liste les **ministres porteurs** et les **parlementaires** liés aux textes, classés par **nombre de textes
portés** (rôle d'auteur ou de porteur au nom du Gouvernement), avec la liste de leurs textes et leur rôle
(porteur, rapporteur, cosignataire). Tout est déduit des fiches : un ministre non renseigné n'est jamais deviné, et les
nombres ne comptent que les textes recensés par LoiCI.

## 8. Vérifier par soi-même

Chaque source affiche deux liens : l'**original** et la **copie archivée** (Wayback Machine). Si un site officiel
modifie ou supprime une page, l'archive garde la version consultée par LoiCI.

Une erreur ? Le bouton **« Signaler une erreur »** de chaque fiche ouvre un formulaire GitHub déjà rempli avec
l'adresse et le titre de la fiche. Voir aussi la page [Contribuer](https://look1270.github.io/loici/contribuer) et
[[Contribuer sans GitHub|Contribuer-sans-GitHub]].
