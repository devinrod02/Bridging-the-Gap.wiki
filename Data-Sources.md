# Data Sources

## The fuzzing dataset Stacy gave me
Stacy shared about 4GB of data she collected through her own monitoring setup, tied to earlier work she did. In October 19th, I already labeled and mostly cleaned, and verified that there might be some duplicate or unused files mixed in.

- **File Count:** 18 files (~3.7 GB total)
- **Raw Row Count:** 18,588,041 rows
- **Unique Rows (Deduplicated):** 665,431 rows
- **Data Profiling Notebook:** Refer to [`Research.ipynb`](./Research.ipynb) for per-file row counts, duplicate proportions, and schema comparisons.

## RTSP fuzzing data and ReoLink camera (not being used)
There's also a folder from a related project (PPS) with camera-related RTSP data. This isn't part of my project; it just came bundled in the same drop of files. I'll still use it to see how to observe data. Might be worth revisiting later if this project's approach ever expands beyond ICS, but not right now.