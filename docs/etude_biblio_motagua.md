# Étude bibliographique : déchets flottants du Motagua vus par Sentinel-2

**Projet :** The 7th Continent – tracking floating debris from the Motagua River (Gulf of Honduras)
**Binôme :** Maxime MOROTTI, Léopold STIFFEL · EPF, Lab 2 RS pipeline

Les trois articles se complètent :

- **Biermann et al. (2020)** donne la **méthode** : l'indice FDI et la façon de séparer le plastique des autres matières.
- **Kikaki et al. (2020)** donne le **terrain** : notre zone, nos saisons et la taille des traînées de déchets à attendre.
- **Kikaki et al. (2022), MARIDA** donne la **vérité terrain** : des pixels annotés sur nos dates, pour vérifier nos résultats.

---

## 1. Biermann et al. (2020) : l'indice de détection (FDI)

> Biermann, L., Clewley, D., Martinez-Vicente, V., & Topouzelis, K. (2020). *Finding Plastic Patches in Coastal Waters using Optical Satellite Data*. **Scientific Reports**, 10, 5364. https://doi.org/10.1038/s41598-020-62298-z

**En bref.** Premier article à montrer que des amas de macroplastiques flottants sont **détectables sur Sentinel-2** et **distinguables des matières naturelles** (algues, bois, écume, pierre ponce). Les auteurs créent pour cela le **Floating Debris Index (FDI)**.

**Ce qu'il apporte :**

- **Le FDI** est adapté du Floating Algae Index. On mesure le proche infrarouge (NIR) et on lui soustrait une « ligne de base » tracée entre le red-edge (B6, 740 nm) et le SWIR (B11) :

  `FDI = R(B8) − [ R(B6) + (R(B11) − R(B6)) × (λB8 − λB4) / (λB11 − λB4) × 10 ]`

  Soustraire cette ligne de base rend l'indice peu sensible à l'atmosphère et aux reflets du soleil. On peut même détecter à travers une brume légère.
- **Seuil de détection :** un pixel doit être rempli à au moins **30 % de bouteilles ou de sacs**, ou 50 % de filets. Un objet isolé reste invisible. Il faut qu'un front ou un tourbillon ait rassemblé les déchets en amas.
- **Signatures spectrales :**
  - le plastique a un pic surtout dans le NIR ;
  - les algues réfléchissent aussi dans le vert et le red-edge ;
  - l'écume réfléchit surtout dans le vert et le rouge.
- **Séparer les matières :** le FDI dit *combien* de matière remplit le pixel, le NDVI dit *de quelle nature* elle est. Dans un graphique FDI × NDVI, chaque matière forme un groupe distinct. Un classifieur Naïve Bayes retrouve les plastiques suspectés dans **86 %** des cas.
- **Images testées :** Accra (31/10/2018), Da Nang (30/10/2019), Gulf Islands au Canada (18/07/2018), Écosse (20/04/2018). Les plastiques de Durban (24/04/2019) ont servi à l'entraînement.

**Pourquoi c'est intéressant pour nous :**

- C'est **notre indice principal** (étape 4 de la roadmap). Il est simple et utilise quatre bandes (B4, B6, B8, B11), donc il se code facilement dans un evalscript sentinelhub.
- Le graphique **FDI × NDVI** est exactement la méthode de notre étape 5, « Debris vs Sargassum ».
- **Point d'alerte :** les auteurs écrivent que la méthode marche le mieux en **eaux peu turbides**. Or le panache du Motagua est boueux. C'est ce qui justifie de cartographier le panache à part (NDTI), et c'est une limite à annoncer à l'oral.

---

## 2. Kikaki et al. (2020) : l'étude de cas du golfe du Honduras

> Kikaki, A., Karantzalos, K., Power, C. A., & Raitsos, D. E. (2020). *Remotely Sensing the Source and Transport of Marine Plastic Debris in Bay Islands of Honduras (Caribbean Sea)*. **Remote Sensing**, 12(11), 1727. https://doi.org/10.3390/rs12111727

