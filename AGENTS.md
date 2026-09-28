# AGENTS.md

Student project (EPF, CVwML Lab 2): a Sentinel-2 pipeline detecting floating debris from the Motagua River. Team of two, graded individually at a 4-minute oral defense with a live demo; each member must explain the part they own. Language: English for code, notebook and docs.

## Where things are

- `Morotti_Stiffel_RS_7_continent.ipynb`: the only deliverable. Sections follow the roadmap in `README.md` (owner in each section title).
- `CONTEXT.md`: the project glossary. Use its terms (*floating debris*, *windrow*, *plume*, *first detection date*, *drift*) in code, markdown and commit messages.
- `docs/literature_review.md`: indices, formulas, thresholds, reference dates. Read it before touching an index or a threshold.
- `../part1/Lab_2_RS_pipeline_first_part.ipynb`: the finished class lab. It is the style reference for sentinelhub requests, evalscripts, folium overlays and threshold composites. The file is 270 MB of outputs: read only its code cells (parse the JSON, skip `outputs`).

## Notebook rules

- **Self-contained:** the teacher downloads only the `.ipynb` from Moodle and runs it with his own `myCopernicusCredentials.py` (`client_id`, `client_secret`). Every helper and evalscript lives in the notebook; new dependencies go into the `%pip install` cell.
- **Parameters cell:** every variable input (area, dates, cloud cover, resolution, thresholds) is a constant in the Parameters cell at the top; code reads those constants.
- **Pedagogical markdown:** each new index, mask or threshold comes with a short markdown cell giving the remote-sensing reason (which bands, what physical property, known limitation). The students must be able to defend it orally.
- **Owned steps:** a step marked `TODO (Maxime)` or `TODO (Léopold)` is that person's graded work. Implement it when that person asks; then explain what you wrote.
- Generated files are written to `outputs/` (`OUTPUT_DIR`).
- Validate a change by running the notebook: the `data_cleaning` conda kernel (`C:\Users\33768\miniconda3\envs\data_cleaning`) has every dependency.

## Remote-sensing gotchas

- Data are Sentinel-2 **L2A** (Sen2Cor). Literature thresholds come from ACOLITE-corrected L1C, so thresholds are recalibrated on the demo date (18/09/2020), not copied.
- B6 and B11 are native 20 m: the default resolution is 20 m.
- Sentinel Hub refuses outputs larger than 2500 × 2500 px (`image_size` handles it).
- Keep time windows narrow: debris drifts ~6 km/day, so a multi-date mosaic mixes windrows.
- The land mask uses the MNDWI (B3/B11), not the NDWI (B3/B8): the turbid plume core has NDWI < 0 and would be masked as land. Floating debris can also look like land, so small "land" patches are put back into water.

## Secrets

`myCopernicusCredentials.py` holds real credentials: read its variable names only, keep its values out of outputs, logs and commits.
