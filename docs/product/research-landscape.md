# Research and reusable references

## Research status

The existing research inspected six principal open-source geospatial/photogrammetry projects and multiple public mine/survey datasets. The summary below preserves their observed fit, license, maturity, and limitations. It is a research map, not an architecture selection, procurement recommendation, or approval to adopt code.

Before reuse, recheck the exact repository revision/release, license file, dependency licenses, security advisories, maintenance, build/test state, and commercial distribution obligations.

## Open-source projects inspected

| Project | License recorded in research | Relevant capability | Maturity and limitation |
|---|---|---|---|
| [OpenReco](https://github.com/abhibagul/OpenReco) | MIT | Closest permissive drone-to-volume prototype: ingest, structure-from-motion, georeferencing, GCP residual reporting, dense reconstruction, mesh, DSM/DTM, orthophoto, contours, export, 3D view, and cut/fill/stockpile measurement | README labels v0.1.1 early/incomplete. DTM uses an approximate morphological method; synthetic volume tests do not establish survey accuracy; slow real-image test requires separately obtained imagery and pycolmap |
| [OpenDroneMap (ODM)](https://github.com/OpenDroneMap/ODM) | AGPL-3.0 | Mature photogrammetry engine for georeferenced orthophotos, classified point clouds, 3D meshes, DSM/DTM, GCP/CRS outputs | Does not provide mine-specific plan/production reconciliation; AGPL obligations require an explicit legal decision before use in a distributed product |
| [WebODM](https://github.com/WebODM/WebODM) | AGPL-3.0 | Drone project/task workflow, upload/export, API, user/group permissions, task metadata, geospatial asset management | Current README says it is not a UI for ODM and currently uses ODX/LGT engines; do not assume ODM CLI compatibility |
| [PDAL](https://github.com/PDAL/PDAL) | BSD three-clause style | Point-cloud ETL, classification, DEM generation, cropping/reprojection, and M3C2 temporal change with distance/uncertainty/significance outputs | A processing component, not a photogrammetry pipeline, mine data model, or geotechnical safety verdict |
| [GeoLibre](https://github.com/opengeos/GeoLibre) | MIT; inspected gdal3.js dependency is LGPL-2.1-or-later | Geospatial workbench, raster/vector tools, map/3D visualization, cut/fill and surface-volume calculations | Not a mine-specific operational workflow; optional plugin and third-party terms must be reviewed |
| [CloudCompare](https://github.com/CloudCompare/CloudCompare) | GPL-2.0-or-later | Expert desktop point-cloud comparison, 2.5D volume calculation, M3C2/model-to-model change analysis | Copyleft desktop tool; not a multi-tenant operations platform or mine-specific data workflow |
| [volcal_baseline](https://github.com/deemoe404/volcal_baseline) | Apache-2.0 | Multi-epoch point-cloud excavation monitoring using EGS coarse alignment, G-ICP, M3C2 with local level-of-detection uncertainty, and DEM cut/fill | Paper reports sub-2% simulated volume error under its stated conditions and a limestone-quarry field study; computational cost, survey setup, and site-specific validation limit transfer. Do not treat the reported result as a MineOpsMesh accuracy claim |

These projects are not interchangeable. Their software licenses do not grant rights to drone imagery, mine plans, survey points, or customer data. No library, processing engine, platform, or integration is selected by this document.

## Capability coverage and gaps

| Capability area | Research coverage | Remaining product-specific gap |
|---|---|---|
| Drone image to georeferenced surface | OpenReco, ODM | Mine-approved capture, camera calibration, GCP/checkpoint, CRS, vertical datum, and field validation |
| Drone project/task workflow | WebODM | Current engine contract, mine-specific permissions, and operational approval workflow |
| DSM/DTM and orthophoto | OpenReco, ODM | Site-specific ground classification and survey accuracy |
| Stockpile cut/fill volume | OpenReco, GeoLibre, CloudCompare | Approved base surface, boundary, material, density/moisture, and uncertainty |
| Pit/bench change between surveys | PDAL M3C2, CloudCompare | Registration, stable reference, occlusion, local level of detection, and surveyor acceptance |
| Mine plan versus actual | No end-to-end candidate verified | Approved plan revisions, production/shift joins, stable identifiers, and reconciliation ownership |
| Equipment/shift/production integration | No end-to-end candidate verified | Authorized source adapters and mine-specific data contracts |
| Digital twin/safety analysis | No validated candidate | Separate domain evidence, simulation validation, and qualified authority |

## Public dataset references

- [OPMS-Seg](https://doi.org/10.3390/rs18183094) provides UAV slope-geometry images and annotations. Its labels describe visible slope classes, not deformation, geotechnical stability, or failure events.
- [GIMUN](https://doi.org/10.1016/j.dib.2026.112631) provides UAV images and annotated stockpile point-cloud material. The associated share page reports a private-access notice; the actual archive and version must be confirmed before treating it as downloadable.
- [Tongjiang Aerial v2](https://doi.org/10.5281/zenodo.18005521) provides five survey missions, eight reconstructed point clouds, raw imagery/positioning sidecars, and quality reports (11.4 GB; acquisition date 2025-03-30). It does not include independent surveyed volume truth or a multi-month operational time series.
- [EuroMineNet](https://doi.org/10.1016/j.isprsjprs.2026.04.046) and its [dataset record](https://doi.org/10.14278/rodare.4656) contain 51,330 Sentinel-2 samples across 133 sites in 14 EU countries from 2015–2024; 10 m imagery supports broad annual footprint change, not daily extraction or stockpile measurement.
- [USGS National Mine Waste Inventory v2](https://doi.org/10.5066/P148EEUA) and [USGS airborne radiometric surveys](https://doi.org/10.5066/P1O2SD5T) provide US-specific mine-waste/environmental and geophysical references, not operational production records.
- [WHU-TLS](https://github.com/wutao9/WHU-TLS) contains 115 terrestrial scans and more than 1.74 billion 3D points across 11 environments; access is request-based and no unrestricted commercial dataset license was established.
- Published dispatch and LHD cycle-time studies show the type and granularity of real operational records, but the underlying tables are private or rights-restricted. A paper describing a dataset is not permission to obtain or reuse it.

## Data and evidence boundary

No dataset bytes were downloaded, no gated account was accessed, no API credentials or paid services were tested, no provider was contacted, no mine sample was obtained, and no field measurement was produced. The research did not identify a commercially cleared, representative active-mine dispatch/production dataset. Public benchmarks support bounded research and engineering tests only; they do not establish a target mine's survey accuracy, production state, or safety performance.

## Research interpretation

- Adopt no component or architecture on the basis of this document.
- Keep code licenses separate from dataset/image rights.
- Keep synthetic tests separate from independent survey accuracy.
- Do not use slope geometry labels as geotechnical ground truth.
- Do not equate geometric volume with production tonnage.
- Treat public satellite data as regional context, not a substitute for current mine survey.
- A mine-specific operational data model, plan-versus-actual reconciliation, approvals, and auditability remain product questions rather than selected technical design.
