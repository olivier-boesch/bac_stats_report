# bac_stats_report

Outils en ligne de commande qui lisent des exports CSV Cyclades du
baccalauréat et produisent des rapports statistiques au format PDF
(ReportLab + matplotlib, graphiques vectoriels).

Deux scripts indépendants :

- **`bac_stats_report`** — résultats de Terminale (1er groupe + 2nd groupe).
- **`premieres_stats_report`** — épreuves anticipées de Première (Français
  écrit/oral, Mathématiques).

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## `bac_stats_report` — résultats de Terminale

Génère :
- une page Établissement
- une page par série (Générale, STI2D, ST2S, STMG)
- une page Philosophie et une page Grand oral (tableau + graphiques par
  série, et par classe pour Philosophie)
- une page par spécialité (toutes séries), avec sous-pages par groupe de
  spécialité si `--groupes` est fourni
- une page de statistiques complémentaires (écarts de notes et de points de
  jury au 2nd groupe)
- une liste finale de tous les candidats avec leurs notes

```bash
python bac_stats_report GROUPE1.csv GROUPE2.csv -o rapport.pdf
python bac_stats_report GROUPE1.csv GROUPE2.csv -o rapport.pdf --session "2026"
python bac_stats_report GROUPE1.csv GROUPE2.csv -o rapport.pdf --etablissement "Lycée X"
python bac_stats_report GROUPE1.csv GROUPE2.csv -o rapport.pdf --groupes GROUPES.csv
python bac_stats_report GROUPE1.csv GROUPE2.csv -o rapport.pdf --grayscale
```

`GROUPE1.csv` / `GROUPE2.csv` sont les exports Cyclades « Session normale 1er
groupe » et « Session normale 2nd groupe », tels quels. `--groupes` est un
export établissement optionnel et distinct (colonnes « Numéro national »,
« spé A », « spé B ») pour ventiler les spécialités de Générale par groupe
d'enseignement, et les séries technologiques par classe.

Voir `python bac_stats_report --help` pour toutes les options.

## `premieres_stats_report` — épreuves anticipées de Première

Génère une page par matière (Français écrit, Français oral, Français —
moyenne écrit/oral, Mathématiques), chacune avec un tableau et des
graphiques ventilés par série puis par classe, et une liste finale des
candidats avec leurs notes.

```bash
python premieres_stats_report PREMIERES.csv -o rapport_premieres.pdf
python premieres_stats_report PREMIERES.csv -o rapport.pdf --session "2026"
python premieres_stats_report PREMIERES.csv -o rapport.pdf --etablissement "Lycée X"
python premieres_stats_report PREMIERES.csv -o rapport.pdf --groupes-maths GROUPES.csv
python premieres_stats_report PREMIERES.csv -o rapport.pdf --grayscale
```

`PREMIERES.csv` est l'export Cyclades des épreuves de Première, tel quel.
`--groupes-maths` est un fichier optionnel et distinct (colonnes « Division
de classe », « Groupe de mathématiques », « INE », « Nom candidat », « Prénom
candidat ») pour ajouter, sur la page Mathématiques, un tri par groupe
d'enseignement indépendant de la série et de la classe.

Voir `python premieres_stats_report --help` pour toutes les options.

## Options communes

- `--etablissement` : nom affiché sur le rapport (détecté automatiquement
  depuis le CSV si omis).
- `--session` : session affichée (ex. `2026`).
- `--grayscale` / `--niveaux-de-gris` : rendu en niveaux de gris (couleurs +
  hachures) pour une impression laser monochrome fidèle. Les graphiques sont
  éclaircis pour rester légers à l'impression ; le reste du document (tableaux,
  titres) garde une conversion de gris standard.

## Format d'entrée

Exports Cyclades tels quels (bloc de « Critères de recherche » en tête,
séparateur variable, notes en virgule décimale). Les scripts retrouvent
automatiquement la ligne d'en-tête et gèrent les colonnes dupliquées
(ex. plusieurs colonnes « Mathématiques - Ponctuel » selon le sujet/la série).

## Données sensibles

Les CSV Cyclades et les PDF générés contiennent des données nominatives
d'élèves : `.gitignore` les exclut du dépôt (`*.csv`, `*.pdf`).
