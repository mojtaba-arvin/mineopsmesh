# Product discovery questions

These questions identify evidence needed to validate MineOpsMesh. They intentionally do not prescribe a sensor, coordinate system, API, schema, package, service, provider, architecture, processing engine, or implementation.

## Mine, buyer, and operational workflow

1. Which mine operator, site, commodity, and mine type has the clearest recurring measurement or reconciliation problem?
2. Who is the economic buyer, daily user, accountable product owner, survey authority, production owner, and HSE approver?
3. Is the first decision about pit/bench change, stockpile volume, cut/fill, plan-versus-actual, or production reconciliation?
4. Which single pit/bench or stockpile is suitable for a bounded, authorized evaluation?
5. What existing mine survey, planning, dispatch, production, stockpile, or asset systems are the systems of record?
6. What is the current survey-to-report workflow, its cadence, and its measurable pain?
7. What would prove that an additional product is needed rather than a feature of an existing mine software platform?

## Survey and measurement

8. Which drone/sensor and survey method are already approved at the site?
9. What CRS, horizontal datum, vertical datum/geoid, units, and transformation rules are authoritative?
10. Which GCPs are used for fitting and which independent checkpoints evaluate accuracy?
11. What horizontal and vertical tolerances does the mine survey authority require?
12. How are camera calibration, overlap, GSD, RTK/PPK, point density, occlusion, dust, vegetation, and missing coverage assessed?
13. Which base surface, boundary, and material assumptions define a stockpile or cut/fill measurement?
14. How are shrink/swell, density, moisture, and material-specific tonnage conversions approved?
15. How are acquisition time, processing time, plan revision, shift time, and measurement time aligned?

## Mine plans and production records

16. Which approved mine-plan/design revisions can be supplied read-only?
17. Which pit/bench/stockpile/material identifiers are stable across survey, plan, dispatch, and production systems?
18. Which shift, dispatch, weighbridge, equipment, and production records are available and authorized?
19. How are planned and actual quantities defined and reconciled?
20. How should late, corrected, duplicated, or contradictory production events be represented?
21. Who approves a measurement-to-production reconciliation?

## Data rights, security, and privacy

22. Who can authorize drone flights, survey control, imagery, site plans, production, dispatch, and equipment data?
23. What aviation, mine-security, worker-privacy, data-residency, and contractual requirements apply?
24. Which mine geometry, infrastructure, production rates, material data, worker images, and GPS traces are sensitive?
25. What role boundaries, retention, deletion, audit, correction, and incident-response requirements apply?
26. Which public datasets may be used for engineering tests, and what are their exact licenses, access limits, and attribution requirements?

## Quality, validation, and human authority

27. What independent survey method provides ground truth for volume and surface-change acceptance?
28. What numeric thresholds for checkpoint residuals, registration, volume error, and plan reconciliation are approved by the survey authority?
29. How will whole mines, pits, survey campaigns, time periods, and equipment IDs be held out to avoid leakage?
30. Which anomalies or safety-related signals, if any, require separate HSE/geotechnical validation?
31. Who accepts, rejects, corrects, and signs off each measurement and discrepancy?
32. What must remain a human decision even if a future model produces a score or alert?

## Commercial and readiness evidence

33. Which commercial platform is already deployed, and what does it already solve?
34. What local support, integration, hosting, security, and service expectations would a mine operator require?
35. Is enterprise SaaS acceptable for the first mine, and what data-residency or on-premises constraints apply?
36. What pricing, procurement, and willingness-to-pay evidence exists?
37. What evidence would justify changing the current DEFER status or authorizing a bounded pilot?
