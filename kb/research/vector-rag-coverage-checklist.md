---
id: vector-rag-coverage-checklist
title: Vector / RAG Coverage Checklist — Character Augmentation Corpus
category: research-tracking
status: pending-verification
last_checked: pending
---

# Vector / RAG Coverage Checklist (Placeholder — Return When Vectors Ready)

> **Purpose:** Tracks whether each research book/paper cited in [character-augmentation-report.md](character-augmentation-report.md) is embedded in Postgres `pgvector` (`research_chunks`) so InkForge's live Character-RAG (`- RAG_QUERY:`) hooks retrieve real passages from the source corpus.
>
> **Status:** `PENDING_VECTOR_CHECK` — Postgres WAL recovery and `/srv/media` embedding worker (`inkforge_worker`) were still in progress when this placeholder was created. Return here once `databases_postgres` is healthy to mark each source `[x] Embedded` or `[ ] Missing (needs upload/ingest)`.

## Cited Sources & Vector Status

| Status | Source Title | Author / Publisher | Characters Grounded | Vector Chunks | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[ ]` Pending | *Autism and Being Monotropic: What Medical and Other Practitioners Need to Know* | Clinical / Monotropism | `lewis-gemma` | `TBD` | Compressive silk armour / tactile regulation |
| `[ ]` Pending | *Sensory Perceptual Issues in Autism and Asperger Syndrome* | Olga Bogdashina | `lewis-gemma` | `TBD` | Gestalt perception & post-exertion sensory crash |
| `[ ]` Pending | *In Too Deep* | Lee Child | `lewis-gemma`, `campbell-maria` | `TBD` | "Look twice, act once" & forensic "gaps" |
| `[ ]` Pending | *Jack Reacher's Rules* | Lee Child | `lewis-gemma`, `campbell-maria` | `TBD` | Lock scratches, salary expenditure tells, cleaner invisibility |
| `[ ]` Pending | *No Middle Name* | Lee Child | `pendelton-arthur` | `TBD` | Algorithmic physical tracking & optical precision |
| `[ ]` Pending | *An examination of strategies employed by female protagonists to confront victimhood in domestic noir* | Samarawickrama (University of Nottingham) | `lewis-gemma` | `TBD` | 5-stage domestic noir agency arc |
| `[ ]` Pending | *Gaslighting: Domestic Noir, the Narratives of Coercive Control* (incl. Patrick Hamilton *Gas Light* & CPS Guidance) | Deborah Philips | `davies-mark`, `bennett-chloe` | `TBD` | Administrative coercive control & "confusion of mind" |
| `[ ]` Pending | *Financial Infidelity or Financial Abuse?* | Psychology Today UK | `davies-mark` | `TBD` | Housekeeping allowance & exit-liquidity denial |
| `[ ]` Pending | *Ghost Directors and Shell Companies: Disrupting UK High Street Crime* | Sayari Corporate Intelligence | `davies-mark` | `TBD` | 18 high-street cash fronts & straw directors |
| `[ ]` Pending | *Collared: The Story of a Sir and Her Priest* | Melissa Cohen | `vance-julian` | `TBD` | Relief from executive self-monitoring in submission |
| `[ ]` Pending | *Mating in Captivity* | Esther Perel | `vance-julian` | `TBD` | High-status male erotic surrender & emotional nurture |
| `[ ]` Pending | *Hope on the High Street* | GOV.UK / NCA / The Guardian | `croft-karen` | `TBD` | £12bn UK criminal cash / £1bn high-street laundering |
| `[ ]` Pending | *Open: A Polyamory Memoir* (quoting Dr. Justin Lehmiller) | Rachel Krantz / Justin Lehmiller | `croft-karen`, `lewis-gemma` | `TBD` | Consensual surrender as cognitive relief for anxious/AuDHD minds |
| `[ ]` Pending | *Best Lesbian Erotica 2007* | Anthology | `croft-karen`, `lewis-gemma` | `TBD` | Tenderness & safety inside dominant queer intimacy |
| `[ ]` Pending | *A Guide to Asperger Syndrome* | Christopher Gillberg | `pendelton-arthur` | `TBD` | Sensory tactile precision & dignified mid-century couture |
| `[ ]` Pending | *National Risk Assessment of Money Laundering and Terrorist Financing 2025* | GOV.UK / HM Treasury & Home Office | `hollis-darren`, `trent-marcus` | `TBD` | Corporate shell separation & urban regeneration laundering |

## How to Verify & Refresh This Checklist Later

Once `databases_postgres` is `healthy`, run:

```bash
PGC=$(docker ps -q -f name=databases_postgres | head -n1)
docker exec "$PGC" psql -U postgres -d inkforge -c "
SELECT title, status, chunk_count
FROM media_items
WHERE title ILIKE ANY (ARRAY[
  '%monotropic%','%bogdashina%','%sensory perceptual%','%in too deep%',
  '%reacher%','%no middle name%','%domestic noir%','%gaslight%',
  '%financial%','%sayari%','%ghost director%','%collared%',
  '%mating in captivity%','%perel%','%high street%','%polyamory%',
  '%lesbian erotica%','%gillberg%','%asperger%','%national risk assessment%','%coercive%'
])
ORDER BY status, title;"
```

Any source not yet in `media_items` (or still `queued`) can either be dropped into `/srv/media` for `inkforge_worker` to embed, or left using the local fallback directives already written into each character's `## Research & Craft Grounding (RAG-Linked)` section.
