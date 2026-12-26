# Measurement and evidence requirements

## Purpose

This document records domain-level measurement semantics and evidence requirements. It is not a coordinate-system selection, data schema, processing architecture, software choice, or approved mine-survey procedure.

## Spatial reference and provenance

Every spatial artifact and measurement must preserve:
- Mine/site/area identity and the applicable pit, bench, stockpile, or other boundary revision.
- Coordinate reference system identifier or WKT, horizontal datum, vertical datum/geoid, units, axis order, and any transformation pipeline.
- Source coordinates and transformed coordinates separately, with the transformation version.
- Acquisition time, processing time, publication time, and event time as distinct values.
- Sensor/camera/scanner, survey instrument, calibration, operator, flight/survey identifier, and capture conditions.
- Source artifact identity, checksums, processing software/version, relevant settings, and quality report.

Do not infer a CRS, vertical datum, unit, or transformation from coordinate magnitude or a map display.

## Ground control and independent checkpoints

Ground-control points used to fit a transformation must be distinct from independent checkpoints used to evaluate accuracy.

Record for each control/checkpoint:
- Point identifier and role (control or independent check).
- Survey method, instrument, calibration, surveyor, date, and stated accuracy.
- Horizontal and vertical residuals separately.
- Residual distribution, maximum, and relevant outliers—not only one average RMSE.
- Whether the point was included in fitting, filtering, or validation.

A georeferenced image or point cloud is not survey-grade merely because it has coordinates. Independent checkpoints and a known vertical reference are required for an accuracy claim.

## Image and point-cloud quality

Where relevant, preserve:
- Camera/lens model and calibration.
- Flight altitude, image overlap, ground sampling distance, exposure, motion/blur, and capture geometry.
- RTK/PPK status and positioning sidecars.
- Point density, registration residual, classification quality, and coverage.
- Occlusion, missing imagery, vegetation, dust, water, shadows, and other conditions that affect surface visibility.
- Reconstruction and filtering settings and the exact output version.

Missing coverage or occlusion must not be interpreted as no surface change. A camera, calibration, datum, or control change can invalidate a comparison until reassessed.

## Surface and volume semantics

A measurement must state:
- The boundary/polygon and its version.
- The source surface(s), survey dates, and reference/base surface.
- Whether the result is stockpile volume, cut, fill, net change, or another explicitly defined quantity.
- Surface alignment and registration quality.
- Horizontal/vertical uncertainty and the measurement method.
- Any base-surface, shrink/swell, moisture, density, or material assumptions.

Geometric volume is not tonnage, grade, material ownership, or saleable inventory. Tonnage conversion requires an approved material-specific density/moisture basis and reconciliation with the mine's records. Shrink/swell assumptions must be explicit and must not silently change geometric volume.

## Plan-versus-actual comparison

A comparison must use the correct approved design/mine-plan revision and the same spatial and temporal scope as the measured survey. Preserve:
- Plan/design identifier, revision, approval state, and effective period.
- Survey/measurement identifier and acquisition date.
- Boundary and material definitions.
- Planned quantity, measured quantity, units, and calculation basis.
- Any reconciliation with production, shift, dispatch, weighbridge, or stockpile movement records.

A measured surface difference is not automatically extracted ore, production tonnage, or plan completion. Production records and survey measurements must remain distinct until an authorized owner reconciles them.

## Temporal and uncertainty semantics

Keep survey acquisition time, processing time, plan effective time, production/shift time, and report time separate. Comparisons across mismatched periods must be flagged.

Show uncertainty and data-quality limitations where they affect the result. A single volume number without its base surface, boundary, alignment, control/checkpoint evidence, and uncertainty is insufficient for an operational accuracy claim.

## Review and acceptance

Qualified survey and mine-planning authorities must define the acceptance method and numeric thresholds before a pilot. No RMSE, volume-error, registration, stockpile, or plan-reconciliation threshold is selected here.

Every accepted measurement should have a reviewer, review time, disposition, and correction history. A rejected or low-quality measurement must remain visible as rejected/uncertain; it must not be silently promoted to operational truth.

## Safety and geotechnical boundary

Surface-change measurements and slope-shape labels are not geotechnical stability assessments. They do not establish deformation rate, failure probability, rock-mass condition, or an actionable safety alert. Any such use requires separate instrumentation, validated domain methods, expert interpretation, and explicit HSE/geotechnical authority.
