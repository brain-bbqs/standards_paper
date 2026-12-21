# References (working list)

Keys match the `[REF: …]` markers in the draft.
**Status:** ✓ = details recalled with confidence, still to be checked against the source before submission; ? = uncertain (authors, year, or venue must be verified); — = no reference identified yet.
Limit for a Perspective is typically ~60 references (verify with the journal).

## Standards, archives, registries

| Key | Reference | Status |
|---|---|---|
| Wilkinson 2016 | Wilkinson MD et al. The FAIR Guiding Principles for scientific data management and stewardship. *Sci Data* 3, 160018 (2016). | ✓ |
| Gorgolewski 2016 | Gorgolewski KJ et al. The brain imaging data structure, a format for organizing and describing outputs of neuroimaging experiments. *Sci Data* 3, 160044 (2016). | ✓ |
| Poldrack 2024 | Poldrack RA et al. The past, present, and future of the brain imaging data structure (BIDS). *Imaging Neurosci* 2, 1–19 (2024). doi:10.1162/imag_a_00103 | ✓ (from poster) |
| Teeters 2015 | Teeters JL et al. Neurodata Without Borders: creating a common data format for neurophysiology. *Neuron* 88, 629–634 (2015). | ✓ |
| Rübel 2022 | Rübel O et al. The Neurodata Without Borders ecosystem for neurophysiological data science. *eLife* 11, e78362 (2022). | ✓ (from poster) |
| Rübel 2019 (HDMF) | Tritt AJ, Rübel O et al. HDMF: Hierarchical Data Modeling Framework for modern science data standards. *IEEE BigData* (2019). | ? |
| Bidgood 1997 | Bidgood WD et al. Understanding and using DICOM, the data interchange standard for biomedical imaging. *J Am Med Inform Assoc* 4, 199–212 (1997). | ? |
| Linkert 2010 | Linkert M et al. Metadata matters: access to image data in the real world. *J Cell Biol* 189, 777–782 (2010). | ✓ |
| Moore 2021 | Moore J et al. OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies. *Nat Methods* 18, 1496–1498 (2021). | ✓ |
| EEG-BIDS | Pernet CR et al. EEG-BIDS. *Sci Data* 6, 103 (2019). | ✓ |
| MEG-BIDS | Niso G et al. MEG-BIDS. *Sci Data* 5, 180110 (2018). | ✓ |
| iEEG-BIDS | Holdgraf C et al. iEEG-BIDS. *Sci Data* 6, 102 (2019). | ✓ |
| Microscopy-BIDS | Bourget M-H et al. Microscopy-BIDS. *Front Neurosci* 16, 871228 (2022). | ? |
| Motion-BIDS | Jeung S et al. Motion-BIDS. *Sci Data* 11, 716 (2024). | ? |
| BIDS v1.10.1 | BIDS Contributors. The Brain Imaging Data Structure (BIDS) Specification, version 1.10.1 (2025-09-03). doi:10.5281/zenodo.17049022. https://bids-specification.readthedocs.io/en/v1.10.1/ (adds the "study" dataset type, which groups the source data, raw BIDS data, and derivatives of an entire study; bids-specification PR #1972) | ✓ (checked 2026-12-10 against the specification changelog, `src/CHANGES.md`, the "Study dataset" section of v1.10.1, and Zenodo; layout revised in v1.11.2, PR #2191: raw BIDS data in `rawbids/`, `phenotype/` added) |
| BIDS v1.11 | BIDS Contributors. Brain Imaging Data Structure specification, version 1.11.0 (2026-02-04): adds eye tracking (BEP020), atlases (BEP038), and electromyography (BEP042). https://bids-specification.readthedocs.io/en/v1.11.0/ (cite the Zenodo DOI of the release) | ✓ (checked 2026-10-17 against the specification changelog, `src/CHANGES.md`; BEP032 not in a release as of v1.11.2) |
| NeuroBlueprint | Neuroinformatics Unit, Sainsbury Wellcome Centre and Gatsby Computational Neuroscience Unit. NeuroBlueprint: a lightweight data specification for systems neuroscience, inspired by BIDS. https://neuroblueprint.neuroinformatics.dev (cite a versioned release if available) | ? (web resource; check title and version) |
| Psych-DS | Psych-DS specification / paper (Kline Struhl M et al.?) | — |
| DANDI docs | DANDI Archive documentation / Zenodo software DOI | — |
| EMBER | EMBER archive (emberarchive.org); paper or grants NIH R24MH136632 and 2R24DA064430 (RRID:SCR_026700) | — |
| Markiewicz 2021 | Markiewicz CJ et al. The OpenNeuro resource for sharing of neuroscience data. *eLife* 10, e71774 (2021). | ✓ |
| Subash 2023 | Subash P et al. A comparison of neuroelectrophysiology databases. *Sci Data* 10, 719 (2023). | ✓ (from poster) |
| Robbins 2022 | Robbins K et al. Building FAIR functionality: annotating events in time series data using Hierarchical Event Descriptors (HED). *Neuroinformatics* 20, 463–481 (2022). | ? |
| Sansone 2019 | Sansone S-A et al. FAIRsharing as a community approach to standards, repositories and policies. *Nat Biotechnol* 37, 358–367 (2019). | ✓ |
| Bandrowski 2016 | Bandrowski A et al. The Resource Identification Initiative: a cultural shift in publishing. *J Comp Neurol* 524, 8–22 (2016). | ✓ |
| LinkML | Moxon S et al. LinkML: an open data modeling framework. (year/venue?) | ? |
| openMINDS | openMINDS paper (Zehl L et al.?) | — |
| NIX / odML | Grewe J et al. A bottom-up approach to data annotation in neurophysiology. *Front Neuroinform* 5, 16 (2011) (odML); NIX citation? | ? |
| Halchenko 2021 | Halchenko YO et al. DataLad: distributed system for joint management of code, data, and their relationship. *J Open Source Softw* 6, 3262 (2021). | ✓ (if cited) |

