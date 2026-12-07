---
id: vector-rag-coverage-checklist
title: Vector / RAG Coverage Checklist — Character & Series Bible Augmentation Corpus
category: research-tracking
status: verified-partial-pending-queue
last_checked: 2026-12-07T15:27Z
---

# Vector / RAG Coverage Checklist

> **Purpose:** Tracks which sources cited in [character-augmentation-report.md](character-augmentation-report.md) and [series-bible-plot-augmentation-report.md](series-bible-plot-augmentation-report.md) are embedded in Postgres `pgvector` (`research_chunks`) so InkForge's live Character-RAG (`- RAG_QUERY:`) hooks retrieve real passages from `/srv/media`.
>
> **Last Verified (`2026-12-07T15:27Z`):** `410` media items `ready` (**154,415 embedded chunks**), `3` `processing`, `9,200` `queued`.
> - **4** cited books are **already embedded (`[x] Ready`)**
> - **12** cited books are **in `/srv/media` (`[ ] Queued`)** awaiting `inkforge_worker` embedding
> - **12** cited UK statutory/academic/news sources are **external (`[ ] Not in /srv/media`)** — covered by the local directives in each character dossier and [`uk-procedural-forensic-statutory-rules.md`](../worldbuilding/uk-procedural-forensic-statutory-rules.md), or available to drop into `/srv/media` if you want them chunked into `pgvector`.

## Cited Sources & Vector Status

