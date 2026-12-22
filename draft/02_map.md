# 2. A map of the data standards ecosystem

*(~1,450 words; Fig. 1, Table 1)*

We group the technologies that make up the neuroscience data standards ecosystem into six layers (Table 1).
Each layer is defined by the **problem it solves** and a typical **use case**, rather than by a particular technology.
To illustrate the layers, we use online video sharing as an analogy (Fig. 1).
Publishing a video on a platform such as YouTube also involves several independently developed technologies.
A codec compresses the images, a container file packages video and sound together, a playlist organizes related videos, categories and tags describe the content, and the upload form specifies which information must accompany each video.
Sharing neuroscience data relies on an analogous combination of technologies.

**Data formats** solve the problem of mapping data to storage.
Formats such as HDF5, Zarr, TIFF, NIfTI, JSON, YAML, CSV/TSV, and MP4 define how generic data structures such as arrays, tables, key–value pairs, images, and video are encoded as bytes.
They are usually domain-agnostic and used across all of science.
A typical use is to serialize generic data structures.
The video counterpart is the codec, such as H.264 or AV1, which defines how pixels are encoded as bytes and is supported across platforms.

**File organization standards** solve the problem of organizing data and metadata *within* a file, using the primitives a data format offers, such as arrays, tables, and dictionaries, and the links between them.
An NWB file, for example, holds the neural recordings, behavioral measurements, stimuli, trials and events, and metadata of one session, all aligned on a common timeline.
OME-TIFF and OME-Zarr (bioimaging), NIX, odML, openMINDS, DICOM, and EDF are further examples.
A typical use is to organize the data from one session or modality.
We use "file" in the broad sense of a self-contained data object, because some of these standards can be stored either as a single file or as a directory.
NWB, for example, can be stored as a single HDF5 file or as a Zarr directory, and the choice between the two is made at the data format layer, not by the file organization standard.
The video counterpart is a container such as MP4, which holds video, audio, subtitle, and chapter tracks on a shared timeline so that they stay in sync, regardless of the codec used to compress the video.

**Dataset organization standards** solve the problem of organizing collections of files from whole experiments.
Where file organization standards define what goes inside each file, dataset organization standards arrange the files in folders.
They define folder hierarchies and file names that encode the experimental design, specify which file organization standards and formats are allowed, and define the dataset-level metadata that must accompany the files, often in sidecar JSON and TSV files.
BIDS is the most widely used example in neuroscience.
Its file names, such as `sub-01_ses-02_task-rest`, encode the subject, session, and task.
Psych-DS adapts the approach to psychological data.
Archives and research groups define lightweight, BIDS-inspired layouts, such as the DANDI layout, the SPARC Dataset Structure, and NeuroBlueprint from the Neuroinformatics Unit at the Sainsbury Wellcome Centre [REF: NeuroBlueprint].
A typical use is to organize the data from a full experiment.
BIDS can also organize all the data of a study that consists of several experiments.
A single BIDS dataset can hold several experiments, for example as different tasks, sessions, or modalities.
Since version 1.10.1, a BIDS study dataset keeps these data together with the source data in their original formats and with derived data, such as analysis results [REF: BIDS v1.10.1].
A study dataset is built around a single such BIDS dataset, however, so it does not organize experiments that are kept as separate datasets, for example in different standards or archives.
The video counterpart is a playlist or series, which groups related videos and names them, for example "season 1, episode 2", so that viewers know where each one belongs.

**Ontologies and terminologies** solve the problem of defining what terms mean.
Terminologies define the set of valid terms for a metadata field, for example species names from the NCBI Taxonomy or brain regions from an atlas.
Ontologies additionally encode definitions and the relationships between concepts, so that software can reason about them, for example that the hippocampus is part of the forebrain in Uberon.
Terminologies are often selected from ontologies.
Annotation frameworks such as the Hierarchical Event Descriptors (HED) also belong here, because they define a vocabulary and grammar for annotating events.
Although ontologies and terminologies are distinct concepts, we group them in one layer because both serve the same purpose in data sharing, which is to give metadata values a shared, well-defined meaning [TODO-C4].
A typical use is to annotate data so that the meaning of each term is defined.
Continuing with our analogy, on a video-sharing platform, a fixed list of categories corresponds to a terminology and a hierarchy of categories, in which "tennis" is a kind of "sport", corresponds to an ontology, in contrast to free-form hashtags that anyone can invent.

**Data archives** solve the problem of publishing, sharing, and discovering data.
Neuroscience archives such as DANDI, OpenNeuro, EMBER, NEMAR, BossDB, the Brain Image Library, and the NIMH Data Archive store datasets and usually require them to follow specific standards and to include rich metadata, which they then expose for search [REF: Subash 2023; archive papers].
A typical use is to publish a series of datasets on a topic.
The video platform (e.g., YouTube) plays the analogous role, storing videos, indexing them for search, and accepting only certain file types with certain accompanying information.

**Schema languages** solve the problem of describing the structure and rules of data formally.
Languages such as JSON Schema, XML Schema, RDF/OWL, LinkML, and the HDMF specification language specify which elements exist, which are required, and which values each may take, in a form that software can check.
They allow standards to be documented, validated, and processed by software.
NWB is defined in the HDMF language, Psych-DS in LinkML, and BIDS in a custom YAML-based schema.
A typical use is to formally define file organization standards, dataset organization standards, and ontologies.
The video counterpart is the specification behind a platform's upload form, which determines which fields exist, which are required, and which values each may take.

