# Suburban Secrets

> *Domestic crime thriller · suburban noir · dark comedy · adult.* A five-book series set in Oakridge Green, Little Aston and Sutton Coldfield, and in Birmingham (Aston, Digbeth, the Jewellery Quarter), West Midlands, UK.

**This repository is the MASTER copy of all series content.** The InkForge Studio app pulls from it every 60 seconds and pushes every change back to it. Edit anywhere (GitHub web, local clone, or Studio), because Git is the source of truth.

---

## 1. The Series

Gemma Lewis, an overworked, high-masking AuDHD GP practice manager, is jolted awake by the secrets under her suburb's surface. With Maria Campbell (cleaner, master keys, eyes) and DI Karen Croft (West Midlands Police, authority and erotic foil), she takes on a money-laundering syndicate, a coercive marriage and her own dormant sovereignty.

| Book | Folder | Title | Core engine |
| :-- | :-- | :-- | :-- |
| 1 | [`book-1-the-clean-slate`](book-1-the-clean-slate) | The Clean Slate | Forensic chemistry, regulatory clock, gated paranoia |
| 2 | [`book-2-camera-shy`](book-2-camera-shy) | Camera Shy | Digital coercion (Modern Slavery Act 2015), kinetic infiltration |
| 3 | [`book-3-a-taste-for-deception`](book-3-a-taste-for-deception) | A Taste for Deception | Corporate assassination, consensual sanctuary |
| 4 | [`book-4-a-domestic-arrangement`](book-4-a-domestic-arrangement) | A Domestic Arrangement | Asymmetric finance (POCA/UKFIU), sovereign eviction |
| 5 | [`book-5-clean-hands-dirty-money`](book-5-clean-hands-dirty-money) | Clean Hands, Dirty Money | Scorched-earth fraud, Birmingham canal hydrology |

Each book folder holds `outline.md` (4 acts) plus 24 numbered chapter beat-sheets (120 chapters in all).

Start with the **[Series Bible](series-bible.md)**.

---

## 2. Repository Map: The Three-Layer Ontology

Full rules: [`kb/worldbuilding/ontology-architecture.md`](kb/worldbuilding/ontology-architecture.md).

| Layer | Contains | Location |
| :-- | :-- | :-- |
| **Layer 1: World facts** (timeless, no plot spoilers) | People, places, world rules, style | [`kb/characters/`](kb/characters), [`kb/locations/`](kb/locations), [`kb/worldbuilding/`](kb/worldbuilding), [`kb/style/`](kb/style), [`kb/ground-rules.md`](kb/ground-rules.md) |
| **Layer 2: Story** | Books and chapters, plotlines, secrets, typed relationships | `book-*/`, [`kb/plotlines/`](kb/plotlines), [`kb/secrets/matrix.md`](kb/secrets/matrix.md), [`kb/relationships/`](kb/relationships) |
| **Shadow Layer: Research (RAG)** | Reference books and papers embedded in Postgres `pgvector` (`research_chunks`), plus the research notes in Git | [`kb/research/`](kb/research) |

```
series-bible.md                  Master Series Bible (thesis, engines, 5-book arc)
workflow-plan.json               Studio workflow / skill configuration
book-N-*/outline.md + NN-*.md    Layer 2: 4-act outline + 24 chapter beat-sheets
kb/characters/                   Layer 1: <surname>-<first>.md
kb/locations/                    Layer 1: nested folders mirror parent_id
kb/worldbuilding/                Layer 1: UK statutory/forensic rules, spatial atlas, ontology
kb/style/                        Layer 1: sensory and visual continuity directives
kb/plotlines/  kb/secrets/       Layer 2
kb/relationships/                Layer 2: {from_type}-{from_id}--{to_type}-{to_id}.md
kb/research/                     Shadow layer: augmentation reports, vector coverage checklist
kb/archive/                      Superseded material (kept for history, never edit)
```

---

## 3. Naming and Format Standards (strict)

- **Characters:** `kb/characters/<surname>-<first>.md`. Titles and nicknames go inside the page, never in the filename or id. Never merge two people into one file.
  - Every file has the same 12-key YAML frontmatter: `id, name, first_name, surname, title, nickname, age, role, public_face, secret_life, voice, arc`.
  - Below the frontmatter: `## Autobiography / Source Material` (lossless, edit freely) and `## Research & Craft Grounding (RAG-Linked)`.
- **Locations:** real nested folders, `<parent>/<sub-location>/<slug>.md`. Each must be concrete enough for AI image generation (where, lighting, appearance, atmosphere).
- **Relationships:** `{from_type}-{from_id}--{to_type}-{to_id}.md` with `from_type, from_id, relation, to_type, to_id, status`.
- **Language:** strict British English (`-ise`, `-our`, pavement, kerb, boot, mobile, chemist).
- **Jurisdiction:** England & Wales only (WMP, NCA, CPS, HMRC, FCA, UKFIU, PACE). Private citizens have no police powers. See [`kb/ground-rules.md`](kb/ground-rules.md) and [`uk-procedural-forensic-statutory-rules.md`](kb/worldbuilding/uk-procedural-forensic-statutory-rules.md).
- **Knowledge asymmetry:** characters never act on secrets they haven't learned yet in that chapter.

---

## 4. How the Research (RAG) Works

1. Source books and papers live in `/srv/media` and are chunked and embedded by `inkforge_worker` into Postgres `pgvector` (`research_chunks`).
2. Each character dossier has `- RAG_QUERY: …` cues under *Research & Craft Grounding*. Studio uses them in two places:
   - **Ghostwriter:** detects the characters in the current chapter and injects matching research excerpts.
   - **✨ Elaborate Tabs:** pulls excerpts to enrich the four tabs.
3. You can also write `{{RAG: your query}}` anywhere in a chapter or direction. It is expanded at generation time.
4. If no strong vector match exists yet, the API returns `rag_pending` and the model falls back to the local dossier directives. Nothing breaks.
5. Track what is embedded in [`kb/research/vector-rag-coverage-checklist.md`](kb/research/vector-rag-coverage-checklist.md).

Research notes: [`character-augmentation-report.md`](kb/research/character-augmentation-report.md) · [`series-bible-plot-augmentation-report.md`](kb/research/series-bible-plot-augmentation-report.md)

---

## 5. Working With This Repo

- **Edit on GitHub:** Studio auto-pulls every 60 s. Don't delete the frontmatter keys.
- **Edit in Studio:** changes auto-commit and push. The Version History tab shows diffs and can revert any commit non-destructively.
- **Local clone:** `git pull --rebase` before editing; push to `main`.
- **Never** put Layer 2 plot spoilers into Layer 1 files.
- Studio's AI "regenerate Series Bible" and "Harmonise" actions can rewrite `series-bible.md`. Review the diff in Version History afterwards.

## 6. Related

- App repository: [`gdwallage/inkforge`](https://github.com/gdwallage/inkforge) (Studio API/UI, worker, reader)
- Studio: `https://inkforge.wallage.org.uk/` · Reader: `https://books.wallage.org.uk/`

*Private repository. All content © the author.*
