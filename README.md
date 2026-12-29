# Multi-view 3D Reconstruction with Photogrammetry

<em>Computer vision · 3D geometry · Numerical optimization</em>

Reconstructing coloured 3D point clouds from photographs using incremental
Structure-from-Motion (SfM), Python and OpenCV.

![Reconstructed pyramid and camera positions](examples/pyramid/overview.png)

## Project overview

This work originates from a five-student engineering project at IMT Atlantique,
completed in May 2026. We investigated two approaches to multi-view 3D reconstruction:

- **Absolute orientation:** camera calibration in a known reference frame using
  Direct Linear Transformation (DLT), followed by reconstruction with image
  correspondences obtained using SIFT and LoFTR.
- **Relative orientation:** estimating camera poses and recovering scene geometry
  from multiple images when no known 3D control points are available.

This repository focuses on the relative-orientation pipeline. The absolute-orientation
method and the Android application developed during the project are documented in
the [team project report](docs/report_fr.pdf) (in French, abridged version without
the individual experience reflections).

## My contribution

Within the five-person project team, I worked on relative orientation alongside
two teammates. I contributed to the development and experimental evaluation of
the relative-orientation reconstruction pipeline, covering multi-view image
correspondences, camera pose estimation, triangulation and the assessment of
the reconstructed 3D geometry.

## Methodology

```mermaid
flowchart TD
    A["Input photographs"] --> B["SIFT feature detection"]
    B --> C["Descriptor matching and RANSAC"]
    C --> D["Essential matrix and initial camera poses"]
    D --> E["Triangulation"]
    E --> F["Incremental PnP camera registration"]
    F --> G["Joint pose and point refinement"]
    G --> H["Coloured 3D point cloud"]
```

1. **Feature matching.** SIFT descriptors are matched across views using a
   nearest-neighbour ratio test. RANSAC rejects correspondences inconsistent with
   the estimated fundamental matrix.
2. **Pose initialization.** The essential matrix and its decomposition provide
   the initial relative rotation and translation, with translation determined
   up to scale.
3. **Triangulation.** Corresponding image points are used to estimate 3D
   coordinates in a common reference frame.
4. **Incremental registration.** A Perspective-n-Point (PnP) algorithm with RANSAC
   estimates additional camera poses from existing 2D–3D correspondences.
5. **Optimization.** In the November 2026 revision included here, bundle adjustment
   refines camera poses and point positions through nonlinear least squares,
   minimizing image reprojection errors.
6. **Export.** RGB values are estimated from image observations, and the points
   are exported to PLY files for visualization.

The matching strategy supports exhaustive pairing and a fixed neighbourhood of
successive views. For n images and a fixed neighbourhood width g, this reduces
the number of candidate pairs from order n² to order n.

The relative reconstruction has an arbitrary global scale. In the course
project, a known physical distance was used to recover metric scale in CloudCompare.

### Bundle adjustment

Incremental reconstruction estimates camera poses and 3D points as new views
are registered. Small errors in these estimates may accumulate. Bundle
adjustment refines the poses and points simultaneously by minimizing the sum
of squared reprojection errors over the tracked image observations:

$$
\min_{\{R_i,t_i\},\{X_j\}}
\sum_{(i,j)\in\mathcal{O}}
\left\|u_{ij}-\pi\left(K(R_i X_j+t_i)\right)\right\|_2^2
$$

Here, $u_{ij}$ is the observed pixel position of 3D point $X_j$ in camera $i$,
$R_i$ and $t_i$ are its rotation and translation, $K$ is the intrinsic camera
matrix, and $\pi$ denotes perspective division.

The implementation uses SciPy's sparse nonlinear least-squares solver with
the intrinsics and first camera pose held fixed. This anchors the reference
frame, while metric scale still requires a known physical distance.

This optimization is part of the November 2026 revision. In the May 2026
project report, it was identified as a potential improvement.

## Results

### Original team project — May 2026

The following results are reported in Section 3 of the original project report.

