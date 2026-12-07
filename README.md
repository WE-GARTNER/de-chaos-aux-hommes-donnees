# De Chaos aux hommes : la généalogie de la mythologie grecque

Généalogie de la mythologie grecque, de Chaos aux fondateurs de Rome : 421 figures et 216 unions (parents, enfants, variantes), 1187 passages d'auteurs antiques cités par figure (Hésiode, Homère, Apollodore, Pausanias, Ovide, Hygin), 33 lieux et 42 étapes géographiques pour six grandes lignées.

Jeu de données du site [dechaosauxhommes.com](https://dechaosauxhommes.com/). Version 1.0.0, 2026-12-07. Langue : français.

## Fichiers

| Fichier | Contenu |
|---|---|
| `genealogie.json` | Figures et unions en un seul fichier, avec licence et citation |
| `figures.csv` | Une ligne par figure : `id`, `nom`, `grec`, `categorie`, `age`, `genre`, `description`, `url` |
| `unions.csv` | Une ligne par union : `parents`, `enfants` (identifiants séparés par un espace), `type`, `note` |
| `passages.csv` | Une ligne par passage cité : `figure`, `nom`, `auteur`, `oeuvre`, `passage`, `parents` donnés par le passage, `variante`, `ce_que_dit_le_texte` |
| `lieux.csv` | Lieux de la carte des grandes maisons : `id`, `nom`, `latitude`, `longitude`, `precision` |
| `etapes.csv` | Déplacements des six lignées : `maison`, `etape`, `lieux`, `figures`, `texte`, `sources` |

## Conventions

- `id` est l'identifiant stable d'une figure ; il donne l'adresse de sa fiche : `https://dechaosauxhommes.com/figures/<id>/` (les `_` deviennent des `-`).
- `genre` : `m`, `f`, ou un pluriel (`mp`, `fp`, `xp`) pour un groupe (les Muses, les Cyclopes).
- `type` d'une union : `filiation` (ordinaire), `special` (naissance prodigieuse), `variant` (autre version de la filiation),
  `creation` (figure façonnée, non enfantée), `lignee` (descendance lointaine, générations résumées).
- Une figure a une filiation principale et, quand les auteurs divergent, des unions `variant`.
- Les passages ont été relus dans le texte (traductions Evelyn-White, Murray, Frazer, More et Jones, sur theoi.com) ;
  le champ `parents` d'un passage ne dit que ce que dit ce passage. Méthode : https://dechaosauxhommes.com/sources/.
- Les coordonnées d'un lieu sont celles du site antique ou de son identification traditionnelle ; pour une région, un point en son centre.

## Licence et citation

Données sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr) : réutilisation libre, y compris commerciale,
à condition de citer la source et d'indiquer les changements.

> Ludovic Baumgartner, « De Chaos aux hommes : la généalogie de la mythologie grecque », version 1.0.0, 2026, WE GARTNER, https://dechaosauxhommes.com/donnees/.

DOI (toutes versions) : [10.5281/zenodo.24935859](https://doi.org/10.5281/zenodo.24935859).

Aussi sur data.gouv.fr (Licence Ouverte 2.0) : https://www.data.gouv.fr/datasets/6b16b57b26cef4a0744c4308/

Le fichier `CITATION.cff` donne la même référence dans un format lisible par les outils.

## Signaler une erreur

Une filiation, un passage ou une graphie à corriger : ouvrez un ticket sur ce dépôt, en donnant l'auteur antique et le passage.
