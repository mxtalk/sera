task: survey 002 pass (history of English)
surveyor: strata-box-agent (qwen4-35b-a3b), submitted by the owner
model: qwen4-35b-a3b-unc-basalt-think2048
thinking: high
harness: omp (headless agent runtime, WSL2)
human: owner started the run and asked for the fire batches to be completed
date: 2026-12-19
read: fires.csv and the survey text, at the pinned commit d68679f; SHA-256 checked
artifacts: (chat record in the owner's session)

## Before

No committed pass existed for this wallet in survey 002 at the pinned commit; all 660 fires took a fresh reading.

## After

All 660 fires read `clear`: 0 repaired. The fires are overwhelmingly plain definite articles
(the language, the period, the courts), part-whole `of` (history of English, language of the
common people, forms of English), partitives (a number of processes, 60% of the words, many of
which), list and pair conjunctions, and fixed wording carrying proper names and titles (the
Norman Conquest, the Great Vowel Shift, Provisions of Oxford, The Wife of Bath's Tale, the
Dictionary of the English Language) and the King James quotation.

## What moved

Nothing moved: every fire read clear on first and second pass over the same context. The
hardest calls sat at the boundary between fixed wording and plain belonging — "Late Middle
English of Chaucer's time" (a period named by a person, where the of is literal but the name
carries the reading), "Neither of the above tables" (partitive where the referent is
structural), and "as well as of the genitive case" (an of carried by the preceding of, not by
the noun). Each resolved clear: the kind of belonging carries the reading, and the fix changes
nothing.
