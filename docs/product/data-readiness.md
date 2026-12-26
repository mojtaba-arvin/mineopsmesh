# Data readiness and access requirements

## Current readiness

**Portfolio status: DEFER.** The research supports a **conditional** path for a single-mine, read-only, human-reviewed evaluation only after mine-operator authorization, flight/site permissions, survey authority, independent checkpoints, and approved first-party records are established.

No mine operator, pilot site, problem owner, survey authority, customer dataset, provider agreement, or sample access has been supplied or tested. Confidence in public source mapping is higher than confidence in actual target-market availability.

## Required first-party data

A credible pilot requires a joined, authorized set of:
- Drone imagery, flight/acquisition metadata, camera calibration, positioning, RTK/PPK sidecars, and survey-control records.
- Independent survey checkpoints and a known horizontal/vertical reference.
- Versioned pit/bench/haul-road/stockpile/tailings/plant boundaries and approved design/reference surfaces.
- Production plans, revisions, shift records, material/grade/moisture definitions, and planned/actual quantities.
- Dispatch and equipment records where relevant: asset identifiers, payload, cycle times, source/destination, delays, and availability.
- Stockpile/material ledger: stable stockpile identity, survey date, volume, density/moisture basis, movements, and weighbridge reconciliation.
- Safety/environmental records only if separately authorized by the mine's HSE authority and supported by appropriate domain evidence.

The mine's systems of record remain authoritative. A report, public map, or survey image is not a substitute for the underlying approved operational record.

## Four access gates

| Gate | Current status | Evidence required |
|---|---|---|
| Discoverability | UNKNOWN | Named mine operator, pilot owner, survey authority, and source systems |
| Technical accessibility | UNKNOWN | Read-only export or approved endpoint and a representative sample |
| Legal/contractual permission | AGREEMENT REQUIRED | Mine authorization, flight/site permissions, data-use terms, worker-privacy review, and any required DUA/DPA |
| Operational sustainability | UNKNOWN | Refresh cadence, source owner, support/SLA, quality controls, and failure/recovery responsibility |

## Public datasets and their limits

| Source | Recorded access/license status | Appropriate use | What it cannot prove |
|---|---|---|---|
| [OPMS-Seg](https://doi.org/10.6084/m9.figshare.31674361) | Dataset reported CC BY 4.0; recheck exact version and third-party notices. Research record: 2,814 cropped RGB images and 15,334 polygons from five open-pit coal mines | UAV slope-geometry segmentation and contour-extraction experiments | Its split is not mine-held-out; visible geometry labels do not establish deformation, geotechnical stability, failure probability, or safety outcomes |
| [GIMUN](https://figshare.com/s/5481148a8b761b1f5aa3) | Article reports 1,521 UAV images from 47 stockpiles at two sites; the share page says “over 1,388 images”, lists CC BY 4.0, and currently shows a private-share access notice | Stockpile image detection, point-cloud and volume-pipeline engineering if the owner confirms exact archive/version and access | Cross-sectional rather than longitudinal stockpile tracking; not mine-wide operations, material density, grade, or tonnage |
| [Tongjiang Aerial v2](https://doi.org/10.5281/zenodo.18005521) | Zenodo record declares CC BY 4.0; five survey missions, eight reconstructed point clouds, 11.4 GB; acquisition date 2025-03-30 | Quarry UAV/point-cloud provenance, registration, quality-report and pipeline reproducibility | No independent surveyed volume truth or multi-month operational time series; the earlier survey description reports no deployed GCPs |
| [EuroMineNet](https://doi.org/10.14278/rodare.4656) | Dataset record lists CC BY 4.0; 51,330 Sentinel-2 samples across 133 sites in 14 EU countries, 2015–2024, at 10 m native resolution | Broad annual mining-footprint and land-surface change | Small quarries/underground mines may be excluded; not daily extraction, individual benches, stockpile volume, equipment, or production tonnage |
| [USGS National Mine Waste Inventory v2](https://doi.org/10.5066/P148EEUA) | USGS record marks CC0 1.0 | Mine-waste feature inventory and geospatial mapping reference | Current operating status, production, tailings-dam stability, or daily stockpile measurement |
| [USGS airborne radiometric surveys](https://doi.org/10.5066/P1O2SD5T) | USGS record marks CC0 1.0 | UAS geophysical survey and ground-check data reference | RGB photogrammetry, volume reconciliation, production, or safety outcomes |
| [WHU-TLS benchmark](https://github.com/wutao9/WHU-TLS) | 115 terrestrial scans and more than 1.74 billion points across 11 environments; data request required and no dataset-level commercial license established | Point-cloud registration research and engineering tests after permission | Mine production or excavation-volume ground truth |
| University of Alberta mining dispatch study | Report describes operational tables but states underlying data are rights-restricted | Understand the structure and granularity of real dispatch/production systems | Permission to extract, redistribute, train on, or commercialize the private tables |
| LKAB LHD cycle-time study | Research comparator; no reusable dataset license established | Understand cycle-time and equipment-operation variables | An openly reusable production dataset or causal productivity gains |

Public metadata is not the same as actual download access, data integrity, permission, or target-mine representativeness. Dataset licenses and software licenses are separate.

## Satellite and elevation references

USGS 3DEP, Copernicus Data Space, and other public elevation/remote-sensing catalogs may support regional context and bounded geospatial tests. Satellite resolution and revisit cadence are not substitutes for survey-grade pit/bench or stockpile measurements. Public DEM availability does not establish mine-site access rights or operational accuracy.

## Software/API access boundaries

- [OpenDroneMap](https://www.opendronemap.org/) is photogrammetry software, not a labeled mine dataset. Software license and imagery rights must be reviewed separately.
- [OpenTopography](https://opentopography.org/) API quotas and commercial terms are separate from dataset licenses. The reviewed documentation states that free API keys are rate-limited, user keys may not be embedded/shared in third-party services, and commercial software integration requires an Enterprise API agreement. Do not build a commercial multi-tenant service around a merchant's free/personal key.
- Customer exports or read-only interfaces require written mine authorization, source-specific terms, and a defined purpose. No provider or mine integration is verified.

## Mine security, worker privacy, and legal gates

Before any real data access:
1. Obtain written mine-operator authorization for flights, imagery, survey control, site plans, production, dispatch, equipment, and any other records.
2. Confirm applicable aviation/site permissions and mine-security approval for drone operations.
3. Define the data controller, purpose, permitted use, retention, deletion, and any DUA/DPA or subcontractor requirements.
4. Classify worker images, GPS/position traces, critical infrastructure, pit geometry, production rates, ore/material information, and mine plans as sensitive.
5. Confirm approved hosting, data residency, encryption, role-based access, audit, tenant/site isolation, and incident response.
6. Define correction, revocation, retention, and deletion propagation across raw data, derived surfaces, reports, and backups.
7. Obtain HSE, survey, production, and legal review for any safety or geotechnical data.

## Evidence not obtained

The research did not register for or download gated datasets, test paid APIs, contact providers, accept terms, obtain a mine sample, conduct a drone flight, inspect survey checkpoints, or run a field measurement. No mine data or worker data was accessed. No production, accuracy, or safety validation is claimed.

## Conditional acceptance path

A single-mine read-only evaluation may be considered only after the mine names an accountable owner and survey authority, authorizes a bounded area and flight, supplies approved plans and representative operational records, and agrees independent survey checkpoints. The survey authority must define numeric accuracy and volume/reconciliation thresholds before results are evaluated.

Synthetic fixtures can test parsing, geometry edge cases, and provenance handling. They cannot establish field accuracy, operational readiness, legal access, or customer value.
