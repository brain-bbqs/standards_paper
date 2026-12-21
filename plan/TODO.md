# Paper TODO

*Last updated 2026-12-18.
Draft: `draft/` (Sections 1–10, statements, Methods, figure registry, references; main text ≈ 7,700 words incl. tables, abstract 169/170 words).
Figures: `figures/`.
Knowledge-graph issues: `knowledge_graph/TODO.md` (summarized in section 5 below).*

## How to use this list

- Tick `[x]` when done and move the item to **6. Resolved** with a one-line note and date.
- **Owner** says who has to act: **OR** (Oliver Rübel), **YOH** (Yaroslav Halchenko), **core** (core writing team), **authors** (all co-authors), **WG** (BBQS Data Standards Working Group), **BBQS** (BARD.CC / DCAIC / program staff), **teams** (NWB, BIDS, Psych-DS, HED, EMBER, DANDI maintainers), **Claude** (can be done by Claude on request, e.g., literature or web checks, text edits, scripts).
- In the draft, `[TODO-Cn]` marks a claim listed in section 4, and `[REF: …]` a citation still to be inserted (see `draft/13_references.md`).
- Run `make check` after editing.
  It reports claim markers without an entry, entries without a marker, and file paths in this list that no longer exist.

## Summary

| Section | Open items | Blocking submission? |
|---|---|---|
| 1. Decisions | D2, D4, D5, D8, D9, D10, D11 | D4, D8, D10, D11 |
| 2. Actions | A1–A8, S1–S6 | A1, A2, A4, A5, A6, S1–S5 |
| 3. Figures | F2–F6 | all |
| 4. Claims | C1–C43 (42) | all, before submission |
| 5. Knowledge graph | see `knowledge_graph/TODO.md` | 1.1–1.3 (Fig. 3, Section 4 results) |

---

## 1. Decisions (open)

- [ ] **D2 — Length and tables** No word limit at Scientific Data, so no cuts are required.
  Tighten for readability; Tables 2 and 3 already sit in the text as formal tables.
- [ ] **D4 — How prescriptive are the recommendations?**
  *(OR, WG, BBQS)*.
  Section 7 gives R1–R11 "derived from the BBQS guideline".
  Confirm the framing (community guidance vs. program requirements) with the WG and program staff.
- [ ] **D5 — Ontology layer wording** *(core)*.
  One layer with the ontology/terminology distinction explained (Section 2, video analogy: fixed category list vs. category hierarchy).
  Confirm wording (claim C4).
- [ ] **D8 — Six layers vs. the literature**.
  Remaining sub-decisions (the layer-3 name is resolved, see section 6):
  - [ ] The introduction now says we "use [FAIRsharing and RRID] as the basis for the map".
    Keep that claim only if Section 2 makes the link explicit (see the next item).
  - [ ] Add a short "relation to existing classifications" paragraph to Section 2.
    The usual life-science distinction is reporting guidelines / models and formats / terminologies, plus repositories and policies [REF: Sansone 2012; Sansone 2019]; FAIRsharing record types match it (our harvest: 314 model/format, 257 terminology, 62 reporting guideline, 14 identifier schema).
    Our contribution is splitting FAIRsharing's single "model and format" type into dataset organization, file organization, formats, and schema languages.
  - [ ] Cover what the map leaves out (reporting guidelines / minimum information such as COBIDAS, ARRIVE, CDEs; persistent identifiers; access protocols / APIs; provenance; policies and licences) in one paragraph and a note under Table 1, not as more layers.
    State that modelling standards (NeuroML, SONATA, PyNN) are out of scope.
  - [ ] Stack geometry for Fig. 5, now the only stack diagram (Figs. 1 and 2 have none): keep six stacked layers, or draw a four-level structural stack (archives, dataset organization, file organization, formats) with ontologies/terminologies and schema languages as cross-cutting columns.
    The design draft (F10, v3) uses the four-level structural stack, with ontologies (4) and schema languages (6) as side panels next to the file and dataset organization rows.
- [ ] **D9 — Journal logistics** *(OR)*.
  Scientific Data APC and who pays (plan Q6); whether to send a pre-submission enquiry (planned ~Nov 17) or submit directly.