**En bref.** Suivi sur six ans (2014–2019) des déchets plastiques dans le golfe du Honduras et autour des îles de la Baie. Les auteurs ont utilisé 340 images Sentinel-2, 125 images Landsat-8 et des images Planet, et ont vérifié sur place (sorties en bateau et en plongée avec le Roatán Marine Park). Le but n'est pas de créer un indice : il s'agit d'**identifier les sources, les saisons et les trajectoires** des déchets.

**Ce qu'il apporte :**

- **Sources :** 20 épisodes de pollution recensés. Les fleuves **Motagua (Guatemala)** et **Ulúa (Honduras)** sont les principales sources, puis le Tinto, le Cangrejal et l'Aguán.
- **Saison :** **d'août à mars**, surtout en septembre, octobre, novembre et janvier. Les rejets suivent les **fortes pluies**.
- **Forme :** des traînées denses de **6 km de long en moyenne** et de **1 à 40 m de large**. Elles sont surtout détectées **dans les panaches des fleuves** et le long des fronts.
- **Dérive :**
  - direction **sud-ouest vers nord-est**, à **environ 6 km par jour** (0,02 à 0,14 m/s) ;
  - cette vitesse suit celle des **courants** (r² = 0,75), mais pas celle du vent (r² = 0,01) ;
  - jusqu'à **170 km** de la source, sans zone d'accumulation fixe.
- **Surfaces détectées :** 0,23 km² en 2016, 0,5 km² en 2017 et 0,77 km² en 2018.
- **Plastique ou sargasses :** les sargasses ont un **pic NIR plus fort** et **absorbent plus dans le SWIR**. Leur réflectance augmente dans le visible, alors que celle du plastique fait l'inverse.
- **Limites citées par les auteurs :**
  - les **nuages** sont le principal obstacle : les images à plus de 25 % de nuages ont été rejetées ;
  - la dérive n'a pu être suivie que pour **13 épisodes sur 20**.
- Le Tableau 1 donne **toutes les dates d'images** où des déchets ont été vus.

**Pourquoi c'est intéressant pour nous :**

- Il **prouve que notre sujet est observable** : c'est la réponse directe au critère « sujet faisable » du prof.
- Il fixe nos **paramètres variables**, avec des arguments scientifiques : la période (septembre à novembre, après les pluies) et la zone (golfe du Honduras, tuile 16PCC).
- Il nous dit **quelle taille de déchets attendre** : des traînées souvent plus étroites qu'un pixel de 10 m. Seules les plus denses seront visibles.
- Il relie les déchets aux **panaches** (notre étape 3) et donne une **vitesse et une direction de dérive** pour comparer nos propres calculs sur plusieurs dates (étape 6).

---

## 3. Kikaki et al. (2022), MARIDA : la base de données de référence

> Kikaki, K., Kakogeorgiou, I., Mikeli, P., Raitsos, D. E., & Karantzalos, K. (2022). *MARIDA: A benchmark for Marine Debris detection from Sentinel-2 remote sensing data*. **PLOS ONE**, 17(1), e0262247. https://doi.org/10.1371/journal.pone.0262247 · Données : https://doi.org/10.5281/zenodo.5151941

**En bref.** C'est le **premier jeu de données ouvert** de pixels Sentinel-2 annotés pour les déchets marins. Il contient 63 scènes (2015–2021), 1 381 imagettes de 256 × 256 pixels et environ 837 000 pixels annotés en **15 classes** : déchets, sargasses denses ou éparses, bois et végétation, bateaux, nuages, eau claire, eau turbide, **eau chargée de sédiments**, écume, vagues, sillages, etc.

**Ce qu'il apporte :**

