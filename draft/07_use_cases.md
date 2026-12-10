# Use cases: the standards in practice

*(new section for issue #18; target ~1,100 words; placed between Sections 7 and 8, section number to be assigned)*

To show how the recommendations hold up on real data, we follow BBQS datasets that are being prepared for publication on EMBER, a series of three from animals and one from humans.
For each we describe what the current standards already carry well, where they fall short, and what we suggest in the interim.

## Animal use case: from two mice to two brains

We follow three datasets of increasing experimental complexity.
The first introduces the problem with two animals, the second adds animals and cameras, and the third adds neural recordings.

**Two mice, five cameras.**
MouseDyad-10M is a collection of proofread, multi-camera, triangulated 3D pose of freely interacting mice, released with the LUC3D tool for multi-animal 3D labeling and tracking [REF: Leonardis 2026].
It holds 55 sessions of about 20 minutes, in each of which a male and a female mouse are filmed by five hardware-synchronized cameras at 150 frames per second and tracked with a 15-node skeleton, which gives about 10 million frames per camera and 20 million 3D poses [REF: MouseDyad-10M] [TODO-C39].
Much of this already has a place in the standards.
The *pose* content maps onto existing mechanisms.
A skeleton with named nodes and edges, the manually labeled frames used for training, and the estimates produced at inference with a confidence per keypoint all have a defined representation in ndx-pose for NWB, to which pose tools such as SLEAP and DeepLabCut can export (R3) [REF: ndx-pose; Pereira 2022; Mathis 2018] [TODO-C40].
The link from each keypoint to the skeleton, the source video, and the model is therefore preserved rather than left to file names.
*Time alignment* across cameras is also well served.
Each camera is one video file in a standard container, identified by its own recording label and carrying a start time on the session clock, as the BIDS proposal for behavioral video and audio (BEP047) requires, and in NWB every camera and every pose series refers to the same session timeline (R4) [REF: BEP047].
With hardware-triggered cameras, a frame index then identifies the same instant in every view, which is what triangulation to 3D depends on.
The EMBER deposit of this collection (dataset 000643, to be released shortly) is among the first uses of BEP047 on real data.

The difficulty is the second mouse.
Data that belong to one animal are unproblematic, because an NWB file or a BIDS subject folder describes one subject and each animal's pose can be stored on its own.
A session with two mice has no such home, since the videos show both animals and belong to neither.
In the interim, the EMBER deposit names the *pair* as the subject, using the identifiers of its two members, and lists the individual animals in a separate table that the standard does not define [TODO-C41].
Metadata that are defined per subject, such as sex, age, and genotype, then have no single value.

**Up to four mice, eight cameras.**
SLAP-2M, from the same release (EMBER dataset 000642), extends the design to one to four mice in an arena with graded environmental enrichment, filmed by eight cameras in 74 sessions [REF: SLAP-2M] [TODO-C39].
The two extensions fare very differently.
More cameras cost nothing, because each additional view is one more video with its own recording label on the same clock.
More animals strain the interim solution.
The subject is now a cohort whose composition varies from session to session, the number of possible pairs grows from one to six, and keeping the identity of each animal across cameras and sessions becomes harder to do and has no defined place to be recorded.

**Two animals, two neural recordings.**
The third dataset, a hyperscanning study in ferrets (EMBER dataset 000547, under embargo), records wireless extracellular electrophysiology from both animals of a freely interacting pair while five cameras film them [REF: Ferret hyperscanning] [TODO-C39].
The *neural data streams* are again well served.
Each animal's recording is stored in that animal's own NWB file with its devices, electrodes, and brain regions, the cameras are triggered together and the trigger is recorded by the electrophysiology system, so that video frames can be placed on the neural timeline, and the files follow the DANDI layout with one folder per animal (R1, R4) [TODO-C40].
The change of species changes nothing in the structure, only the taxonomy term (R6).
The shared recording is once more the weak point.
The videos of a session belong to both animals, so they are stored once, beside one animal's file, and referenced from the other, and the fact that two files are the two halves of one session, on one clock, is carried by matching session identifiers and a free-text description [TODO-C41].
For hyperscanning that relation is the object of study.

**Where the gaps are.**
Across the three datasets, whatever belongs to a single subject is well supported, and the gaps all come from having more than one subject in a recording.
Beyond the missing home for the shared recording itself, two further gaps follow.
*Joint interactions*, behaviors that exist only between animals such as approach, chasing, or mounting, cannot be annotated as such, because the interval and event tables of the standards carry a label and a time but no defined reference to the subjects that take part or to the role of each.
*Attribution* of actions to individuals is equally informal.
Which pose track is which animal is recorded in track names and in the order of an array, identity can differ between the 2D tracks of each camera and the 3D result, and occasional identity swaps survive proofreading, so the statement that a given animal performed a given action rests on conventions outside the standard.
These are the social behaviors that most BBQS projects study and that have no representation yet (Section 8).

**Interim guidance.**
Until the standards support several subjects in one recording, which is under development for NWB and planned for BIDS [REF: ndx-multisubjects] [TODO-C37], we suggest five conventions.
Keep data that belong to one animal in that animal's own file or folder, where the existing mechanisms apply unchanged.
Give every animal a persistent identifier, list all animals in one described table (R7), and state for each pose track which animal it is.
Name shared recordings after the group in a documented and reproducible way, for example the sorted identifiers of its members.
Where a session is split into one file per animal, use the same session identifier and the same clock in every file and name the partners in each.
Annotate interactions in a table with explicit columns for the participating animals and their roles, with labels defined in machine-readable form (R6), so that the annotations can be converted once a standard representation exists.

## Human use case

*To be added: the human dataset has not been selected yet (issue #18)* [TODO-C42].
