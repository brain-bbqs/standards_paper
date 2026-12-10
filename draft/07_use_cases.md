# Use cases: the standards in practice

*(new section for issue #18; target ~700 words; placed between Sections 7 and 8, section number to be assigned)*

To show how the recommendations hold up on real data, we follow BBQS datasets that are being prepared for publication on EMBER, one from animals and one from humans.
For each we describe what the current standards already carry well, where they fall short, and what we suggest in the interim.

## Animal use case: multi-camera 3D pose of interacting mice

MouseDyad-10M and SLAP-2M are two collections of proofread, multi-camera, triangulated 3D pose of freely interacting mice, released with the LUC3D tool for multi-animal 3D labeling and tracking [REF: Leonardis 2026].
MouseDyad-10M holds 55 sessions of about 20 minutes, in each of which a male and a female mouse are filmed by five hardware-synchronized cameras at 150 frames per second and tracked with a 15-node skeleton, which gives about 10 million frames per camera and 20 million 3D poses [REF: MouseDyad-10M].
SLAP-2M holds 74 sessions with one to four mice in an arena with graded environmental enrichment, filmed by eight cameras [REF: SLAP-2M] [TODO-C39].
Both are deposited on EMBER (datasets 000643 and 000642, under embargo at the time of writing) and are also distributed by the authors as Hugging Face datasets.

**What works.**
The *pose* content maps onto mechanisms that already exist.
A skeleton with named nodes and edges, the manually labeled frames used for training, and the estimates produced at inference with a confidence per keypoint all have a defined representation in ndx-pose for NWB, to which pose tools such as SLEAP and DeepLabCut can export (R3) [REF: ndx-pose; Pereira 2022; Mathis 2018] [TODO-C40].
The link from each keypoint to the skeleton, the source video, and the model is therefore preserved rather than left to file names.
*Time alignment* across cameras is also well served.
Each camera is one video file in a standard container, identified by its own recording label and carrying a start time on the session clock, as the BIDS proposal for behavioral video and audio (BEP047) requires, and in NWB every camera and every pose series refers to the same session timeline (R4) [REF: BEP047].
With hardware-triggered cameras, a frame index then identifies the same instant in every view, which is what triangulation to 3D depends on.
Finally, the route to *neural data* is open.
Neither collection includes neural recordings, but the timeline that aligns the cameras is the one on which NWB stores electrophysiology and optical physiology (Section 6), so a project that records both adds streams to the session and does not need a second synchronization scheme.

**Where the gaps are.**
The difficulties all come from having more than one subject in a recording.
Data that belong to one animal are unproblematic, because an NWB file or a BIDS subject folder describes one subject and each animal's pose can be stored on its own.
A session with two mice has no such home, since the videos show both animals and belong to neither.
In the interim, the EMBER deposits name each *group* as the subject, a pair of animal identifiers in MouseDyad-10M and a cohort in SLAP-2M, and list the individual animals in a separate table that the standard does not define [TODO-C41].
Metadata that are defined per subject, such as sex, age, and genotype, then have no single value for the group.
Two further gaps follow from the first.
*Joint interactions*, behaviors that exist only between animals such as approach, chasing, or mounting, cannot be annotated as such, because the interval and event tables of the standards carry a label and a time but no defined reference to the subjects that take part or to the role of each.
*Attribution* of actions to individuals is equally informal.
Which pose track is which animal is recorded in track names and in the order of an array, identity can differ between the 2D tracks of each camera and the 3D result, and occasional identity swaps survive proofreading, so the statement that a given animal performed a given action rests on conventions outside the standard.
These are the social behaviors that most BBQS projects study and that have no representation yet (Section 8).

**Interim guidance.**
Until the standards support several subjects in one recording, which is under development for NWB and planned for BIDS [REF: ndx-multisubjects] [TODO-C37], we suggest four conventions.
Keep data that belong to one animal in that animal's own file or folder, where the existing mechanisms apply unchanged.
Give every animal a persistent identifier, list all animals in one described table (R7), and state for each pose track which animal it is.
Name shared recordings after the group in a documented and reproducible way, for example the sorted identifiers of its members.
Annotate interactions in a table with explicit columns for the participating animals and their roles, with labels defined in machine-readable form (R6), so that the annotations can be converted once a standard representation exists.

## Human use case

*To be added: the human dataset has not been selected yet (issue #18)* [TODO-C42].