| Scene | Input images | Registered cameras | 3D points |
|---|---:|---:|---:|
| Pencil case | 18 | 18 / 18 | 13,182 |
| Pyramid | 23 | 23 / 23 | 19,388 |
| Stairs | 39 | 39 / 39 | 106,634 |
| Topographic map | 32 | 32 / 32 | 391,093 |

After metric scaling, three distances on the pyramid were measured and compared
with their physical values.

| Physical distance | Reconstructed distance | Relative error |
|---:|---:|---:|
| 10.00 cm | 10.34 cm | 3.40% |
| 5.00 cm | 4.98 cm | 0.40% |
| 2.50 cm | 2.41 cm | 3.60% |

The mean relative error on these three measurements was **2.47%**.

### Updated implementation — November 2026

The example reconstruction uses 23 downscaled pyramid photographs (1200 × 1600 pixels).
 Its stored [run summary](examples/pyramid/summary.json) reports:

| Metric | Value |
|---|---:|
| Number of registered cameras | 23 / 23 |
| Reconstructed 3D points | 4,973 |
| Points after filtering | 4,724 |
| Mean reprojection error | 0.522 px |

These values are from the supplied example.
Reprojection error is expressed in image pixels and differs from the metric
distance errors in the original experiment.

### Reproducibility check

The same 23-image sample was run twice during preparation of this repository, with
and without bundle adjustment, using the default matching and camera settings.

| Configuration | Registered cameras | 3D points | Mean reprojection error |
|---|---:|---:|---:|
| Without bundle adjustment | 23 / 23 | 4,940 | 29.00 px |
| With bundle adjustment | 23 / 23 | 4,973 | 0.52 px |

The two runs do not necessarily retain the same 3D points or observations.
The lower reprojection error indicates improved consistency with the image
measurements in this example. It does not by itself establish metric 3D accuracy.
Both runs were performed with Python 3.12, OpenCV 5.1.0, NumPy 2.3.5 and SciPy 1.17.0.
The [run summaries](examples/bundle_adjustment_comparison/) record the full
settings and measured results. All five supplied synthetic-scene tests also passed.

Point clouds from the team project are provided in [examples/clouds](examples/clouds).

## Getting started

Install Python 3 and the dependencies:

```bash
python -m venv .venv
```

Activate the environment on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux/macOS:

```bash
source .venv/bin/activate
```

Then run:

```bash
python -m pip install -r requirements.txt
python reconstruct.py data/pyramid --output results/pyramid
```

For longer image sequences, restrict matching to neighbouring images:

```bash
python reconstruct.py path/to/photos --pair-gap 2 --max-size 2000
```

To run the same pyramid reconstruction without bundle adjustment:

```bash
python reconstruct.py data/pyramid --no-ba --output results/pyramid_no_ba
```

The example camera intrinsics approximate those of an iPhone 13. For another
camera, supply the appropriate focal length in pixels and reference image size
using the `--focal-px` and `--ref-size` options.

Generated files include the raw and filtered PLY point clouds, an overview
figure and a JSON summary. PLY files can be opened in CloudCompare or MeshLab.

Run the included synthetic-scene tests with:

```bash
python -m pytest -q
```

## Repository structure

```text
reconstruct.py          Main reconstruction script
sfm/                    Camera model, matching, reconstruction and optimization
tests/                  Synthetic-scene tests
data/pyramid/           Example input photographs
examples/               Example point clouds and reconstruction results
docs/report_fr.pdf      Abridged May 2026 project report
requirements.txt        Python dependencies
```

## Limitations

- Reconstruction quality depends on texture, image overlap, lighting and camera
  motion.
- The example camera uses approximate intrinsics and does not model lens distortion.
- Feature-based reconstruction produces sparse point clouds.
- A known distance is required to recover metric scale.

## Credits 

**IMT Atlantique engineering project, 2025–2026**

Original project team: Anas Hammeni, Mohamed-Amine Faris, Youssef Oubari,
Houssem El Euch and Yasser Dioua. Academic supervisor: Noël Servagent.

The report and original reconstruction examples come from the collective
project. The report retains the original authors and scientific content.
The implementation includes bundle adjustment as a subsequent improvement
 to the original reconstruction pipeline.