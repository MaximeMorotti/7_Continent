# Literature review: Motagua floating debris seen by Sentinel-2

**Project:** The 7th Continent – tracking floating debris from the Motagua River (Gulf of Honduras)
**Team:** Maxime MOROTTI, Léopold STIFFEL · EPF, Lab 2 RS pipeline

*(French original: [etude_biblio_motagua.md](etude_biblio_motagua.md))*

The three articles complement each other:

- **Biermann et al. (2020)** gives the **method**: the FDI index and how to separate plastic from other materials.
- **Kikaki et al. (2020)** gives the **field context**: our area, our seasons and the size of the debris windrows to expect.
- **Kikaki et al. (2022), MARIDA** gives the **ground truth**: annotated pixels on our dates, to check our results.

---

## 1. Biermann et al. (2020): the detection index (FDI)

> Biermann, L., Clewley, D., Martinez-Vicente, V., & Topouzelis, K. (2020). *Finding Plastic Patches in Coastal Waters using Optical Satellite Data*. **Scientific Reports**, 10, 5364. https://doi.org/10.1038/s41598-020-62298-z

**In short.** First article to show that patches of floating macroplastics are **detectable on Sentinel-2** and **distinguishable from natural materials** (seaweed, wood, sea foam, pumice). To do so, the authors created the **Floating Debris Index (FDI)**.

**What it brings:**

- **The FDI** is adapted from the Floating Algae Index. The near-infrared (NIR) is measured and a "baseline" drawn between the red-edge (B6, 740 nm) and the SWIR (B11) is subtracted from it:

  `FDI = R(B8) − [ R(B6) + (R(B11) − R(B6)) × (λB8 − λB4) / (λB11 − λB4) × 10 ]`

  Subtracting this baseline makes the index weakly sensitive to the atmosphere and to sun glint. Detection is even possible through light haze.
- **Detection threshold:** a pixel must be filled with at least **30 % bottles or bags**, or 50 % nets. An isolated object remains invisible: a front or an eddy must have gathered the debris into patches.
- **Spectral signatures:**
  - plastic peaks mostly in the NIR;
  - seaweed also reflects in the green and the red-edge;
  - sea foam reflects mostly in the green and the red.
- **Separating materials:** the FDI tells *how much* matter fills the pixel, the NDVI tells *what kind* of matter it is. In an FDI × NDVI plot, each material forms a distinct cluster. A Naïve Bayes classifier finds the suspected plastics in **86 %** of cases.
- **Images tested:** Accra (31/10/2018), Da Nang (30/10/2019), Gulf Islands in Canada (18/07/2018), Scotland (20/04/2018). The Durban plastics (24/04/2019) were used for training.

**Why it matters for us:**

- It is **our main index** (roadmap step 4). It is simple and uses four bands (B4, B6, B8, B11), so it is easy to code with sentinelhub.
- The **FDI × NDVI** plot is exactly the method of our step 5, "Debris vs Sargassum".
- **Warning:** the authors state that the method works best in **low-turbidity waters**. The Motagua plume is muddy. This is why we map the plume separately (NDTI), and it is a limitation to state during the oral defense.

---

## 2. Kikaki et al. (2020): the Gulf of Honduras case study

> Kikaki, A., Karantzalos, K., Power, C. A., & Raitsos, D. E. (2020). *Remotely Sensing the Source and Transport of Marine Plastic Debris in Bay Islands of Honduras (Caribbean Sea)*. **Remote Sensing**, 12(11), 1727. https://doi.org/10.3390/rs12111727

**In short.** Six-year monitoring (2014–2019) of plastic debris in the Gulf of Honduras and around the Bay Islands. The authors used 340 Sentinel-2 images, 125 Landsat-8 images and Planet images, and checked in the field (boat and diving surveys with the Roatán Marine Park). The goal is not to create an index but to **identify the sources, seasons and trajectories** of the debris.

**What it brings:**

- **Sources:** 20 pollution events recorded. The **Motagua (Guatemala)** and **Ulúa (Honduras)** rivers are the main sources, followed by the Tinto, the Cangrejal and the Aguán.
- **Season:** **from August to March**, especially September, October, November and January. Releases follow **heavy rains**.
- **Shape:** dense windrows **6 km long on average** and **1 to 40 m wide**. They are mostly detected **inside river plumes** and along fronts.
- **Drift:**
  - direction **south-west to north-east**, at **about 6 km per day** (0.02 to 0.14 m/s);
  - this speed follows that of the **currents** (r² = 0.75), but not that of the wind (r² = 0.01);
  - up to **170 km** from the source, with no fixed accumulation zone.
- **Detected areas:** 0.23 km² in 2016, 0.5 km² in 2017 and 0.77 km² in 2018.
- **Plastic or Sargassum:** Sargassum has a **stronger NIR peak** and **absorbs more in the SWIR**. Its reflectance increases in the visible, whereas that of plastic does the opposite.
- **Limitations cited by the authors:**
  - **clouds** are the main obstacle: images with more than 25 % clouds were rejected;
  - drift could only be tracked for **13 events out of 20**.
