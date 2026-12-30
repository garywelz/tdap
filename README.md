# Topological Data Analysis Project (TDAP)

TDAP studies persistent cohomology and the circular/toroidal coordinates it recovers from data — and, downstream, where that machinery can detect cyclic or recurrent structure in domains that were not built with topology in mind.

TDAP is a new engine in the Copernicus science suite, alongside [GLMP](https://github.com/garywelz/glmp) and [ATAP](https://github.com/garywelz/atap). This repository holds the engine's open questions. As of 2026-12-29, TDAP has a 199-paper metadata-first corpus (see **Corpus status** below) grown from ten seed papers, following the acquisition and embedding pipeline already built for GLMP and ATAP in [copernicus-web](https://github.com/garywelz/copernicus-web) (a private repo). There is still no chart corpus; TDAP's one manuscript so far is the preprint below.

*Gary Welz · CUNY Graduate Center / New Media Lab · [gwelz@gc.cuny.edu](mailto:gwelz@gc.cuny.edu)*

Gary Welz is TDAP's interim owner: he holds its research questions and seeds until a domain researcher takes the role on (see [`docs/OWNERSHIP.md`](docs/OWNERSHIP.md)). The engine's corpus and infrastructure are maintained by Gary Welz.

**Browse TDAP:** the public page is the Hugging Face Space [garywelz/tdap](https://huggingface.co/spaces/garywelz/tdap), built from this repo's [`space/`](space/) folder.

## Preprint

TDAP's first preprint draft is on Zenodo:

Gary Welz, *Normalize before you lift: certified integer lifts for circular coordinates*, version 1, 23 December 2026. [doi:10.5281/zenodo.25578381](https://zenodo.org/records/25578381) (CC BY 4.0).

It is a preprint and has not been peer reviewed.

---

## Scope and use case

TDAP studies persistent cohomology and the circular and toroidal coordinates it recovers from data. It covers three things: the mathematics of that construction and what it requires of the underlying cocycle; the algorithms and software that compute persistent (co)homology at scale, and their tradeoffs; and where cyclic or recurrent structure appears in data that was not gathered with topology in mind, starting with biomedical and physiological data.

The engine gathers and organises the literature behind these questions, mainly in algebraic and computational topology, computational geometry, topological machine learning and dynamical systems, so that its owners can see what is established, what is contested and where the open problems are.

Out of scope: topology used only as a generic feature-extraction step, with no question about the topology itself; applications to finance and cryptocurrency.

## What lives in this repo

| | |
|---|---|
| **Open questions** | [`docs/research_focus.json`](docs/research_focus.json) — the engine's current questions and frontier. All three active questions are provisional as of 2026-09-19, pending the owner's confirmation. |
| **Seed papers** | [`docs/seed_papers.md`](docs/seed_papers.md) — the papers TDAP's citation-graph expansion grows from. Ten, all confirmed: six named by the collaborator, and four tdap-q3 seeds confirmed by Gary Welz as interim owner on 2026-12-29. The machine-readable record the Engine Onboarding loader reads is [`docs/seeds.csv`](docs/seeds.csv). |
| **Claude Project instructions** | [`docs/project_instructions.md`](docs/project_instructions.md) — the canonical, paste-in instruction set for running a Claude Project against this repo (v0.3, 2026-09-19). |
| **Hold list** | [`docs/hold_list.md`](docs/hold_list.md) — 65 papers held back in September 2026 and loaded into the corpus on 2026-12-29 on the owner's decision; kept as the record of what was held and why. |
| **Ownership** | [`docs/OWNERSHIP.md`](docs/OWNERSHIP.md) — who owns TDAP now and how the role is handed on. |
| **Hugging Face Space** | [`space/`](space/) — the source of the public page. Edit it here by pull request; the Space on Hugging Face is a published copy. |

Unlike ATAP and GLMP at this stage, there is no corpus table or manuscript directory yet. Those get added once TDAP has its own chart or manuscript artifacts.

---

## Corpus status (2026-12-29)

**199 papers.** On 2026-12-29 the four tdap-q3 seeds were confirmed and written to the corpus, together with all 65 papers from the hold list, on the owner's decision: 69 new records, 130 before. The 69 new records get their embeddings from the nightly embedding run.

The first 130 (2026-09-19, all embedded) were grown by one-hop citation-graph expansion from the six confirmed seed papers, keeping candidates cited by 2+ seeds or citing a confirmed seed directly. Full method, every number, and every verification step: [`TDAP_BACKFILL_RECON_2026-09-19.md`](https://github.com/garywelz/copernicus-web/blob/main/papers/TDAP_BACKFILL_RECON_2026-09-19.md) in `copernicus-web` (a private repo; the link opens only with access). The 65 papers held back then — broader background material from one seed's survey-style bibliography, plus everything reachable only from the four tdap-q3 seeds, which were not yet confirmed — are listed in [`docs/hold_list.md`](docs/hold_list.md).

Known limits (detail in the recon doc above): choosing TDAP in the live Knowledge Engine scopes paper retrieval on Browse, Search and Ask Questions to TDAP's tagged papers (since 2026-10-04, BULLETIN entry 017 in copernicus-governance), but not the Knowledge Map; all three questions now have tagged papers; a couple of DOI pairs point to the same underlying paper (kept as separate records, not deduplicated); a few titles carry unnormalized HTML or LaTeX artifacts from their source metadata; one seed (Scoccola et al.) has no DOI on file, only an arXiv id.

---

## Open items

- **The future graphics/chart bucket should be format-agnostic, not Mermaid-specific.** GLMP and ATAP both settled on Mermaid diagrams for their process/proof charts; TDAP has explicitly deferred deciding on a chart format for version one (no TDAP chart family yet — see `copernicus-web`'s `PROCESS_FAMILY_COLLECTIONS`). When TDAP does grow chart or diagram artifacts, the format should be chosen for what persistent-cohomology and circular-coordinate objects actually need to show (e.g. persistence diagrams, barcodes, toroidal embeddings) rather than defaulting to the nodes-and-edges shape Mermaid is built for — the same "anti-hammer" caution ATAP's own `research_focus.json` (`atap-f3`) already raises about its own domain.
- **License is currently mirrored from ATAP/GLMP (CC0 1.0 Universal)** as a default, not yet confirmed with the collaborator.
- **The collaborator's GitHub username is not yet known** — no collaborator added yet, though the repo is now public and readable/forkable without one.

---

## Using TDAP inside your own Claude

TDAP is part of the Copernicus Knowledge Engine suite, led for now by Gary Welz (CUNY Graduate Center / New Media Lab) as interim owner. If you use Claude, you can give it live access to this project's current state — it fetches directly from this repository, so it stays current automatically without any uploading or re-syncing.

**Set it up once:**

1. In Claude, create a new Project (name it "TDAP" or similar).
2. Turn on web access for the Project — the instructions below fetch live files from this repo, which needs it.
3. Open [`docs/project_instructions.md`](docs/project_instructions.md), copy its full contents, and paste them into the Project's custom instructions.
4. Fill in the `[bracketed]` items in what you pasted — those are yours to decide, not preset.

`docs/project_instructions.md` is the single canonical instruction set — this README doesn't carry its own separate copy, so there's nothing here to fall out of sync. If the instructions need to change, edit that file, not this section.

## Background

TDAP's anchor-author overlap with GLMP is not incidental: Dr. Mikael Vejdemo-Johansson (CUNY Graduate Center) already collaborated on a persistent-homology pilot over GLMP's gene-regulatory circuit corpus (`glmp/tda-analysis/`, part of the CopernicusAI / NSF CISE proposal) — computing H1 loops over 108 processes and finding that the most persistent loops correspond to known feedback circuits (lac operon, two-component signaling, SOS response). TDAP is the topology-first counterpart: instead of applying TDA to an existing biological corpus, it builds a corpus around the topology itself — starting from persistent cohomology and circular coordinates, with computational-topology-at-scale and biomedical applications as adjacent questions.

## License

[CC0 1.0 Universal](LICENSE) — the contents of this repository are dedicated to the public domain to the extent allowed by law.
