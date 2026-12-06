# PotholeMap

**Détection, suivi et cartographie des nids-de-poule dans des vidéos de route.**

[![Application Hugging Face](https://img.shields.io/badge/Demo-Hugging%20Face%20Spaces-yellow)](https://huggingface.co/spaces/Maryembrr/potholemap)

Projet de vision par ordinateur (3e année, cycle ingénieur en informatique), de type **détection et suivi d'objets dans des vidéos**. Une vidéo de route entre dans le système ; il en sort une vidéo annotée, un fichier CSV des défauts uniques et une carte interactive.

![Application PotholeMap](results/demo/formulaire.PNG)

| Résultats clés | Valeur |
|---|---|
| Modèle | YOLOv8n fine-tuné (2 classes : `pothole`, `pothole_repair`) |
| mAP50 global (validation, 80 époques) | 0,656 |
| mAP50 `pothole` / `pothole_repair` | 0,578 / 0,734 |
| Suivi | ByteTrack, avec filtrage des pistes |
| Vitesse d'inférence | environ 2,5 ms par image (GPU Tesla T4) |
| Application | en ligne sur Hugging Face Spaces |

## Sommaire

1. [Contexte et objectifs](#1-contexte-et-objectifs)
2. [Approche et pipeline](#2-approche-et-pipeline)
3. [Données](#3-données)
4. [Résultats du modèle](#4-résultats-du-modèle)
5. [Tests sur vidéos](#5-tests-sur-vidéos)
6. [Application et utilisation](#6-application-et-utilisation)
7. [Reproductibilité](#7-reproductibilité)
8. [Structure du dépôt](#8-structure-du-dépôt)
9. [Limites et perspectives](#9-limites-et-perspectives)
10. [Difficultés rencontrées](#10-difficultés-rencontrées)
11. [Équipe](#11-équipe)
12. [Références et licence](#12-références-et-licence)

---

## 1. Contexte et objectifs

**Domaine :** mobilité et entretien des routes.

**Problème.** Les communes inspectent leurs routes à la main, ce qui est lent et coûteux. Un nid-de-poule non signalé peut provoquer un accident ou endommager des véhicules. Un détecteur appliqué image par image compte plusieurs fois le même défaut, car un nid-de-poule reste visible pendant de nombreuses images.

| Entrée | Système | Sortie |
|---|---|---|
| Une vidéo de route (et, en option, une trace GPX) | Détection, suivi, filtrage, gravité, position | Vidéo annotée, CSV des défauts uniques, carte interactive |

**Objectifs :**

1. Entraîner un détecteur de nids-de-poule et de zones réparées sur RDD2022 (résultat : mAP50 de 0,656 sur la validation).
2. Suivre chaque défaut d'une image à l'autre pour ne le compter qu'une fois.
3. Estimer une gravité relative et associer une position à chaque défaut.
4. Fournir une application utilisable en ligne et un code reproductible.

**Difficultés scientifiques et techniques :** défauts petits et peu contrastés, plaques d'égout, ombres et réparations qui ressemblent à des trous, annotations parfois ambiguës, écart entre les images du jeu de données et les vidéos réelles, identifiants de suivi parfois instables.

---

## 2. Approche et pipeline

![Pipeline PotholeMap](results/pipeline_potholemap.png)

| Étape | Description |
|---|---|
| Détection | YOLOv8n détecte `pothole` et `pothole_repair`. Seuil de confiance de **0,15** dans le pipeline vidéo, pour garder plus de candidats avant le suivi |
| Suivi | ByteTrack associe les boîtes d'une image à l'autre et attribue un identifiant à chaque défaut |
| Filtre des pistes | Une piste est gardée si elle dure au moins 5 images traitées (`min_frames = 5`) et si sa confiance maximale atteint 0,40 (`min_conf = 0.40`). La classe finale est la classe majoritaire sur la piste. L'application traite une image sur deux (`stride = 2`) |
| Gravité relative | Aire relative de la piste, calculée avec l'**aire médiane** de ses boîtes : `faible` (< 0,002), `moyen` (0,002 à < 0,006), `élevé` (≥ 0,006). La gravité est abaissée d'un niveau si la confiance maximale est inférieure à 0,5. Les zones réparées sont classées `réparé`. Score = aire médiane × confiance maximale × 100 |
| Position GPS | Instant de première apparition, puis interpolation sur la trace GPX ou sur un trajet simulé |
| Sorties | Vidéo annotée, `defauts.csv`, `carte.html` |

La gravité est un **indicateur relatif**, pas une mesure physique. **Sans trace GPX, les coordonnées sont simulées** : un trajet en ligne droite est parcouru pendant la durée de la vidéo.

### Choix techniques

- **YOLOv8n** : modèle léger et rapide (environ 2,5 ms par image sur GPU), pré-entraîné sur COCO (transfert d'apprentissage), et intégré dans la même bibliothèque que ByteTrack.
- **ByteTrack** : suivi par association des détections, disponible directement dans Ultralytics.
- **Détection par boîtes englobantes** plutôt que segmentation : le sujet porte sur le comptage et la localisation des défauts, et le jeu de données fournit des boîtes.
- **Alternative envisagée :** un modèle plus grand (YOLOv8s), plus précis mais plus lent ; il n'a pas été entraîné dans ce projet.

### Apports du projet

- Fine-tuning de YOLOv8n et choix du seuil de confiance à partir d'un balayage précision / rappel / F1.
- Entraînement prolongé (50 puis 80 époques) et comparaison.
- Analyse des échecs (images ratées, fausses alarmes, rappel selon la taille).
- Filtrage des pistes, gravité relative à l'aire médiane, position GPS et carte.
- Application Gradio déployée sur Hugging Face Spaces.

### Architecture de YOLOv8n

![Architecture YOLOv8n](results/architecture_yolov8.png)

| Élément | Valeur |
|---|---|
| Entrée | 640 × 640 × 3 |
| Backbone | Conv, C2f, SPPF |
| Neck | PAN-FPN (Upsample, Concat, C2f) |
| Tête `Detect` | 3 échelles : P3 80 × 80 × 64, P4 40 × 40 × 128, P5 20 × 20 × 256 |
| Classes | 2 |
| Taille | 129 couches, 3 011 238 paramètres, 8,2 GFLOPs |
| Fonction de perte | 7,5 × box (CIoU) + 0,5 × cls (BCE) + 1,5 × dfl |

---

## 3. Données

- **Jeu de données :** RDD2022 (Road Damage Detection 2022), sous-ensembles **Czech** et **Japan**.
- **Liens :** [page du jeu de données sur Figshare](https://figshare.com/articles/dataset/RDD2022_-_The_multi-national_Road_Damage_Dataset_released_through_CRDDC_2022/21431547) et [dépôt des auteurs](https://github.com/sekilab/RoadDamageDetector).
- **Licence :** celle publiée par les auteurs sur la page du jeu de données. Les images ne sont pas redistribuées dans ce dépôt.
- **Classes retenues :** `pothole` (nid-de-poule) et `pothole_repair` (zone réparée).
- **Annotations :** PASCAL VOC (XML), converties au format YOLO par [`src/convert_and_split.py`](src/convert_and_split.py), avec répartition stratifiée (`random_state = 42`). Vérification visuelle des boîtes : `results/verification_boites.png`.
- **Configuration :** [`data.yaml`](data.yaml). Documentation détaillée : [`dataset.md`](dataset.md).

| Ensemble | Images | Images sans défaut | Instances |
|---|---|---|---|
| Entraînement | 9 334 | 6 117 | n. d. |
| Validation | 2 667 | 1 748 | 1 240 (450 `pothole`, 790 `pothole_repair`) |

L'entraînement et toutes les mesures de ce dépôt utilisent ces deux ensembles. Les mesures sont faites sur la validation, qui sert aussi à choisir le meilleur modèle : elles sont donc légèrement optimistes.

**Prétraitements.** Les images sont redimensionnées à 640 × 640 à l'entraînement (Ultralytics).

**Augmentations** (valeurs par défaut d'Ultralytics) : mosaïque (désactivée sur les 10 dernières époques), retournement horizontal (probabilité 0,5), variations de teinte, saturation et luminosité (0,015 / 0,7 / 0,4), changement d'échelle (0,5), translation (0,1), effacement aléatoire (0,4), RandAugment, ainsi que flou, niveaux de gris et CLAHE avec une probabilité de 0,01.

---

## 4. Résultats du modèle

Toutes les mesures portent sur le jeu de validation (2 667 images).

### 4.1 Modèle de référence (`weights/best.pt`, 50 époques)

| Classe | Précision | Rappel | mAP50 | mAP50-95 |
|---|---|---|---|---|
| `pothole` | 0,651 | 0,487 | 0,556 | 0,256 |
| `pothole_repair` | 0,650 | 0,754 | 0,742 | 0,459 |
| Toutes | 0,650 | 0,621 | 0,649 | 0,358 |

Précision et rappel sont lus par Ultralytics au seuil de confiance où le F1 est maximal.

![Courbes d'entraînement](results/results.png)

### 4.2 Choix du seuil de confiance (classe `pothole`, modèle de référence)

| Seuil | Précision | Rappel | F1 |
|---|---|---|---|
| 0,10 | 0,348 | 0,680 | 0,460 |
| 0,15 | 0,442 | 0,633 | 0,520 |
| 0,20 | 0,515 | 0,598 | 0,553 |
| **0,25** | 0,566 | 0,553 | **0,560** |
| 0,30 | 0,630 | 0,499 | 0,557 |
| 0,35 | 0,702 | 0,460 | 0,556 |
| 0,50 | 0,825 | 0,338 | 0,479 |

- **Détection simple : seuil 0,25**, qui donne le meilleur F1.
- **Pipeline vidéo : seuil 0,15**, pour garder plus de candidats avant le suivi et le filtrage des pistes. Ce sont deux contextes différents.
- Le rappel de 0,487 du tableau 4.1 correspond au seuil de F1 maximal choisi par Ultralytics, et non au seuil de 0,25 (rappel de 0,553).
- Détails : [`results/seuil_confiance.md`](results/seuil_confiance.md).

### 4.3 Entraînement prolongé (50 contre 80 époques)

Les mAP sont calculés à `conf = 0.001` ; la précision et le rappel de `pothole` sont lus à `conf = 0.25`.

| Modèle | mAP50 global | mAP50 `pothole` | P `pothole` | R `pothole` | mAP50 `pothole_repair` |
|---|---|---|---|---|---|
| `best.pt` (50 époques) | 0,648 | 0,555 | 0,566 | 0,553 | 0,742 |
| `best_v2.pt` (80 époques) | 0,656 | 0,578 | 0,561 | 0,573 | 0,734 |

- Le `mAP50-95` global est de 0,359 pour les deux modèles.
- Fausses alarmes à `conf = 0.25` (sur 1 748 images sans défaut) : 44 avec `best.pt`, 56 avec `best_v2.pt`. Images avec nid-de-poule raté (sur 310) : 94 pour les deux.
- **Décision :** `weights/best_v2.pt` est utilisé par l'application, `weights/best.pt` reste la référence. Le gain sur `pothole` (+0,023 de mAP50, +0,020 de rappel) est une **tendance** : un seul entraînement par modèle et davantage de fausses alarmes sur les images propres.
- Détails : [`results/comparaison_essais.md`](results/comparaison_essais.md) et [`results/essai_plus_longtemps/`](results/essai_plus_longtemps/).

### 4.4 Analyse des échecs (modèle de référence, seuil 0,25)

- 94 images sur 310 contenant un nid-de-poule n'en ont aucun de détecté (environ 30 %).
- 44 fausses alarmes sur 1 748 images sans défaut (environ 2,5 %).
- Rappel selon la taille du défaut : petits 0,50, moyens 0,57, grands 0,55. **La taille n'est pas le facteur principal des échecs.**
- La matrice de confusion ne montre aucune confusion entre `pothole` et `pothole_repair` : les erreurs sont des oublis ou des fausses alarmes sur le fond.
- Causes observées : contraste faible avec l'asphalte, défauts éloignés ou peu marqués, ombres et taches sombres, plaques d'égout et grilles, rustines et réparations, annotations douteuses ou manquantes.

| Nid-de-poule raté (vérité terrain en vert) | Fausse alarme probable (boîte bleue) |
|---|---|
| ![Raté](results/failures/fn_Czech_Czech_000645.jpg) | ![Fausse alarme](results/failures/fp_Czech_Czech_002662.jpg) |

Tous les exemples commentés : [`results/failures/commentaires.md`](results/failures/commentaires.md).

![Matrice de confusion normalisée](results/confusion_matrix_normalized.png)

---

## 5. Tests sur vidéos

Le pipeline complet (détection, suivi, filtre, gravité, GPS) a été testé sur **trois extraits** d'une même vidéo de route (720 × 480, 145 s, 8 571 images), avec les paramètres de la section 2. Les vidéos de test ne sont pas incluses dans ce dépôt.

| | Test 1 | Test 2 | Test 3 | Total |
|---|---|---|---|---|
| Détections image par image | 143 | 97 | 95 | 335 |
| Pistes brutes | 9 | 8 | 5 | 22 |
| Pistes conservées | 5 | 3 | 2 | 10 |
| Zones réparées conservées | 0 | 0 | 0 | 0 |

- **Ces résultats sont descriptifs : ce n'est pas une mesure de précision**, faute de vérité terrain annotée sur ces extraits.
- **Inspection visuelle des 10 pistes conservées :** 3 zones dégradées probables (identifiants 5, 6 et 7 du test 1, qui semblent correspondre à une même zone), 2 cas ambigus, 3 fausses détections probables (débris, objets de rue) et 2 cas non confirmés.
- Avec l'aire médiane, les 10 pistes sont classées `élevé` : les seuils de gravité devraient être recalibrés pour cette caméra.
- Détails : [`results/comptage_videos.md`](results/comptage_videos.md), [`results/test_video.md`](results/test_video.md) et [`results/resultats.md`](results/resultats.md).

Exemple de sortie de l'application (tableau des défauts uniques et carte) :

![Défauts et carte](results/demo/Defauts_Carte.PNG)

---

## 6. Application et utilisation

### Application en ligne

<https://huggingface.co/spaces/Maryembrr/potholemap> (Hugging Face Spaces, ZeroGPU).

![Résumé de l'analyse](results/demo/Description.PNG)

Après l'analyse d'une vidéo (avec trace `.gpx` ou trajet simulé), l'interface fournit :

1. la **vidéo annotée** (boîtes `pothole` / `pothole_repair` et identifiants de suivi) ;
2. un **résumé** : durée analysée, détections brutes, défauts uniques après filtrage ;
3. le **tableau des défauts uniques** ;
4. une **carte interactive** (trajet et défauts, colorés selon la gravité) ;
5. l'**export CSV**.

> **Conseil :** utiliser un clip court (15 à 20 secondes) pour obtenir un traitement rapide et économiser le quota GPU.

| Réglage | Valeur par défaut | Effet |
|---|---|---|
| Seuil de détection | 0,15 | Plus bas : plus de détections et de fausses alarmes |
| Traiter 1 image sur N | 2 | Plus grand : plus rapide, suivi moins précis |
| Durée minimale d'une piste | 5 images | Les pistes plus courtes sont ignorées |
| Confiance maximale minimale | 0,40 | Les pistes moins sûres sont ignorées |

### En local

```bash
git clone https://github.com/MaryemBourourou/potholemap.git
cd potholemap
pip install -r app/requirements.txt
python app/app.py
```

`ffmpeg` doit être installé pour que la vidéo annotée soit lisible dans le navigateur.

### En ligne de commande

```bash
python src/pipeline.py --video clip.mp4 --modele weights/best_v2.pt \
    --lat0 48.8566 --lon0 2.3522 --lat1 48.8606 --lon1 2.3376 \
    --stride 2 --out sorties
```

Avec une trace réelle, remplacer les quatre coordonnées par `--gpx trace.gpx`. Fichiers produits dans le dossier de sortie : `annotee.mp4`, `defauts.csv`, `carte.html`.

Colonnes de `defauts.csv` : `id`, `classe`, `gravite`, `score`, `confiance_max`, `aire_rel`, `nb_images`, `temps_s`, `lat`, `lon`.

---

## 7. Reproductibilité

| Ressource | Référence |
|---|---|
| Code | <https://github.com/MaryemBourourou/potholemap> (dernier commit de la branche `main`) |
| Démo | <https://huggingface.co/spaces/Maryembrr/potholemap> |
| Modèles | `weights/best.pt` (référence, 50 époques), `weights/best_v2.pt` (80 époques) |
| Dataset | RDD2022, sous-ensembles Czech et Japan (liens en section 3) |
| Documentation | Ultralytics YOLOv8 (<https://docs.ultralytics.com>) |

| Environnement | Entraînement de référence | Entraînement prolongé |
|---|---|---|
| Plateforme | Google Colab | Kaggle |
| Ultralytics | 8.4.216 | 8.4.218 |
| PyTorch | 2.14.1 | 2.11.0 (CUDA 13.0) |
| Python | 3.13.16 | 3.13.16 |
| GPU | Tesla T4 | Tesla T4 (14 912 MiB) |

**Pour reproduire le travail :**

1. Télécharger RDD2022 (sous-ensembles Czech et Japan, liens en section 3).
2. Convertir et répartir les données avec `src/convert_and_split.py` (enchaînement complet dans `notebooks/01_dataset_et_entrainement.ipynb`).
3. Entraîner le modèle de référence :

   ```python
   from ultralytics import YOLO
   model = YOLO("yolov8n.pt")
   model.train(data="data.yaml", epochs=50, imgsz=640, batch=16, device=0)
   ```

4. Prolonger l'entraînement de 30 époques à partir de `best.pt` : `notebooks/02-jour5-entrainement.ipynb`.
5. Lancer le pipeline et l'application : `notebooks/03-jour6-application.ipynb`, `src/pipeline.py` et `app/app.py`.

Dépendances d'entraînement : `requirements.txt`. Dépendances de l'application : `app/requirements.txt` et `app/packages.txt`.

---

## 8. Structure du dépôt

```
potholemap/
├── README.md
├── requirements.txt            dépendances d'entraînement
├── data.yaml                   configuration du dataset
├── dataset.md                  source, classes, découpage
├── app/
│   ├── app.py                  application Gradio
│   ├── requirements.txt
│   └── packages.txt
├── src/
│   ├── convert_and_split.py    préparation du dataset
│   └── pipeline.py             détection, suivi, gravité, GPS, carte
├── notebooks/
│   ├── 01_dataset_et_entrainement.ipynb
│   ├── 02-jour5-entrainement.ipynb
│   └── 03-jour6-application.ipynb
├── weights/
│   ├── best.pt                 référence (50 époques)
│   └── best_v2.pt              entraînement prolongé (80 époques)
└── results/
    ├── demo/                   captures de l'application
    ├── essai_plus_longtemps/   courbes et matrices de l'entraînement prolongé
    ├── failures/               exemples d'échecs et commentaires
    ├── architecture_yolov8.png, pipeline_potholemap.png
    ├── resultats.md, seuil_confiance.md, comparaison_essais.md
    ├── comptage_videos.md, test_video.md, difficultes.md
    └── courbes, matrices de confusion, vérification des boîtes
```

---

## 9. Limites et perspectives

**Limites**

- Un seul entraînement par modèle ; mesures sur la validation, qui sert aussi à choisir le meilleur modèle.
- Fausses alarmes parmi les détections ; débris et éléments de route qui perturbent la détection.
- Un même défaut peut recevoir plusieurs identifiants si le suivi perd puis recrée une piste.
- Gravité relative, pas une mesure physique.
- Coordonnées GPS simulées en l'absence de trace GPX.
- Inspection visuelle qualitative sur les vidéos : pas de précision ni de rappel mesurés.
- Écart de domaine possible entre RDD2022 et d'autres caméras.

**Perspectives**

- Tester davantage de vidéos réelles, annotées manuellement pour une évaluation chiffrée.
- Utiliser des coordonnées GPS réelles synchronisées avec la vidéo.
- Améliorer la continuité des identifiants et réduire les fausses alarmes.
- Recalibrer les seuils de gravité et calibrer la caméra pour estimer des dimensions physiques.
- Comparer avec un modèle plus grand (YOLOv8s).

---

## 10. Difficultés rencontrées

Les difficultés techniques rencontrées et les solutions retenues sont détaillées dans [`results/difficultes.md`](results/difficultes.md).

---

## 11. Équipe

| Membre | Contributions |
|---|---|
| Maryem Bourourou | Données, conversion, entraînement, évaluation, analyse des échecs, choix du seuil, pipeline et application |
| Eya Bouallegue (GitHub : Eyablg-ops) | Tests sur vidéos, filtrage des pistes, gravité (aire médiane), carte, démonstration |

---

## 12. Références et licence

- Arya, D. et al., *RDD2022: A multi-national image dataset for automatic road damage detection*, 2022.
- Ultralytics, *YOLOv8*, documentation : <https://docs.ultralytics.com>.
- Zhang, Y. et al., *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*, ECCV 2022.

**Licences.** Ce projet universitaire est publié à des fins pédagogiques. Ultralytics YOLOv8 est distribué sous licence AGPL-3.0. Le jeu de données RDD2022 reste soumis à la licence de ses auteurs (voir la section 3).
