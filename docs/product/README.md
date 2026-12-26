# MineOpsMesh product documentation

This directory records the mine-operations intelligence concept, its measurement and decision boundaries, data readiness, research references, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — mine-site problem, intended users, concept, candidate first workflow, and unvalidated business hypotheses.
- [Product scope and boundaries](scope.md) — candidate capabilities, explicit exclusions, and qualified human decision authority.
- [Measurement and evidence requirements](measurement-and-evidence.md) — survey control, coordinate semantics, surface/volume measurements, plan comparison, uncertainty, and review.
- [Data readiness and access requirements](data-readiness.md) — first-party data dependencies, public dataset limits, access rights, and mine-security/privacy gates.
- [Research and reusable references](research-landscape.md) — public datasets, geospatial/photogrammetry projects, and license/maturity caveats.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Propeller, Maptek, Deswik, and Hexagon.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence required before the product boundary, pilot, data, and operating model can be validated.

## Current status

MineOpsMesh remains **DEFER**. The research supports a conditional discovery path for a read-only, human-reviewed evaluation only after a mine operator, survey authority, site/flight permissions, independent checkpoints, and authorized first-party records are established. No mine, pilot, data agreement, or acceptance threshold is confirmed.

No production improvement, measurement accuracy, safety outcome, resource/reserve estimate, customer commitment, or commercial traction is claimed. Repository existence and documentation do not authorize implementation or operational use.

## Documentation principles

- Treat mine imagery, survey control, pit/stockpile geometry, production rates, dispatch, equipment locations, and mine plans as sensitive operational data.
- Preserve source, acquisition time, processing time, CRS, datum, units, control/checkpoint roles, software/version, and provenance.
- Distinguish a georeferenced image from a survey-grade measurement.
- Keep GCPs used for transformation separate from independent checkpoints used to evaluate accuracy.
- Distinguish geometric volume from tonnage, grade, density, moisture, ownership, or saleable inventory.
- Keep observed surface change distinct from production, excavation, or geotechnical interpretation.
- Treat public benchmarks as bounded references, not target-mine ground truth.
- Keep mine survey, planning, production, and HSE authorities in control of accepted measurements and consequential decisions.
- Do not introduce architecture, API, schema, provider, deployment, or implementation decisions through product documentation.