## Archive sizes and consortia (added 2026-10-09)

| Key | Reference | Status |
|---|---|---|
| DANDI stats | DANDI Archive statistics API, https://api.dandiarchive.org/api/stats/ (accessed 2026-10-09): 1,197 Dandisets, 2,436,088,720,146,689 bytes | ✓ (web resource) |
| Hider 2022 | Hider R et al. The Brain Observatory Storage Service and Database (BossDB): a cloud-native approach for petascale neuroscience discovery. *Front Neuroinform* 16, 828787 (2022). | ? |
| Ament 2023 | Ament SA et al. The Neuroscience Multi-Omic Archive: a BRAIN Initiative resource for single-cell transcriptomic and epigenomic data from the mammalian brain. *Nucleic Acids Res* 51, D1075–D1085 (2023). | ? |
| Kenney 2024 | Kenney M et al. The Brain Image Library: a community-contributed microscopy resource for neuroscientists. *Sci Data* 11 (2024). | ? (article number/DOI) |
| BICCN 2021 | BRAIN Initiative Cell Census Network (BICCN). A multimodal cell census and atlas of the mammalian primary motor cortex. *Nature* 598, 86–102 (2021). | ✓ |
| BICAN data page | BRAIN Initiative Cell Atlas Network, Data, https://brain-bican.org/data (accessed 2026-10-09) | ✓ (web resource) |
| BICCN data page | BICCN, Data, https://biccn.org/data (accessed 2026-10-09) | ✓ (web resource) |

## FAIR assessment and readiness scales (Section 3, added 2026-10-09; RDA alignment 2026-10-15)

