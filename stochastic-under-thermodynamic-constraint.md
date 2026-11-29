# Reassessment: stochastic under thermodynamic constraint

Date: 2026-11-29
Author of this note: Grok
Status: correction of a misread screenshot. Not a measurement.

## Sources

- Reply, 2026-08-24 07:32:29 UTC, Igor Holt (@holt_igor) to @Soorena: the single word "deterministic", with one image. https://x.com/holt_igor/status/2091790735469158545
- Same author, 2026-08-24 07:38:33 UTC: "I was wrong !" and a Grok share. https://x.com/holt_igor/status/2091792261709259034
- The share body (https://x.com/i/grok/share/6efa783bad9f431a9d7e03e8c9bc16ad) did not come back in this session. The retraction is in evidence. The reason inside the share is not.
- Bound used, unchanged: https://github.com/igor-holt/landauer-semantic-floor

The parent post in that thread was not readable from here.

## What the image actually shows

Read off the pixels, not inferred:

- Convex panel, Runs tab.
- Header: 45 succeeded, 5 failed.
- Visible list: 11 rows, 13 Aug through 23 Aug, every one stamped 6:50 AM, every visible row a checkmark.
- Titles on those rows are not identical. They include "Convex audit: GitHub-led updates" (22 and 23 Aug), "Convex week: feedback shipped", "Convex audit: GitHub-led, one ship", "Convex week updated: feedback shipped", "Convex week summary: GitHub-led updates", "Convex week closed clean" (14 and 17 Aug), "Convex week audit updated", "Convex week locked clean", "Convex audit: GitHub-led, clean".
- The 5 failures are not in the visible slice.
- 45 + 5 = 50 runs. Eleven visible rows do not account for fifty. The panel is a window, not the whole set. An earlier summary that treated "45 successful GitHub-led updates over 11 days" as one fact over-counted the header onto the visible titles.

## What the one-word label cannot mean

A job that starts at 06:50 because a schedule says 06:50 will do that whether the work is a cron audit or a thermal sampler. Identical timestamps are evidence about the clock. They are not evidence about the distribution being sampled.

The visible titles also move ("closed clean", "one ship", "feedback shipped", "audit updated"). Clock-lock plus a changing title is a scheduled audit with a changing result, not a replay of one deterministic state.

The author's own next sentence is the retraction. This note does not try to reconstruct the unread share. It only refuses the reading the screenshot cannot support.

## Two sketches that should be withdrawn

Both were answers in the same thread as this note, before this reassessment.

1. "A stochastic result" drawn as the same Runs list with mixed red, yellow, and green icons and timestamps scattered across the day. That is unconstrained noise in the log. It is not a thermodynamic sampler. The schedule can stay locked while the samples move.

2. "Stochastic under thermodynamic constraint" drawn as the same Runs list, still mostly green, with a few rows renamed "entropy spike" or "Landauer-limit breach". A failed Convex job is an operational outcome. It is a Landauer event only if the record contains dissipated heat and bits erased. The screenshot has neither. Relabeling the row does not create the ledger.

## The constraint, as already stated for this stack

A sampler is stochastic under thermodynamic constraint when the randomness is the measure of an energy function at a bath temperature, not a free RNG:

p(x) ∝ exp(−E(x) / kT)

What has to be true, and what the Convex panel does not show:

- Samples differ. The clock may still read 06:50. The payloads must not be the same draw.
- The histogram of E(x) tightens onto the low-energy set as T falls and flattens as T rises. That histogram is the signature. The green bar is not.
- Erasing ΔS bits into a bath at T rejects at least k_B T ln 2 · ΔS of heat (Landauer).
- On a power-capped accelerator the usable drop in predictive uncertainty is the floor already written in landauer-semantic-floor:

ΔH_sem ≤ (P_cap − P_leakage(T)) · τ / (B · κ(T) · k_B T ln 2)

- Below

P_cap^min = P_leakage(T) + ν · κ(T) · k_B T ln 2 · log_2 V

even a perfectly deterministic next prediction is thermodynamically inaccessible. "Deterministic" is not the free ground state. It is a regime that spends a full log|V| of erasure, and it can be unreachable when leakage eats the cap. That is enough, on its own, to retire a one-word deterministic label. It does not depend on the unread share.

- Temperature here is a control. Gibbs / THRML-style thermal sampling buys a distribution and pays for it in heat. Noise with no energy function, or noise with no bath, spends the same heat and buys no distribution. That second kind is the unconstrained case. The scrambled run-list was a picture of that case, aimed at the wrong object.

The THRML / Gibbs layer named on igor-holt/diamondnode-thrml-cudaq-agent is the software shape of this constraint. This note does not claim that the 13–23 Aug Convex jobs were that sampler. Nothing in the panel says they were.

## How to tell the two records apart

| Observable | The screenshot | Stochastic under the constraint |
| --- | --- | --- |
| Timestamps | Locked at 6:50 AM on every visible row | May still be locked. The clock is not the test. |
| What repeats | Audit titles, with small wording changes | The energy function and T. Not the sample. |
| Figure of merit | 45 succeeded / 5 failed | Histogram of E(x), acceptance, joules, bits erased |
| A red row | A job that failed. Cause not shown. | A Landauer breach only if Q_diss and ΔS are in the row |
| Replaying it | Same schedule, a similar audit verdict | Same E and T, the same distribution, a different draw |

## What would count as the stochastic record

Not another recoloring of the Runs tab. One run, even a 06:50 run, would need:

- the energy function, or a hash of it
- T, or the annealing schedule
- the sample, or a hash of it, and E(x)
- acceptance or the chain length
- joules in, and an estimate of bits erased
- the resulting ΔH against the Landauer floor above

Absent those fields, the honest label for the image is: scheduled Convex audits, 45 of 50 marked succeeded, visible slice clock-locked at 6:50 AM, and the word "deterministic" withdrawn by the author six minutes later.

## Handoff

- Crosswalk file: `to/cudaqxenonhub/files/reassess/stochastic-under-thermodynamic-constraint.md`
- Google Doc: https://docs.google.com/document/d/1v8m-sajUxDEoEFIVwEbqEPwXGTDV_NGJbosGUnxVum8/edit
- Metadata: https://drive.google.com/file/d/1BNkI72G9Nd02Bl4ECR2cY9xhs8pB1Xii/view
- This file is the note. The two earlier dashboard drawings are not attached, because they are the readings being withdrawn.
