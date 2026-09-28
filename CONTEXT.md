# The 7th Continent

Detection and tracking, on Sentinel-2 images, of the floating debris flushed by the Motagua River into the Gulf of Honduras after heavy rains.

## Language

### What we detect

**Floating debris**:
A patch of floating matter flagged by the FDI and not classified as Sargassum; in practice a mix of plastic, wood and vegetation that Sentinel-2 cannot separate.
_Avoid_: Plastic, marine litter, garbage patch, 7th continent (as a detected object)

**Windrow**:
An elongated, dense line of floating debris gathered by a front or a current (typically ~6 km long, 1–40 m wide).
_Avoid_: Trail, streak, filament

**Sargassum**:
Floating brown seaweed; the main natural look-alike of floating debris, separated from it in the FDI × NDVI feature space.
_Avoid_: Algae, seaweed (generic)

**Plume**:
The turbid, sediment-loaded water discharged by the Motagua, detected by the NDTI; it is the search zone for floating debris.
_Avoid_: Turbid zone, river outflow, panache

### Time

**First detection date**:
The earliest image of a rainy season on which floating debris is detected in the study area.
_Avoid_: First appearance after a rain event (no rainfall data is used)

**Drift**:
The displacement of the floating-debris centroid inside the plume between two close cloud-free dates, expressed as a direction and a speed.
_Avoid_: Trajectory, windrow tracking (individual windrows are not matched)