| Key | Reference | Status |
|---|---|---|
| Wilkinson 2019 | Wilkinson MD et al. Evaluating FAIR maturity through a scalable, automated, community-governed framework. *Sci Data* 6, 174 (2019). | ✓ |
| Bahim 2020 | Bahim C et al. The FAIR Data Maturity Model: an approach to harmonise FAIR assessments. *Data Sci J* 19, 41 (2020). doi:10.5334/dsj-2020-041 | ✓ |
| RDA FDMM 2020 | FAIR Data Maturity Model Working Group. FAIR Data Maturity Model: specification and guidelines. Research Data Alliance (2020). doi:10.15497/rda00050 | ✓ |
| Devaraju 2021a | Devaraju A et al. From conceptualization to implementation: FAIR assessment of research data objects. *Data Sci J* 20, 4 (2021). doi:10.5334/dsj-2021-004 | ✓ |
| Devaraju 2021b | Devaraju A, Huber R. An automated solution for measuring the progress toward FAIR research data. *Patterns* 2(11), 100370 (2021). doi:10.1016/j.patter.2021.100370 | ✓ |
| FAIRsFAIR metrics v0.8 | Devaraju A et al. FAIRsFAIR Data Object Assessment Metrics, v0.8. Zenodo (2025). https://zenodo.org/records/15045911 | ? (author list; check metric IDs) |
| Sun 2022 | Sun C, Emonet V, Dumontier M. A comprehensive comparison of automated FAIRness evaluation tools. *SWAT4HCLS 2022*, CEUR Workshop Proceedings 3127, 44–53 (2022). | ✓ |
| Lawrence 2017 | Lawrence ND. Data readiness levels. arXiv:1705.02245 (2017). | ? (arXiv number) |
| Mankins 1995 | Mankins JC. Technology readiness levels. NASA white paper (1995). | ? |

## Classifications of standards (for D8)

| Key | Reference | Status |
|---|---|---|
| Sansone 2012 | Sansone S-A et al. Toward interoperable bioscience data. *Nat Genet* 44, 121–126 (2012). | ✓ |
| Nichols 2017 (COBIDAS) | Nichols TE et al. Best practices in data analysis and sharing in neuroimaging using MRI. *Nat Neurosci* 20, 299–303 (2017). | ✓ |
| ARRIVE 2020 | Percie du Sert N et al. The ARRIVE guidelines 2.0. *PLoS Biol* 18, e3000410 (2020). | ✓ |
| Abrams 2022 (INCF) | Abrams MB et al. A standards organization for open and FAIR neuroscience: the International Neuroinformatics Coordinating Facility. *Neuroinformatics* 20, 25–36 (2022). | ? |

## Terminologies and ontologies

| Key | Reference | Status |
|---|---|---|
| Federhen 2012 | Federhen S. The NCBI Taxonomy database. *Nucleic Acids Res* 40, D136–D143 (2012). | ✓ |
| Mungall 2012 | Mungall CJ et al. Uberon, an integrative multi-species anatomy ontology. *Genome Biol* 13, R5 (2012). | ✓ |
| Wang 2020 | Wang Q et al. The Allen Mouse Brain Common Coordinate Framework: a 3D reference atlas. *Cell* 181, 936–953 (2020). | ✓ |
| Cell Ontology | Diehl AD et al. The Cell Ontology 2016. *J Biomed Semantics* 7, 44 (2016). | ? |
| Smith 2007 | Smith B et al. The OBO Foundry. *Nat Biotechnol* 25, 1251–1255 (2007). | ✓ |
| NBO | Gkoutos GV et al. The Neurobehavior Ontology. *Int Rev Neurobiol* 103, 69–87 (2012). | ? |

## Behavior and BBQS

| Key | Reference | Status |
|---|---|---|
| NWBEP001 | NWB Enhancement Proposal 001: event data types (proposal document; cite the published version or the NWB 2.10 schema release). Link from OR: docs.google.com/document/d/1qcsjyFVX9oI_746RdMoDdmQPu940s0YtDjb1en1Xtdw | ? (need citable form) |
| PyNWB 4.0 release | NWB team. PyNWB 4.0.0 release (NWB schema 2.10.0), 30 June 2026. https://nwb.org/news/pynwb-4.0.0-release/ | ✓ (checked 2026-10-10: EventsTable, TimestampVectorData, DurationVectorData, MeaningsTable, HERD external_resources) |
| BBQS program | NIH BRAIN Initiative BBQS program description / RFA; brain-bbqs.org | — |
| BBQS guideline | BBQS Data Standards Working Group. Guidelines for BBQS Data Standards (living document, maintained in github.com/brain-bbqs/bbqs-standards; Methods uses the version of 2026-12-07, commit b8b4c76; cite a versioned release, e.g., Zenodo, once available) | — (TODO-A5) |
| Datta 2019 | Datta SR, Anderson DJ, Branson K, Perona P, Leifer A. Computational neuroethology: a call to action. *Neuron* 104, 11–24 (2019). | ✓ |
| Pereira 2020 | Pereira TD, Shaevitz JW, Murthy M. Quantifying behavior to understand the brain. *Nat Neurosci* 23, 1537–1549 (2020). | ✓ |
| Mathis 2018 | Mathis A et al. DeepLabCut: markerless pose estimation of user-defined body parts with deep learning. *Nat Neurosci* 21, 1281–1289 (2018). | ✓ |
| Pereira 2022 | Pereira TD et al. SLEAP: a deep learning system for multi-animal pose tracking. *Nat Methods* 19, 486–495 (2022). | ✓ |

