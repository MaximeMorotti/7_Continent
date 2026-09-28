# The 7th Continent – tracking floating debris from the Motagua River

**Maxime MOROTTI & Léopold STIFFEL** · EPF · CVwML Lab 2 – Remote Sensing pipeline in Python (part 2)

The Great Pacific Garbage Patch cannot be observed with Sentinel-2 (open ocean, microplastics far smaller than a pixel). We look instead at where ocean plastic comes from: **rivers**. The Motagua River (Guatemala) carries up to ~20,000 t of plastic per year into the Gulf of Honduras, where it forms floating windrows several kilometres long after heavy rains.

This project is a Sentinel-2 pipeline, in one Jupyter notebook, that:

1. maps the river's **sediment plume** (NDTI);
2. detects the **floating debris** inside it (FDI, Biermann et al., 2020);
3. separates debris from **Sargassum** (FDI × NDVI);
4. follows the debris over a rainy season (**first detection date**, **drift** direction and speed);
5. checks the results against the **MARIDA** annotated dataset (Kikaki et al., 2022).

## Running the notebook

1. Open `Morotti_Stiffel_RS_7_continent.ipynb` with any Python ≥ 3.10 kernel.
2. Put your Sentinel Hub credentials next to the notebook: copy `myCopernicusCredentials.example.py` to `myCopernicusCredentials.py` and fill in `client_id` and `client_secret` (Copernicus Data Space dashboard → User settings → OAuth clients).
3. Edit the **Parameters** cell (area, date, season, cloud cover, resolution, thresholds).
4. *Run All*. The first cell installs the dependencies with `%pip install` (`sentinelhub numpy scipy matplotlib folium pillow`), so no virtual environment is needed.

Generated images and maps are written to `outputs/`.

## Repository layout

```
Morotti_Stiffel_RS_7_continent.ipynb   demo notebook (the only deliverable, uploaded on Moodle)
myCopernicusCredentials.example.py     credentials template
CONTEXT.md                             project glossary (domain terms)
AGENTS.md / CLAUDE.md                  instructions for AI coding agents
docs/                                  literature review, project proposal, lab brief
article/                               scientific articles (local only, git-ignored)
outputs/                               generated images and maps (git-ignored)
data/                                  optional downloaded data, e.g. MARIDA (git-ignored)
```

## Roadmap

| # | Step | Owner |
|---|---|---|
| 1 | Scientific grounding: bibliography, indices, bands, first thresholds | Maxime & Léopold |
| 2 | Notebook set-up and data access: parameters, sentinelhub requests, cloud / land / sun-glint masks | Maxime |
| 3 | Sediment plume mapping: NDTI map, plume area and extent | Maxime |
| 4 | Floating debris detection: FDI thresholding, debris area in km² | Léopold |
| 5 | Debris vs Sargassum: FDI–NDVI feature space, classification | Léopold |
| 6 | Multi-date analysis: first detection date, drift direction and speed | Maxime & Léopold |
| 7 | Validation: MARIDA comparison, false positives | Maxime & Léopold |
| 8 | Demo and oral defense: folium map with switchable layers, backup slide | Maxime & Léopold |
| 9 | Limitations and improvements | Maxime & Léopold |

## Working on the repository

- **Notebook outputs are never committed.** The notebook's setup section activates [nbstripout](https://github.com/kynan/nbstripout) as soon as it runs inside this git repository, so outputs are stripped at each commit. Run the notebook once after cloning, before your first commit.
- `myCopernicusCredentials.py`, `article/`, `outputs/` and `data/` are git-ignored.

## References

- Biermann, L. et al. (2020). Finding Plastic Patches in Coastal Waters using Optical Satellite Data. *Scientific Reports*, 10, 5364.
- Kikaki, A. et al. (2020). Remotely Sensing the Source and Transport of Marine Plastic Debris in Bay Islands of Honduras (Caribbean Sea). *Remote Sensing*, 12(11), 1727.
- Kikaki, K. et al. (2022). MARIDA: A benchmark for Marine Debris detection from Sentinel-2 remote sensing data. *PLOS ONE*, 17(1), e0262247.

Details: [docs/literature_review.md](docs/literature_review.md).
