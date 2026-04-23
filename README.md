# Computer Vision Notebooks

Ce projet regroupe plusieurs notebooks d'entrainement et d'inference pour comparer des modeles de detection d'objets SOTA, en privilegiant les solutions open source et utilisables commercialement.

L'objectif est de pouvoir tester, affiner et comparer plusieurs familles de modeles sur le meme dataset, avec des sorties standardisees pour analyser les performances, la qualite des predictions et la facilite d'integration.

## Modeles couverts

- RF-DETR
- RT-DETR
- YOLOv8 (KerasCV)

## Arborescence

- `DATA/` : dataset commun du projet
  - `annotations/` : fichiers COCO
  - `configs/` : configuration du dataset
  - `images/` : images d'entrainement et de test
- `Notebook - RFDETR/` : notebook RF-DETR et ses sorties locales
- `Notebook - RTDETR/` : notebook RT-DETR, modele local et sorties locales
- `Notebook - YOLOV8/` : notebook YOLOv8, export du modele et predictions

## Structure des donnees

Les notebooks ont ete ajustes pour retrouver automatiquement le dossier `DATA/` en remontant l'arborescence du projet.
Chaque notebook conserve ses artefacts locaux dans son propre dossier afin d'eviter les conflits entre experiments.

## Demarrage rapide

1. Ouvrir le notebook du modele a comparer.
2. Executer les cellules dans l'ordre.
3. Verifier que le chemin vers `DATA/` est detecte correctement dans la premiere cellule de configuration.
4. Lancer l'entrainement ou l'inference selon le besoin.

## Resultats produits

Selon le notebook, les sorties sont enregistrees dans le dossier local du modele, par exemple:

- checkpoints d'entrainement
- `predictions_test.json`
- export du modele finetune
- fichiers de mapping des classes

## Comparaison des modeles

Le projet sert a comparer les modeles selon plusieurs criteres:

- qualite des predictions
- precision et rappel sur le dataset
- temps d'entrainement
- temps d'inference
- simplicite de configuration
- compatibilite avec un usage commercial

## Licence et usage commercial

Le fait qu'un modele soit open source ne veut pas automatiquement dire qu'il est librement utilisable commercialement.
Avant toute utilisation en production ou dans un cadre commercial, verifier:

- la licence du modele
- la licence des poids preentaines
- la licence du dataset
- les dependances tierces utilisees par le notebook

Ce projet est pense pour faciliter cette evaluation en centralisant les notebooks et les resultats de comparaison.

## Notes

- Les chemins internes des notebooks ont ete faits pour fonctionner meme si les notebooks sont places dans des sous-dossiers differents.
- Le dossier `DATA/` doit rester a la racine du projet.
- Les dossiers `models/` et `outputs/` restent proches de chaque notebook lorsqu'ils sont utilises localement.