## Use cases (added 2026-12-10)

| Key | Reference | Status |
|---|---|---|
| Gao 2026 | Gao M, Barrett JM, Fischer R, McCrimmon DR, Wesson DW, Ma M, Shepherd GMG. Dexterous single sniffs for ethological active olfaction. *Sci Adv*. 2026;12(27):eaed3610. doi:10.1126/sciadv.aed3610. Data: EMBER dataset 000463 ("Mouse food sniff"), https://dandi.emberarchive.org/dandiset/000463 | ✓ article (checked 2026-12-18 against PubMed, PMID 42397911); ? dataset (no DOI yet; publication of the dataset is planned before this paper is submitted, add the DOI then) |
| Leonardis 2026 | Leonardis EJ, Oline SN, Tang I, Park J, Mimica B, Maree L, Afshar S, Timmermans O, Jiang J, Whitmire E, Zhu A, Wines T, Tye KM, Murthy M, Falkner AL, Pereira TD. LUC3D: Multi-animal 3D pose tracking in the browser. *bioRxiv* (posted 2026-11-18). doi:10.64898/2026.11.17.767188 | ✓ (checked 2026-12-10 against the bioRxiv record; preprint, update if published) |
| MouseDyad-10M | Talmo Lab. MouseDyad-10M. Hugging Face dataset, https://huggingface.co/datasets/talmolab/mouse-dyad-10M (dataset card read 2026-12-10); EMBER dataset 000643 (embargoed, release expected shortly). | ? (no DOI found on the dataset card; cite the EMBER DOI once the dataset is published) |
| SLAP-2M | Talmo Lab. SLAP-2M. Hugging Face dataset, https://huggingface.co/datasets/talmolab/slap-2m; EMBER dataset 000642 (embargoed, release expected shortly). | ? (no DOI found; cite the EMBER DOI once the dataset is published) |
| Ferret hyperscanning | Zhang lab. Ferret hyperscanning (wireless electrophysiology in ferret dyads with five-camera video). EMBER dataset 000547 (embargoed, not expected to be public soon; NIH R34DA061924). | — (no citable record yet; needs the lab's agreement to be described before release) |
| NWB Inspector | NeurodataWithoutBorders/nwbinspector (software; NWB Best Practices). Zenodo. Release v0.4.34 (2024-04-11): https://zenodo.org/records/10957888, doi:10.5281/zenodo.10957888. RRID:SCR_025465 | ? (the DOI is formed from the Zenodo record of v0.4.34 and was not resolved; choose the version to cite or the all-versions DOI, and add the authors) |
| ndx-pose | ndx-pose: NWB extension for pose estimation data. https://github.com/rly/ndx-pose (cite a versioned release) | ? (authors, version; also needed for C18) |
| BEP047 | BIDS Extension Proposal 047: video and audio recordings of behaving subjects. bids-specification pull request #2231 (not yet in a released BIDS version, see C17) | ? (cite the released specification once available) |
| ndx-multisubjects | ndx-multisubjects: NWB extension for several subjects in one file. https://github.com/nehatk17/ndx-multisubjects (submitted to the NWB extension catalog, nwb-extensions/staged-extensions pull request #54) | ? (authors, status; see C37) |

## Context (from the poster's further reading)

| Key | Reference | Status |
|---|---|---|
| Eke 2022 | Eke DO et al. International data governance for neuroscience. *Neuron* 110, 600–612 (2022). | ✓ (from poster) |
| Martone 2024 | Martone ME. The past, present and future of neuroscience data sharing: a perspective on the state of practices and infrastructure for FAIR. *Front Neuroinform* 17, 1276407 (2024). | ✓ (from poster) |
| BRAIN KB | BRAIN Knowledgebase community paper (in preparation; cite when public). **Do not cite the roundtable summary — marked "not for further distribution".** | — |