- **Notre zone est la mieux représentée :** la tuile **16PCC** (golfe du Honduras) compte 19 scènes et environ 533 000 pixels, soit la majorité du jeu de données.
- **Des positions exactes sur nos dates :**
  - **18/09/2020**, à 15.8362° N, 88.0221° W : grandes traînées, annotées avec une confiance élevée ;
  - **16/06/2018**, à 15.8272° N, 88.0475° W ;
  - **04/09/2016** : amas denses à l'embouchure du Motagua.
- **Modèles de référence :** une Random Forest (spectre + indices) obtient les meilleurs scores sur la classe déchets (IoU 0,67, F1 0,80). Les variables les plus utiles sont la texture, le **NDWI**, le **NDVI** et le **FDI**.
- **Les confusions à connaître :**
  - le **bois et la végétation** sont parfois impossibles à distinguer des déchets, justement le **18/09/2020 à l'embouchure du Motagua** ;
  - les **petits bateaux** sont pris pour des déchets ;
  - les **sargasses éparses** ressemblent aux déchets épars ;
  - l'**écume** crée elle aussi des confusions ;
  - l'eau **très turbide** rend l'annotation difficile (par exemple le 12/01/2017 au Honduras).

**Pourquoi c'est intéressant pour nous :**

- C'est notre **vérité terrain** pour l'étape 7. On peut superposer nos masques FDI aux annotations MARIDA sur la tuile 16PCC et mesurer ce qu'on détecte et ce qu'on rate.
- Il **confirme le choix des indices** : FDI, NDVI et NDWI font partie des variables les plus utiles.
- Il **liste les sources de fausses alarmes** : c'est la base de notre partie « limites » à l'oral.
- La classe « eau chargée de sédiments » est reconnue parfaitement par tous les modèles (score de 1). Le **panache est donc facile à isoler**, ce qui valide notre étape 3.
- **Piste d'amélioration :** entraîner une Random Forest sur MARIDA à la place de seuils fixés à la main.

---

## Synthèse

| | Biermann 2020 | Kikaki 2020 | MARIDA 2022 |
|---|---|---|---|
| **Rôle** | Méthode | Terrain et contexte | Vérification |
| **Ce qu'on réutilise** | Formule du FDI, graphique FDI × NDVI | Période, zone, taille des traînées, vitesse de dérive | Dates et positions de référence, classes, confusions connues |
| **Étapes de la roadmap** | 4, 5 | 1, 3, 6 | 7, 9 |

**Ce qu'on retient pour le pipeline :**

1. **Bandes :** B2, B3, B4, B6, B8, B11, plus la couche SCL pour les nuages.
2. **Indices :**
   - **FDI** pour détecter ;
   - **NDVI** pour séparer déchets et sargasses ;
   - **MNDWI** (B3/B11, Xu 2006) pour masquer la terre. Le NDWI (B3/B8) classait le cœur turbide du panache en terre (les sédiments réfléchissent dans le NIR) ; dans le SWIR, même l'eau turbide reste sombre ;
   - **NDTI** pour le panache.
3. **Période :** septembre à novembre, après de fortes pluies, sur des images avec peu de nuages (les auteurs rejetaient au-delà de 25 %).
4. **Ce qu'on détecte vraiment :** des « débris flottants » (plastique mélangé à du bois et à des végétaux), pas du plastique pur.
5. **Correction atmosphérique :** les trois articles utilisent ACOLITE sur des images L1C. Nous utiliserons des images **L2A (Sen2Cor)** via sentinelhub. Biermann cite des travaux montrant que Sen2Cor convient aussi, mais nos seuils devront être **recalibrés**. C'est un point à mentionner à l'oral.

**Dates Sentinel-2 à tester (tuile 16PCC et environs) :** 04/09/2016, 24/09/2016, 14/10/2016, 09/10/2017, 14/09/2018, 19/09/2018, 14/10/2018, 24/10/2018 et 18/09/2020. Sources : Kikaki 2020, Tableau 1 ; MARIDA, Tableau 1.