| Status | Source Title | Author / Publisher | Grounded Targets | Vector Chunks | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[x]` Ready | *A Guide to Asperger Syndrome* | Christopher Gillberg | `pendelton-arthur` | `395` | Embedded — sensory comfort & dignified couture |
| `[x]` Ready | *Mating in Captivity* | Esther Perel | `vance-julian` | `461` | Embedded — high-status male erotic surrender |
| `[x]` Ready | *Jack on a Wire: Hunting Lee Child's Jack Reacher* | Diane Capri | `lewis-gemma`, `campbell-maria`, Book 2 | `417` | Embedded — viaduct acoustic masking & warehouse perimeter |
| `[x]` Ready | *Magnificent Sex: Lessons from Extraordinary Lovers* | Peggy J. Kleinplatz | `patel-dev`, `patel-sunita`, `lewis-gemma`, Book 3 | `464` | Embedded — consensual lifestyle sanctuary protocols |
| `[ ]` Queued | *Autism and Being Monotropic: What Medical and Other Practitioners Need to Know* | Wenn B. Lawson | `lewis-gemma` | `0` | In `media_items` queue — tactile compression silk armour |
| `[ ]` Queued | *Sensory Perceptual Issues in Autism and Asperger Syndrome* | Olga Bogdashina | `lewis-gemma` | `0` | In `media_items` queue — gestalt perception & sensory crashes |
| `[ ]` Queued | *In Too Deep* | Lee Child | `lewis-gemma`, `campbell-maria` | `0` | In `media_items` queue — *"look twice, act once"* & *"gaps"* |
| `[ ]` Queued | *Jack Reacher's Rules* | Lee Child | `lewis-gemma`, `campbell-maria` | `0` | In `media_items` queue — lock scratches, salary tells, invisibility |
| `[ ]` Queued | *No Middle Name* | Lee Child | `pendelton-arthur` | `0` | In `media_items` queue — algorithmic physical tracking |
| `[ ]` Queued | *Collared: The Story of a Sir and Her Priest* | Melissa Cohen | `vance-julian` | `0` | In `media_items` queue — relief from executive self-monitoring |
| `[ ]` Queued | *Open: A Polyamory Memoir* (quoting Dr. Justin Lehmiller) | Rachel Krantz / Justin Lehmiller | `croft-karen`, `lewis-gemma` | `0` | In `media_items` queue — consensual surrender as cognitive relief |
| `[ ]` Queued | *Best Lesbian Erotica 2007* | Tristan Taormino (ed.) | `croft-karen`, `lewis-gemma` | `0` | In `media_items` queue — tenderness inside dominant intimacy |
| `[ ]` Queued | *Autism and the Predictive Brain: Absolute Thinking in a Relative World* | Peter Vermeulen | `lewis-gemma`, Series Bible (Books 1 & 4) | `0` | In `media_items` queue — prediction errors as absolute signals |
| `[ ]` Queued | *Reframe Your Thinking Around Autism: How the Polyvagal Theory and Brain Plasticity Help Us Make Sense of Autism* | Holly Bridges & Stephen W. Porges | `lewis-gemma`, `croft-karen`, Series Bible | `0` | In `media_items` queue — dorsal freeze vs. ventral co-regulation |
| `[ ]` Queued | *Passionate Marriage: Keeping Love and Intimacy Alive in Committed Relationships* | David Schnarch | `lewis-gemma`, `davies-mark`, Series Bible | `0` | In `media_items` queue — emotional fusion & differentiation |
| `[ ]` Queued | *Come Together: The Science (and Art!) of Creating Lasting Sexual Connections* | Emily Nagoski | `lewis-gemma`, `croft-karen`, Series Bible | `0` | In `media_items` queue — Dual Control Model (brakes vs. accelerator) |
| `[ ]` External | *An examination of strategies employed by female protagonists to confront victimhood in domestic noir* | Samarawickrama (Univ. of Nottingham) | `lewis-gemma`, Book 4 | `0` | Academic repository — 5-stage domestic noir agency arc |
| `[ ]` External | *Gaslighting: Domestic Noir, the Narratives of Coercive Control* | Deborah Philips | `davies-mark`, `bennett-chloe` | `0` | Academic monograph — *Gas Light* & CPS coercive control |
| `[ ]` External | *Financial Infidelity or Financial Abuse?* | Psychology Today UK | `davies-mark` | `0` | Article — housekeeping allowance & exit-liquidity denial |
| `[ ]` External | *Ghost Directors and Shell Companies: Disrupting UK High Street Crime* | Sayari Corporate Intelligence | `davies-mark` | `0` | Intelligence brief — 18 high-street cash fronts & straw directors |
| `[ ]` External | *Hope on the High Street* | GOV.UK / NCA / The Guardian | `croft-karen` | `0` | UK briefing — £12bn criminal cash / £1bn high-street laundering |
| `[ ]` External | *National Risk Assessment of Money Laundering and Terrorist Financing 2025* | GOV.UK / HM Treasury & Home Office | `hollis-darren`, `trent-marcus`, Book 5 | `0` | UK statutory report — shell separation & healthcare fraud |
| `[ ]` External | *Safe Management of Medicines and Clinical Environments* (QAC / 365nm UV) | NHS Guidance & Forensic Protocols | Book 1 (`campbell-maria`, `lewis-gemma`) | `0` | Forensic chemistry — *Solv-Strip Forty* & Tod's Gommino UV print |
| `[ ]` External | *Gates plan for millionaires' Little Aston private estate thrown out* | Birmingham Live | Book 1 (`sterling-roger`, `pendelton-arthur`) | `0` | Local news — Little Aston gating petition & covenant friction |
| `[ ]` External | *Modern Slavery Act 2015 Statutory Guidance* | UK Home Office | Book 2 (`bennett-chloe`, `trent-marcus`) | `0` | UK statute — debt bondage & perpetual likeness indemnities |
| `[ ]` External | *Submerged Electrical Equipment & Earthing Bypass Guidance* (BS 7671 / RCD) | Health and Safety Executive (HSE) | Book 3 (`kingsley-arthur`, `lewis-gemma`) | `0` | UK safety guidance — severed SWA earth core & pond sabotage |
| `[ ]` External | *POCA 2002 / MLR 2017 / Suspicious Activity Reports (SARs)* | UK Financial Intelligence Unit (UKFIU) | Book 4 (`lewis-gemma`, `hollis-darren`, `davies-mark`) | `0` | UK AML statute — velocity alerts & instant nominee freezes |
| `[ ]` External | *Birmingham Canal Navigation & Urban Regeneration Hydrology* (Lock 4 Sluices) | Canal & River Trust / GCSE Geography | Book 5 (`lewis-gemma`, `hollis-darren`) | `0` | Engineering archives — Typhoo Wharf / Lock 4 flood sluices |

## How to Re-Check Queue Progress Later

```bash
PGC=$(docker ps -q -f name=databases_postgres | head -n1)
docker exec "$PGC" psql -U postgres -d inkforge -At -F ' | ' -c "
SELECT status, count(*), COALESCE(sum(chunk_count), 0) FROM media_items GROUP BY status ORDER BY status;"
```
