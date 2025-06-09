# NormalizedTrajectory

A `NormalizedTrajectory` represents a single trajectory (track, path, or trip) that has been normalized to a local origin, ready for feature extraction and analysis.

---

## Attributes

- **points**: `List[NormalizedPoint]`  
  The sequence of normalized points in the trajectory.

- **identifier**: `str`  
  The group or trajectory ID (as specified by your data and `ColumnConfig`).

---

## Methods

### from_df_group

```python
NormalizedTrajectory.from_df_group(
    df: pd.DataFrame,
    config: ColumnConfig
) -> NormalizedTrajectory
```

Creates a normalized trajectory from a DataFrame group and column config.

**Normalization Details:**
- If using `trajectory_type="geo"`:  
  - The first latitude and longitude are used as the origin.
  - Points are converted to meters (equirectangular approximation).
  - Altitude is zeroed relative to the starting point.
- If using `trajectory_type="xyz"`:  
  - The first point’s (x, y, z) is subtracted from all subsequent points.

---

## Example

```python
from puddy import NormalizedTrajectory, ColumnConfig
import pandas as pd

df = pd.DataFrame([
    {"lon": 10, "lat": 20, "alt": 100, "id": "A"},
    {"lon": 10.1, "lat": 20.2, "alt": 105, "id": "A"}
])
config = ColumnConfig.create_geo(lon_col="lon", lat_col="lat", alt_col="alt", identifier_col="id")

traj = NormalizedTrajectory.from_df_group(df, config)
print(traj.points)
print(traj.identifier)
```