- [ ] **D10 — Community rule for bridges** *(OR, core)*.
  Adopt the proposal in `knowledge_graph/TODO.md` 1.2: a technology's *home* community is where it originated and is governed; other tags mean "communities served" and are reported separately.
  Determines the numbers in Section 4 (claim C25) and Fig. 3.
- [ ] **D11 — Study and project organization: within layer 3 or a layer of its own?**
  *(OR, YOH, core)*.
  Section 2 now says, within dataset organization standards (layer 3), that one BIDS dataset can hold several experiments of a study, that since v1.10.1 a BIDS study dataset keeps it together with its source and derived data, and that experiments kept as separate datasets, in different standards or archives, are not covered.
  The alternative, raised in the reviews of PRs #20 and #24, is a separate "study/project organization" layer for that cross-dataset level (EMBER projects, DANDI schema, BIDS study datasets), which would also let the paper name the lack of standards for organizing data across datasets and archives; it would change Fig. 1, Tables 1–3, the knowledge graph, and Fig. 5 (D8).

## 2. Actions (open)

**People and authorship**
- [ ] **A1** Author list and CRediT roles: to be decided (not necessarily all poster authors); close Nov 14 *(OR)*.
  The draft says "we developed" the BBQS guideline (Sections 1, 7) and thanks WG members "who are not authors" (Acknowledgements).
  Check this still fits once the author list is final *(OR)*.
- [ ] **A3** Assign section leads from the contributor list to review each section *(OR)*.
- [ ] **S4** Competing-interest statements from all authors; several authors lead standards or archives discussed in the paper *(authors)*.
- [ ] **S5** Complete funding list for all authors (`draft/10_statements.md`) *(authors)*.
- [ ] **A8** Move to Google Docs for the full author group once the core team has reviewed *(OR)*.
- [ ] **A9** *(later)* Consider a BBQS FAIR Implementation Profile (Schultes 2020) as a supplement: one row per FAIR principle with the BBQS technology choices from Sections 6–7; needs BBQS WG endorsement (D4) and EMBER for archive-policy rows (access, metadata longevity, licence, provenance) *(OR, WG, EMBER)*.

**External input**
- [ ] **A2** BBQS clearance to publish the **aggregate** inventory statistics (Section 5, Fig. 4), and agreed wording for the source *(BBQS)*.
- [ ] **A4** NWB, BIDS, Psych-DS, HED, and EMBER teams check Section 6, Table 3, and R1–R11 *(teams)*.
- [ ] **A5** Versioned release of the BBQS guideline (e.g., Zenodo) to cite; the guideline still has many "TODO — how to store?" entries *(WG)*.
- [ ] **S2** Contact for access to the BBQS project inventory (Data Availability statement) *(BBQS)*.

**Release and licensing**
- [ ] **A6** Zenodo DOI for code and data (`knowledge_graph/`, `analysis/`, `figures/`) *(OR; Claude can prepare)*.
- [ ] **S1** Licence terms for redistributing RRID and FAIRsharing data (FAIRsharing CC BY-SA?)
  *(OR; Claude can check)*.
- [ ] **S3** Licences for code (e.g., BSD-3 or MIT) and data (e.g., CC BY 4.0) *(OR)*.

**References**
- [ ] **A7** Resolve references marked ? or — in `draft/13_references.md` *(Claude)*.
- [ ] **S6** Convert references to Nature style with DOIs (BibTeX/Zotero) *(Claude)*.

**Submission files**
- [ ] **A10** Add a submission build (e.g., `make submission`) next to the review build (`make pdf`), which already has line numbers *(Claude)*:
  - Leave out working notes: `[TODO-Cn]` and `[REF: …]` markers, word-count targets, draft-status lines, the display-items table in `draft/12_figures_tables.md`, and the table of contents.
  - References in Nature style, cited by number in the text (after S6); leave out the working list in `draft/13_references.md`.
  - Suppl. Table S1 (RDA indicators): Scientific Data discourages supplementary files unless they add ~10 pages or more, so keep it in the manuscript as a regular table (or decide otherwise).
  - Initial submission: PDF is accepted.
    Revision: `.docx` or one self-contained `.tex` with the references written into it (no separate `.bib`/`.bbl` files or style files).
  - Check the required headings for an Article (Data Availability, Code Availability, Author Contributions, Competing Interests) and the figure-legend limit (F6).