The analogy also shows why these distinctions matter.
The video ecosystem works because of a clear separation of concerns.
Nobody expects YouTube to invent a video codec, or H.264 to decide which playlist a video belongs in.
Each layer does one job well and integrates with the layers around it through shared conventions, which is why a video recorded on any phone can be played on any platform.
In neuroscience, many technologies were developed independently within individual subdomains, such as neurophysiology, neuroimaging, and microscopy, to meet the immediate needs of each community.
As a result, a single technology often takes on the roles of several layers, and similar problems are solved separately in different communities.
We argue that separating concerns across layers must be combined with deliberate integration in two directions.
Integration across layers connects the technologies that together make a dataset FAIR (Section 3).
Integration across communities allows multimodal data and datasets from different subdomains to be combined, as multimodal programs such as BBQS require.

## Boundaries are fuzzy, and that is useful

No categorization is perfect, and many technologies span layers.
For example DICOM defines both how medical imaging data and metadata are organized (a file organization standard) and its own binary encoding (a data format), much as an animated GIF is both a container and an encoding.
BIDS is primarily a dataset organization standard, but it also specifies the contents of many sidecar files.
NWB and OME build on existing formats (HDF5, Zarr, TIFF) rather than defining their own, while the NWB ecosystem also provides a dataset-level layout through DANDI.
The layer a technology belongs to can also depend on the point of view.
In the analogy, MP4 is the container, but for a neuroscientist a behavioral video stored as MP4 is simply data in a generic media format, which a file organization standard such as NWB references and places on the experiment's timeline.

Rather than placing each technology in exactly one box, the map helps readers identify which *problem* each part of a technology addresses.
For researchers, this clarifies what a technology does and does not provide.
A researcher who adopts DICOM, for example, obtains both an encoding of the bytes on disk (DICOM as a format) and a set of required metadata fields (DICOM as a file organization standard), but may still need a dataset organization standard and shared terminologies to publish a complete study.
Knowing which layers a technology covers makes it easier to compare it with alternatives and to see what else is needed.
For developers of standards and tools, the map makes boundary crossings visible.
When a file organization standard begins to define its own folder layout, or a dataset organization standard begins to define the internal structure of binary files, the technology is crossing a layer boundary.
This can be the right choice, but it is best made deliberately and weighed against integrating an existing technology from the other layer, in the same way that a video platform usually adopts existing codecs rather than designing their own.
For funders and program managers, the same view shows where investment in bridges between existing technologies can complement the development of new ones.

## What the map leaves out

Some standards that data sharing relies on are not drawn as layers, because they do not solve one of the six problems or because they apply across several layers.
FAIRsharing, a registry of standards, likewise lists reporting guidelines and identifier schemas as types separate from models, formats, and terminologies [REF: Sansone 2019].
Reporting guidelines, such as COBIDAS for MRI studies and ARRIVE for animal research, list what a study should report [REF: Nichols 2017 (COBIDAS); ARRIVE 2020]; the layers define where and in which form it is recorded.
Common data elements, which define a minimal set of metadata shared across datasets, can act as bridges between datasets (Section 8).
Archives usually assign persistent identifiers, such as DOIs, to datasets and provide the interfaces through which software retrieves data (level 5 in Table 2); identifiers for people (ORCID iDs) and for research resources (RRIDs [REF: Bandrowski 2016]) come from registries of their own.

The map also does not show how a dataset changes or was derived from other data (versioning and provenance; Section 9), nor who may reuse it and on which terms (licences and data-use terms).
Depending on the technology, licences and provenance are recorded for a file, a dataset, or an archive record (indicators R1.1 and R1.2 in Suppl. Table S1).
Machine-readable standards exist for this information, such as W3C PROV [REF: W3C PROV 2013], SPDX identifiers for licences [REF: SPDX], and the Data Use Ontology [REF: Lawson 2021], and technologies on any layer can adopt them [TODO-C43].
Standards and interfaces for computational models and simulations, such as NeuroML, SONATA, and PyNN, are outside our scope.

## Stakeholders shape standards

Standards also differ in who drives them.
NWB [REF: Rübel 2022] and BIDS [REF: Gorgolewski 2016] grew out of research communities and are largely publicly funded; DICOM [REF: Bidgood 1997] is driven by industry and clinical vendors; others are tied to a specific archive or consortium [TODO-C5].
Whatever their origin, standards succeed by serving the use cases of their stakeholders.
Together, these use cases span the whole data lifecycle, from acquisition to analysis, sharing, and reuse, and the ecosystem as a whole must support all of these phases.
A single standard can focus on some of them, provided it integrates with the technologies that support the others.
Video codecs succeeded because camera makers, software developers, and platforms all adopted them, so that a video moves from recording to editing to publishing without conversion.
In neuroscience, research-driven standards likewise benefit from support by acquisition-system vendors, and vendor-driven standards from integration with the tools researchers use for analysis and sharing.
Being explicit about which problem a standard solves and for whom gives it scope and helps set its future direction.
