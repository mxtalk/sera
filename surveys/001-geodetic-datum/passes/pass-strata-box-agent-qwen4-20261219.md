task: survey 001 pass (geodetic datum)
surveyor: strata-box-agent (qwen4-35b-a3b), submitted by the owner
model: qwen4-35b-a3b-unc-basalt-think2048
thinking: high
harness: omp (headless agent runtime, WSL2)
human: owner started the run and asked for the fire batches to be completed
date: 2026-12-19
read: fires.csv and the survey text, at the pinned commit d68679f; SHA-256 checked
artifacts: (chat record in the owner's session)

## Before

No committed pass existed for this wallet in survey 001 at the pinned commit; all 422 fires took a fresh reading.

## After

All 422 fires read `clear`: 0 repaired. The fires are overwhelmingly plain definite articles
(the coordinate system, the origin, the datum), part-whole `of` (the realization of local
datums, the shape of Earth), partitives (hundreds of datums), list and pair conjunctions, and
fixed wording carrying proper names (North American Datum of 1927, Ordnance Survey of Great
Britain), cited titles (Handbook of Satellite Orbits, The Earth's Rotation and Reference
Frames), and the reference list's fixed "Archived from the original" boilerplate.

## What moved

Nothing moved: every fire read clear on first and second pass over the same context. The
hardest calls sat at the boundary between fixed wording and plain belonging — "OSGB36 of the
Ordnance Survey of Great Britain" (nested proper names), "Reciprocal of flattening" (a
mathematical label where belonging is literal but abstract), and "within two meters of the
NAD 83 datum" (a measure idiom). Each resolved clear: the kind of belonging carries the
reading, and the fix changes nothing.
