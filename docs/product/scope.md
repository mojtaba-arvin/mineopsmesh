# Product scope and boundaries

## Product boundary

MineOpsMesh is a proposed mine-operations intelligence and measurement-comparison capability. It focuses on authorized spatial/survey evidence and operational context, not on owning every mining workflow or making autonomous operational decisions.

## Candidate capabilities

The following are discovery-level capabilities, not implementation commitments:

- **Mine-site spatial context:** organize mine/site boundaries, pit/bench/haul-road/stockpile areas, and approved reference surfaces.
- **Survey and remote-sensing evidence:** manage authorized drone imagery, survey observations, georeferenced surfaces, point clouds, and acquisition metadata.
- **Surface-change comparison:** compare versioned surveys and report coverage, alignment, uncertainty, and observed change.
- **Volume and cut/fill measurement:** calculate bounded geometric quantities against an explicitly approved base or reference surface.
- **Plan-versus-measured comparison:** compare survey outputs with the correct approved mine-plan/design revision.
- **Production reconciliation context:** relate measurements to shift, dispatch, weighbridge, or production records where authorized and semantically compatible.
- **Equipment context:** show relevant asset/availability records as context; this does not imply equipment-health diagnosis.
- **Operational review:** present exceptions and evidence to qualified survey, planning, production, or HSE reviewers.

## Conditional and deferred capabilities

These areas require further evidence and approval:
- Predictive production, dispatch, or equipment analytics.
- Digital-twin simulation and scenario planning.
- AI segmentation of stockpiles, pits, or slopes.
- Safety, environmental, or geotechnical monitoring.
- Cross-mine benchmarking and pooled operational intelligence.
- Automated alerts that could influence access, excavation, blasting, or other safety-critical work.

No conditional capability is authorized by this documentation.

## Explicit exclusions

- Mineral exploration, geological prospectivity, or deposit discovery.
- Mineral resource/reserve estimation, grade-continuity statements, economic feasibility, or mine valuation.
- JORC, NI 43-101, or other regulated resource/reserve reporting authority.
- Geotechnical slope-stability assessment, failure probability, deformation prediction, or early-warning authority.
- Worker surveillance, CCTV worker/vehicle hazard detection, or employee-performance scoring.
- Equipment condition diagnosis, predictive maintenance, or fault classification as a product capability.
- Autonomous mine-plan edits, production dispatch, blasting, excavation, haulage, machine control, or safety actions.
- Replacing the mine's authoritative survey, mine-planning, production, dispatch, HSE, or asset-management systems.

## Human authority

Qualified mine personnel retain authority over:
- Survey methods, coordinate reference, control/checkpoint plans, and accepted measurement accuracy.
- Pit/bench/stockpile boundaries, base surfaces, material definitions, and approved mine-plan revisions.
- Production/shift reconciliation, weighbridge interpretation, and material movement acceptance.
- HSE interpretation, restricted zones, incident classification, and all safety decisions.
- Operational changes, dispatch, blasting, excavation, equipment movement, and mine-plan updates.

MineOpsMesh may present measurements, evidence, uncertainty, and discrepancies. It does not approve a measurement or enact an operational decision.

## Data and trust boundaries

- Mine operator authorization is required for flights, imagery, control points, site plans, production, dispatch, equipment, and other mine records.
- Worker images, GPS/position traces, critical infrastructure, pit geometry, production rates, ore/material information, and mine plans are sensitive.
- Use role-based access, tenant/site isolation, encryption, audit, retention/deletion, and approved hosting/data-residency boundaries.
- Public datasets do not grant rights to access a private mine or infer its operating state.
- Any safety or geotechnical use requires separate domain-specific evidence, expert adjudication, and explicit HSE authority.

## Product status

The product remains **DEFER**. Repository existence and documentation do not authorize product implementation, drone operations, live mine-data processing, or operational use.