- Table 1 gives **every image date** on which debris was seen.

**Why it matters for us:**

- It **proves that our subject is observable**: the direct answer to the teacher's "feasible subject" criterion.
- It sets our **variable parameters** on scientific grounds: the period (September to November, after the rains) and the area (Gulf of Honduras, tile 16PCC).
- It tells us **what debris size to expect**: windrows often narrower than a 10 m pixel. Only the densest ones will be visible.
- It links debris to **plumes** (our step 3) and gives a **drift speed and direction** to compare with our own multi-date computations (step 6).

---

## 3. Kikaki et al. (2022), MARIDA: the reference dataset

> Kikaki, K., Kakogeorgiou, I., Mikeli, P., Raitsos, D. E., & Karantzalos, K. (2022). *MARIDA: A benchmark for Marine Debris detection from Sentinel-2 remote sensing data*. **PLOS ONE**, 17(1), e0262247. https://doi.org/10.1371/journal.pone.0262247 · Data: https://doi.org/10.5281/zenodo.5151941

**In short.** The **first open dataset** of annotated Sentinel-2 pixels for marine debris. It contains 63 scenes (2015–2021), 1,381 patches of 256 × 256 pixels and about 837,000 annotated pixels in **15 classes**: marine debris, dense or sparse Sargassum, natural organic material (wood and vegetation), ships, clouds, marine water, turbid water, **sediment-laden water**, foam, waves, wakes, etc.

**What it brings:**

- **Our area is the best represented:** tile **16PCC** (Gulf of Honduras) holds 19 scenes and about 533,000 pixels, i.e. most of the dataset.
- **Exact positions on our dates:**
  - **18/09/2020**, at 15.8362° N, 88.0221° W: large windrows, annotated with high confidence;
  - **16/06/2018**, at 15.8272° N, 88.0475° W;
  - **04/09/2016**: dense patches at the Motagua mouth.
- **Baseline models:** a Random Forest (spectral bands + indices) gets the best scores on the debris class (IoU 0.67, F1 0.80). The most useful features are texture, **NDWI**, **NDVI** and **FDI**.
- **Confusions to know:**
  - **wood and vegetation** are sometimes impossible to distinguish from debris, precisely on **18/09/2020 at the Motagua mouth**;
  - **small boats** are mistaken for debris;
  - **sparse Sargassum** looks like sparse debris;
  - **foam** also creates confusions;
  - **very turbid** water makes annotation difficult (for example on 12/01/2017 in Honduras).

**Why it matters for us:**

- It is our **ground truth** for step 7. We can overlay our FDI masks on the MARIDA annotations of tile 16PCC and measure what we detect and what we miss.
- It **confirms our choice of indices**: FDI, NDVI and NDWI are among the most useful features.
- It **lists the sources of false alarms**: the basis of our "limitations" part in the oral defense.
- The "sediment-laden water" class is perfectly recognised by every model (score of 1). The **plume is therefore easy to isolate**, which validates our step 3.
- **Possible improvement:** train a Random Forest on MARIDA instead of hand-tuned thresholds.

---

## Summary

| | Biermann 2020 | Kikaki 2020 | MARIDA 2022 |
|---|---|---|---|
| **Role** | Method | Field context | Validation |
| **What we reuse** | FDI formula, FDI × NDVI plot | Period, area, windrow size, drift speed | Reference dates and positions, classes, known confusions |
| **Roadmap steps** | 4, 5 | 1, 3, 6 | 7, 9 |

**What we keep for the pipeline:**

1. **Bands:** B2, B3, B4, B6, B8, B11, plus the SCL layer for clouds.
2. **Indices:**
   - **FDI** to detect;
   - **NDVI** to separate debris from Sargassum;
   - **MNDWI** (B3/B11, Xu 2006) to mask land. We first used the NDWI (B3/B8), but it classifies the turbid core of the Motagua plume as land (sediments reflect in the NIR); in the SWIR even turbid water stays dark;
   - **NDTI** for the plume.
3. **Period:** September to November, after heavy rains, on images with few clouds (the authors rejected images above 25 %; we keep a demo image below 20 % tile cloud cover, and for the season, tiles below 50 % whose sea, inside our AOI, is less than 10 % cloudy).
4. **What we really detect:** "floating debris" (plastic mixed with wood and vegetation), not pure plastic.
5. **Atmospheric correction:** the three articles use ACOLITE on L1C images. We use **L2A (Sen2Cor)** images through sentinelhub. Biermann cites studies showing that Sen2Cor is also suitable, but our thresholds must be **recalibrated**. A point to mention in the oral defense.

**Sentinel-2 dates to test (tile 16PCC and surroundings):** 04/09/2016, 24/09/2016, 14/10/2016, 09/10/2017, 14/09/2018, 19/09/2018, 14/10/2018, 24/10/2018 and 18/09/2020. Sources: Kikaki 2020, Table 1; MARIDA, Table 1.
