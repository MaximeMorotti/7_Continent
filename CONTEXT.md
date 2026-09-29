# The 7th Continent

Detection and tracking, on Sentinel-2 images, of the floating debris flushed by the Motagua River into the Gulf of Honduras after heavy rains.

## Language

### What we detect

**Floating matter**:
Pixels whose FDI stands out above the local water background (FDI anomaly), in the search zone; debris and Sargassum mixed, before step 5 separates them.
_Avoid_: Debris (before the Sargassum separation), detections

**Floating debris**:
Floating matter not classified as Sargassum; in practice a mix of plastic, wood and vegetation that Sentinel-2 cannot separate.
_Avoid_: Plastic, marine litter, garbage patch, 7th continent (as a detected object)

**Windrow**:
An elongated, dense line of floating debris gathered by a front or a current (typically ~6 km long, 1–40 m wide).
_Avoid_: Trail, streak, filament

**Sargassum**:
Floating brown seaweed; the main natural look-alike of floating debris, separated from it in the FDI × NDVI feature space.
_Avoid_: Algae, seaweed (generic)

**Look-alike**:
A feature that passes the FDI anomaly threshold without being floating debris: the front of the plume core, clouds missed by the SCL, foam, sun glint, boats and their wakes. Flagged in step 7, not removed from the floating debris. Sargassum, the main natural look-alike, is separated earlier, in step 5.
_Avoid_: Noise, artefact (when the cause is known)

**Plume**:
The turbid, sediment-loaded water discharged by the Motagua. Only its **core** (NDTI > threshold, connected to the mouth) is mapped; the diluted plume beyond it cannot be separated from clear water by the NDTI.
_Avoid_: Turbid zone, river outflow, panache

**Plume core**:
The part of the plume mapped by the NDTI. Its sediments reflect in the NIR and saturate the FDI, so it is excluded from the search zone: floating debris inside it cannot be detected.
_Avoid_: Plume (when the mapped core is meant)

**Search zone**:
The water pixels where floating matter is searched: water farther than a buffer from land, clouds and the plume core. On 18/09/2020 the windrows lie there, in the open bay outside the plume core.
_Avoid_: Plume (as the place where debris is searched)

### Time

**Usable date**:
A rainy-season image on which SCL clouds cover less than a set fraction of the sea of the study area; only usable dates enter the first detection date and the drift.
_Avoid_: Cloud-free date (land and the rest of the tile may still be cloudy)

**First detection date**:
The earliest usable date of a rainy season on which floating debris (above a minimum area) is detected in the study area.
_Avoid_: First appearance after a rain event (no rainfall data is used)

**Drift**:
The displacement of the floating-debris centroid between two close usable dates, measured in the search zone common to both, expressed as a direction and a speed.
_Avoid_: Trajectory, windrow tracking (individual windrows are not matched)