## 3. Figures (open)

Files: `figures/` (one folder per item, see `figures/README.md`).
Legends: `draft/12_figures_tables.md`.
Rebuild generated figures with `make figures`.

- [ ] **F2** Design Fig. 1 as a single panel: a generic video-sharing app with callouts to the six layers and neuroscience examples (`figures/fig1_ecosystem_map/README.md`; analogy from poster slide 6).
  No real platform name, logo, or look in the artwork.
  Redraw from the poster: Fig. 6b (`figures/fig6_bridges_future/`).
  Use "file organization standards" and the outcome of D8 *(designer / figure lead)*.
- [ ] **F3** Final artwork for Fig. 2 (FAIR staircase, `figures/fig2_fair_levels/`) and Fig. 5 (BBQS stack, `figures/fig5_bbqs_stack/`); design drafts exist for both *(designer)*.
- [ ] **F4** Review Fig. 4 (`figures/fig4_bbqs_data/fig4_bbqs_data.pdf`): keep the species panel? show "exploratory behavior" (no guideline entry) as a gap?
  *(OR, core)*.
- [ ] **F5** Polish Fig. 3 (`figures/fig3_knowledge_graph/`): label collisions, how to show shared infrastructure edges, colour-blind palette; after D10 and edge verification *(Claude, then OR)*.
- [ ] **F6** Shorten legends to ≤350 words in total; sans-serif fonts, white backgrounds *(Claude)*.
- [ ] **F7** Review the Fig. 2 design draft (`figures/fig2_fair_levels/fig2_fair_levels_design.pptx`): staircase only, steps styled and numbered like Fig. 1, climbing arrow and summit flag; check the FAIR principles per step (definitions in the speaker notes; the RDA mapping is only in Suppl. Table S1) *(OR)*.
- [ ] **F9** Re-export the PNG previews of Fig. 1 and Fig. 2 from PowerPoint after the layer renumbering (the .pptx files are updated; the PNGs still show the old numbers) *(OR)*.
- [ ] **F10** Review the Fig. 5 design draft v2 (`bbqs-standards/content/guidelines/figures/bbqs-standards-stack.svg`): stack geometry (D8), the data groups and paths (Table 3), and the status of each in-progress item (NWBEPs, BEPs, Neuro Termsets, BIDS PR #2367, Psych-DS extensions; status as of the Oct 2026 forum).
  Check with the BBQS WG and the NWB, BIDS, and Psych-DS teams (C17, C37); recheck status before submission *(OR, WG)*.
  Table 3 follow-ups the figure raises: questionnaires in BIDS "partial" (phenotype/); a row or note for multi-subject data (ndx-multisubjects, planned BEP).
  NWB box: OR suggested listing pupil tracking (review of PR #8); the box names data groups ("behavior"), not core types such as EyeTracking and PupilTracking, so decide on one level of detail.
- [ ] **F8** Suppl. Table S1 (in `draft/12_figures_tables.md`): review the layer contributions with a FAIR expert (C6); export as a spreadsheet for the supplement *(core, Claude)*.

## 4. Claims that need support

| ID | Section | Claim / text | What is needed | Owner |
|---|---|---|---|---|
| C1 | 1 | Experiments now generate terabytes each | Citations with concrete numbers (Neuropixels, whole-brain imaging, multi-camera video) | Claude |
| C2 | 1 | BRAIN archive sizes | **DANDI** 1,197 Dandisets, 2.44 PB from `api.dandiarchive.org/api/stats/` (authoritative; cite with access date). **BossDB** ~1.03 PB, >10 petavoxels and **NeMO** >1 PB, >3 M files: from search snippets, verify. **BIL** petascale, ~7,000 datasets (Kenney 2024): verify. **OpenNeuro**: get an official figure. Consider DABI, NEMAR, EMBER. Do not use the BRAIN KB roundtable summary (not for distribution) | core (archive contacts); Claude for re-checks |
| C3 | 1 | AI raises the value of consistently structured data | Citation (AI-readiness / foundation models) or soften | Claude |
| C4 | 2 | Ontologies and terminologies in one layer | Team confirmation (D5); optional citation | core |
| C5 | 2 | Origin and funding of standards (research vs. vendor vs. archive) | NWB, BIDS, and DICOM are cited; name and cite one or two archive- or consortium-specific standards (e.g., DANDI layout, SPARC SDS) | Claude |
| C6 | 3 | Six levels of FAIRness (Table 2), one per layer that adds a capability; mapped to the RDA FAIR Data Maturity Model in Suppl. Table S1; schema languages enable levels 2–3 | Check the level and layer assignments of the RDA indicators in Suppl. Table S1 with a FAIR expert; check FAIRsFAIR v0.8 metric IDs against the specification. F-UJI demonstration on example datasets deferred until after this review | core (FAIR expert); Claude for F-UJI |
| C7 | 5, Methods | BBQS inventory statistics | Clearance (A2); name, date, and maintainer of the inventory | BBQS |
| C8 | 5 | 13 species groups | Check "fish" and "fly" entries (is "fish" zebrafish?) and whether any award is missed | Claude |
| C9 | 5 | Terminologies and atlases are sparse for many BBQS species | Citation or examples (atlases for mouse, rat, human, marmoset; few for cowbird, cichlid, acoel) | Claude |
| C10 | 5, Methods | Modality counts from keyword matching (video 25, wearables 18, pose 13, audio 13, eye tracking 10, ephys 13, EEG 8, ophys 5) | Manual check against the source entries; adjust keywords | Claude |
| C11 | 5 | 18 standards answers: NWB 11, BIDS 4, none 3; 3D pose stored as NumPy | Check; the questionnaire may be outdated (re-survey?) | Claude; BBQS |
| C12 | 5 | Sharing: archive 13/18, cloud drives 14/18, GitHub 14/18 | Check; are cloud drives and GitHub used for data or code? | Claude; BBQS |
| C13 | 6 | Why these standards were chosen (open, community-governed, BRAIN-supported, accepted by EMBER, extensible) | Confirm with the WG; cite charter or minutes if any | WG |
| C14 | 6 | EMBER privacy levels; many projects record identifiable human data | EMBER documentation; aggregate count of human projects with video or audio | teams (EMBER); Claude for count |
| C15 | 6, 7 | BEP032 would bring NWB into BIDS | Not in a released BIDS version as of v1.11.2 (2026-09-29; checked against the BIDS changelog on 2026-10-17). Draft specification in bids-specification PR #2307. Cite the BEP032 page or pull request; update Sections 6, 7, and 8 if it is released before submission | Claude; teams |
| C16 | 6 | HED for NWB via ndx-hed; "one of few annotation systems that work across standards" | ndx-hed citation; soften or support "one of few" | Claude; teams (HED) |
| C17 | 7 | Table 3 entries | Check by NWB/BIDS/Psych-DS teams (A4); BIDS status for GPS. Video and audio of behaving subjects (BEP047) and stimuli (BEP044) completed BIDS community review in November 2026 (bids-specification issue #2568) but are not yet released; update Table 3, Fig. 5, and the guideline when they are | teams; Claude for web check |
| C18 | 7 | Store pose with ndx-pose or Motion-BIDS | Does Motion-BIDS suit 2D/3D pose from video (it targets motion capture)? Cite ndx-pose | Claude; teams |
| C19 | 7 | Synchronization must be documented; cannot be reconstructed afterwards | Citation or soften; does any standard define clock-alignment metadata? | core; Claude for search |
| C20 | 7 | Behavior ontologies (NBO) exist but are rarely used in BBQS | Cite NBO; check other behavior vocabularies; inventory shows one award considering NBO | Claude |
| C21 | 7 | Large and continuous recordings (split raw/processed; multi-day data) | Guideline section is unfinished; needs WG content | WG |
| C22 | 7 | Early standardization is cheaper than conversion at the end | Citation or soften | Claude |
| C23 | 8, Methods | Behavior × guideline coverage (`analysis/behavior_coverage.csv`) | Check coding against the guideline; "cognitive tasks" Psych-DS entry is TODO in the guideline although Psych-DS lists task data; truncated "reproductive b" entry may be a 4th award | Claude; WG |
| C24 | 8 | Technologies without guidance (force plates, VR, home cage, coding software, thermal, smart devices); most such data could be stored with generic NWB or BIDS mechanisms but lack dedicated types, metadata, and a defined place; data from several interacting animals need more | Support or soften the generic-mechanisms claim (Section 8), and decide with the WG whether the guideline should say how to use these mechanisms. Table 3 vs guideline: NWB cell for EMG is "—" while wearable sensors and audio have "✓ (TimeSeries)"; Psych-DS cell for eye tracking is "tabular only" while the guideline has TODO. Pending in the guideline: Figure 2 legend key and caption "No dedicated standard yet" (follow-up to brain-bbqs/bbqs-standards PR #10), then update the submodule here. Guideline sync so far: see Resolved 2026-12-07 | WG; OR; YOH |
| C25 | 4, 8, Methods | Knowledge-graph results, counted per connection (pair of technologies; decided 2026-10-09): 72 technologies, 122 relationships forming 110 connections; 88/110 connect layers; 52/110 involve shared infrastructure; 26 of 58 domain-specific connections cross communities, 23 of them through BIDS, NWB, HED, or EMBER (BIDS alone in 14). Two of the 26 are generic RRID "related to" links (BossDB–EMBER, DANDI–EMBER) whose meaning is unconfirmed | Resolve `knowledge_graph/TODO.md` 1.1–1.3 and D10, then update the numbers (`knowledge_graph/output/stats.md`) | core; Claude for re-run |
| C26 | 4 | Many documented relationships are not recorded in registries | Do not state a number until the FAIRsharing relations are complete (`knowledge_graph/TODO.md` 1.1); some "missing" relations may only be missing from the REST API. Decide whether we submit the missing relationships to FAIRsharing/RRID ourselves (and say so in the paper) or leave it to the technology teams | OR (FAIRsharing contact) |
| C27 | 8 | LinkML as a bridge; Psych-DS is defined in LinkML; NWB schema being expressed in LinkML; exploratory LinkML work for BIDS | Cite LinkML; cite the NWB-in-LinkML effort(s) and the BIDS LinkML exploration (OR to name which projects to cite and how to describe their status) | OR, Claude |
| C28 | 8 | Highest-value bridges for BBQS | Team agreement (a recommendation of the paper) | core |
| C29 | 9 | Reuse at scale needs remote/partial access, virtual datasets, curation | Citations (cloud-native formats, DataLad) | Claude |
| C30 | 9 | Minimal required metadata still needed with AI-generated annotation | Citation, or frame as our position | core |
| C31 | 9 | Standards are long-lived infrastructure; software changes faster | Citation (research software sustainability) or frame as position | Claude |
| C32 | 9 | Knowledge bases connecting data, metadata, and derived findings across archives are a natural next step (BRAIN Initiative mention removed by OR) | Cite a public source only (e.g., the BRAIN KB paper when available); never the roundtable summary | core |
| C33 | 3 | BICCN/BICAN multi-archive stacks (NeMO, BIL, DANDI, BossDB; catalog; NIMP) | Confirm NIMP description and whether BICAN uses BossDB; cite BICCN 2021 and the portals | core (BICAN contact); Claude for citations |
| C34 | 3 | Maturity of standards is better described by technology readiness scales | Citation, or remove | Claude |
| C36 | 7 | R11: DANDI accepts NWB; OpenNeuro, NEMAR, and DABI accept BIDS | Check which standards each archive accepts (DABI: BIDS and NWB?); cite archive pages | Claude |
| C38 | 3 | General FAIR assessments can test only whether data follow a community standard; whether data have the structure, units, timing, and metadata a standard requires can be checked only with that standard's validators | FAIR-expert check; optionally cite a discussion of domain-specific FAIR assessment (e.g., FAIR-IMPACT discipline-specific metrics) | core (FAIR expert); Claude |
| C37 | 8 | Gaps are being addressed: events/annotations, links to external vocabularies, multi-subject data, via NWB proposals/extensions and BIDS BEPs | OR to pick 2–4 representative examples to cite (e.g., NWBEP001 / PyNWB 4.0 core events; relevant behavior/multi-subject BEPs; NWB multi-subject work) | OR |
| C39 | use cases | MouseDyad-10M: 55 sessions of about 20 min, male and female pair, 5 hardware-synchronized cameras, 150 fps, 15-node skeleton, about 9.9 M frames per camera, 19.8 M 3D poses (EMBER 000643). SLAP-2M: 74 sessions, 1 to 4 mice, 8 cameras, graded enrichment (EMBER 000642). Ferret hyperscanning: wireless extracellular electrophysiology from both ferrets of a pair, 5 cameras (EMBER 000547) | MouseDyad-10M numbers are from its Hugging Face dataset card; the SLAP-2M counts and all ferret details are from the EMBER conversion notes (brain-bbqs/data-ingest-task-force), not from a publication. Check against the LUC3D preprint and with the labs. 000643 and 000642 are to be released shortly: add their DOIs then. **000547 will stay embargoed for a while: get the Zhang lab's agreement to describe it in a public draft, and a citable record.** The ferret sessions have 10 video files, 5 of behavior and 5 of calibration, from 5 cameras | CB (Cody Baker); Claude |
| C40 | use cases | Pose (skeleton, labeled training frames, inference output with confidence) is carried by ndx-pose; each camera is one BEP047 video with a recording label and start time; frame index is simultaneous across cameras; 000643 is among the first uses of BEP047 on real data; in the ferret dataset each animal's electrophysiology is in its own NWB file and the camera trigger recorded by the electrophysiology system places video on the neural timeline | The MouseDyad-10M and SLAP-2M deposits keep the pose in native SLEAP files under `derivatives/`, with the NWB conversion planned: say so in the text, or convert first. Hardware triggering is stated for MouseDyad-10M but unconfirmed for SLAP-2M. In the ferret conversion the frame-trigger alignment is a planned follow-up, the videos currently start at the recording start, and no pose is included yet: keep the wording as capability ("can be placed") or update when done. Check the ndx-pose description with the NWB team and the BEP047 statement with the BIDS team | CB; teams (NWB, BIDS) |
| C41 | use cases, 8 | Issues met in the three conversions: pair or cohort as the BIDS subject (nine MouseDyad-10M animals in many pairs; SLAP-2M animals not identified across sessions, cohorts by coat-color counts); sex of a pair entered as unknown and per-animal metadata in an additional table; 2D tracks numbered while 3D tracks are named by animal, with residual identity swaps; ferret videos stored beside one animal's NWB file and referenced from the other, session-level intervals written into both files; no annotations of interactions in any of the three deposits yet | All of this is from the EMBER conversion notes (brain-bbqs/data-ingest-task-force): confirm each point with the conversion team, and ask the Talmo and Zhang labs whether they agree to these issues being named for their datasets, in particular that SLAP-2M animals were not individually identified. Confirm that no deposit contains interaction annotations. Agree the five interim conventions with the WG and add them to the guideline. Per review of PR #23, this section stays with issues met in practice; the ecosystem-wide gaps (multi-subject support in NWB and BIDS, ndx-multisubjects, C37) belong to Section 8, which now states them in general form after C24 (shared recordings belong to no subject; interval and event tables have no defined reference to participating subjects or roles; attribution rests on track names and array order): confirm these with the NWB, BIDS and HED teams | CB; WG; teams |
| C42 | use cases | Human use case, focused on the privacy challenges of data from human participants (review of PR #23) | Select the dataset (issue #18), invite its authors, and write the subsection with the same structure (what works, issues met in practice, interim guidance) | CB, AK (Alireza Kazemi) |
| C43 | use cases | Single-subject use case (Gao 2026, EMBER 000463): one mouse per session; high-speed camera with a side view; DeepLabCut pose of hands, nose and nares; nasal thermistor; optogenetic manipulation; camera exposure digitized with the thermistor signal; every data stream has a defined place in NWB (the sentences on acquisition versus processing were removed in review of PR #23, so check (c) is no longer needed for the text) | The experiment is described from the article's Methods (PMC copy). **The contents of 000463 were not inspected** (the EMBER page needs a browser): confirm against the files that (a) the optogenetic sessions are in the deposit and stored with the NWB optogenetics types, which the BBQS conversion notes for this lab do not mention (they list thermistor, sound, camera exposure and trigger channels, videos and DeepLabCut pose); (b) the pose is stored with ndx-pose and linked to its video; (c) how acquisition and processing are separated: the conversion notes describe two files per session, a raw one with the 50 kHz signals and a processed one with videos and pose, both under `acquisition`; (d) subject metadata are real, since the conversion notes say they are placeholders in the current converter; (e) the access status and DOI of 000463; (f) the camera view: the text follows the review of PR #23 (one high-speed camera with a side view), while the article's Methods describe a high-speed bottom-view camera with top and side cameras. Soften "nothing had to be invented" if any of these fails | CB; Shepherd lab |

## 5. Knowledge graph (summary of `knowledge_graph/TODO.md`)

These carry the Section 4 results and Fig. 3, so they block submission.
Details and the full checklist are in `knowledge_graph/TODO.md`, section 0.

- [ ] **1.1 FAIRsharing relations.**
  The REST API omits relations shown on fairsharing.org.
  Contact FAIRsharing and/or transcribe the relations of the 46 seed records by hand *(OR)*.
- [ ] **1.2 Community rule** = decision D10 above *(OR, core)*.
- [ ] **1.3 Expert verification** of all curated edges and node layers/communities *(domain reviewers)*.
- [ ] **2.1–2.5 Data gaps:** RRIDs by hand (`knowledge_graph/RRID_LOOKUP.md`) or via SciCrunch API permission; 25 seeds without FAIRsharing record; candidate seeds to add or drop *(OR / Claude)*.

---

## 6. Resolved

| Date | Item | Resolution |
|---|---|---|
| 2026-12-07 | C24 guideline sync | Guideline updated in brain-bbqs/bbqs-standards PRs #9 (EMG and eye tracking in BIDS since v1.11.0; BEP032, BEP044, BEP047 status) and #10 (grey box "No dedicated standard yet"); `bbqs-standards` submodule updated to that version (2026-12-07, commit b8b4c76), which Methods cites; coverage recoded (eye movements: BIDS supported; vocalizations: BIDS in progress, BEP047) and Fig. 4c redrawn; Fig. 5 legend, Table 3, Section 7, and Section 8 follow the new label; Table 3 intracellular ephys in BIDS: ext. (BEP032), as in the guideline |
| 2026-12-02 | F10 Table 3 follow-up | BIDS for raw behavioral video and for audio: "ext. (BEP047)" (PR #8) |
| 2026-10-09 | Pivot | Map of the ecosystem first, then recommendations for BBQS (`plan/paper_plan.md` §1) |
| 2026-10-09 | D1 Journal | Scientific Data, article type "Article". No word limit; Methods unlimited; abstract ≤170 words; ≤8 figures, ≤10 tables; legends ≤350 words in total; title ≤110 characters without colons, parentheses, or uncommon acronyms; required statements (Data/Code Availability, contributions, competing interests, funding, ethics) in `draft/10_statements.md`; Nature reference style with DOIs; data/code sharing required where relevant to results |
| 2026-10-09 | D7 Title | "Navigating neuroscience data standards for multimodal brain behavior quantification and synchronization" (103 characters) |
| 2026-10-09 | D8 layer name | Layer 3 renamed "file organization standards" (parallel to "dataset organization standards"); "file" in the broad sense, single file vs. directory is a format choice; knowledge-graph taxonomy label updated (node id `data_standard` unchanged) |
| 2026-10-09 | FAIR levels | Six levels (0–5) mapped to layers and FAIR principles; presented as an illustration of integration, not a new metric; related to 5-star Linked Open Data, Data Readiness Levels, and FAIR assessment tools |
| 2026-10-15 | Layer order | Layers numbered bottom-up to match the levels of FAIRness: 1 data formats, 2 file organization, 3 dataset organization, 4 ontologies & terminologies, 5 data archives, 6 schema languages. Applied to Table 1 (new # column), Section 2 (paragraph order), Fig. 1 and Fig. 2 badges, Fig. 1 caption, Fig. 5 legend, Sections 1 and 9 |
| 2026-10-15 | Fig. 2 | Layer stack removed (repeated Fig. 1 and the step labels); steps styled and numbered like Fig. 1; climbing arrow and summit flag; full mapping in the speaker notes. Fig. 5 is now the only stack diagram |
| 2026-10-15 | FAIR alignment | Levels aligned with the RDA FAIR Data Maturity Model in Suppl. Table S2 only (level and contributing layers for all 41 indicators; removed from Table 2 and Fig. 2 as too complex for the main text) (not one level per indicator, which under-credited standards); F-UJI named as one implementation (tools disagree, Sun 2022). Five-star Open Data removed (open/linked data, not FAIR). Tables 2 and 3 moved to `draft/12_figures_tables.md` |
| 2026-10-16 | Suppl. Fig. S1 | Dropped (lenient community rule not needed as a supplementary figure). Section 4 no longer discusses the lenient rule (C35 removed); it explains that each technology is assigned to the community in which it originated so the graph shows which connections cross communities. The lenient-rule graph is kept for review as an alternate figure, `figures/alternates/kg_lenient_community_rule/` (`make alt-kg-lenient`) |
| 2026-10-16 | Suppl. Table S1 | Dropped (standards comparison from the poster: modalities, formats, languages, funding/origin; supported one sentence in Section 2, which now cites NWB, BIDS, and DICOM directly). The RDA indicator table (Suppl. Table S2 in earlier entries) is renumbered Suppl. Table S1 |
| 2026-10-09 | D3 Knowledge graph | Main result: Section 4 and Fig. 3; lenient rule as Suppl. Fig. S1 (dropped 2026-10-16) |
| 2026-10-09 | D6, F1 Display items | 6 figures, 3 tables, 1 supplementary figure and table (Suppl. Fig. S1 dropped 2026-10-16); numbered in order of first citation; within journal limits |
| 2026-10-09 | Figures folder | `figures/` with one folder per item, `make figures`, `make check` |
| 2026-10-09 | KG counting | Undirected relations (*related to*, *interoperates with*) counted once per pair; 11 RRID links had been stored in both directions (133 → 122 relationships, 33 → 31 bridges) |
| 2026-10-09 | KG unit | Section 4 counts connections (pairs of technologies), matching Fig. 3; the stats report gives both connections and relationships |
| 2026-10-09 | Style | Prose colons and em-dash asides removed; opening reframed around the complexity of the ecosystem; video analogy woven through Section 2 with callbacks |
| 2026-10-10 | Fig. 1 | Single panel: a generic video-sharing app with callouts to the six layers, not a layered diagram. Layers are defined in Table 1 and shown as a stack in Fig. 2 and Fig. 5; Section 2 cites Fig. 1 for the analogy and Table 1 for the layers |
| 2026-10-10 | Fig. 2 | Shows the six layers as a stack beside the FAIR staircase, with connectors from each step to its layer; the only general stack diagram, reused for Fig. 5 |
| 2026-10-10 | Analogy | The video analogy is used only in Section 2 and Fig. 1; callbacks in Sections 3, 6, 8, and 10 removed |
| 2026-10-10 | Section 7 scope | Recommendations stated in general terms for multimodal brain–behavior studies; BBQS specifics (EMBER, DCAIC, synchronization) in a closing "Implementation in BBQS" subsection; title changed accordingly |

## Notes for reviewers

- Part I (Sections 1–4) maps the ecosystem; Part II (Sections 5–8) applies it to BBQS; Section 9 is the outlook and Section 10 the conclusion.
  See `plan/paper_plan.md` for decisions and the timeline.
- The BRAIN KB roundtable materials in `../brain_knowledge_base/` are marked "not for further distribution" and are used only as background; nothing from them is quoted or cited.
- BBQS inventory: only aggregate counts are in the repository (`analysis/output/bbqs_aggregates.json`); the workbook stays outside it.
