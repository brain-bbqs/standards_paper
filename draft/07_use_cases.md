# Use cases: the standards in practice

*(new section for issue #18; target ~1,700 words; placed between Sections 7 and 8, section number to be assigned)*

To show how the recommendations hold up on real data, we follow BBQS datasets that are published or being prepared for publication on EMBER.
We start with a single-subject dataset for which the existing standards work as intended, then proceed to discuss privacy challenges involving data from human participants, and end with a series of multi-animal experiments with several synchronized data streams in each recording.
For each we describe what the current standards already carry well, where they fall short, and what we suggest in the interim.

## One subject: the standards working as intended

We begin with a dataset for which the existing standards suffice.
This study of how mice sniff food while feeding recorded freely foraging animals one at a time.
Behavior was captured with a high-speed camera capturing a side view of the subject and a thermistor implanted in the nasal cavity to measure breathing.
Selective optogenetic manipulation of the olfactory bulb and motor cortex was performed simultaneously.
Readers are encouraged to find the full details in the primary manuscript [REF: Gao 2026].
Hands, nose, and nares were tracked in the videos with DeepLabCut.
The data are available on EMBER as NWB files (dataset 000463) [TODO-C43].

Every data stream in this experiment has a defined place in the NWB Schema.
*One subject* per session matches the unit that an NWB file describes, so the species, sex, age, and genotype of the animal are stated once and apply to everything in the file.
The *video* is its own series, and the *pose* estimated from it is stored with its skeleton and a confidence per keypoint and linked to the video it came from (R3).
The *thermistor* signal is a time series with its unit and sampling rate, which needs no extension as a generic analog signal, well-annotated by its name and description.
*Optogenetic stimulation* has dedicated types for the light stimulus and for the site and wavelength at which it is delivered.
All timestamps in each file are easily aligned to the session start time, as the NWB Inspector best practice states [REF: NWB Inspector].
Specifically, the exposure signal of the camera was digitized by the same acquisition system as the thermistor, so each video frame has a time on the clock of the breathing signal, and all streams share the one timeline of the file (R4).
Finally, the standard keeps *acquisition and processing* apart.
The signals as acquired, such as the thermistor voltage, the camera exposure and trigger pulses, and the videos, are distinguished from results derived from them, such as the pose, so a reader can tell what was measured from what was computed and can recompute the latter with a newer model.

Nothing in this dataset had to be invented or placed by convention.
The remaining use cases start from this baseline and add what it lacks.

## Human use case

*To be added, on the privacy challenges of data from human participants: the human dataset has not been selected yet (issue #18)* [TODO-C42].

## Several subjects: from two mice to two brains

We then follow three animal datasets of increasing experimental complexity, each with more than one subject in a recording.
The first introduces the problem with two animals, the second adds animals and cameras, and the third adds neural recordings.

**Two mice, five cameras.**
MouseDyad-10M is a collection of proofread, multi-camera, triangulated 3D pose of freely interacting mice, released with the LUC3D tool for multi-animal 3D labeling and tracking [REF: Leonardis 2026].
It holds 55 sessions of about 20 minutes, in each of which a male and a female mouse are filmed by five hardware-synchronized cameras at 150 frames per second and tracked with a 15-node skeleton, which gives about 10 million frames per camera and 20 million 3D poses [REF: MouseDyad-10M] [TODO-C39].
As in the single-subject case, much of this already has a place in the standards.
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

**Issues met in practice.**
In all three conversions, whatever belongs to a single animal found its place without difficulty, and each issue arose where a recording holds more than one.
*Naming the subject.*
In MouseDyad-10M each pair became one subject, labeled with the identifiers of both animals.
Nine animals recombine into many pairs, so the sessions of one animal are spread over several subject folders and can only be collected by parsing the labels.
In SLAP-2M the animals were not identified individually across sessions, and the subject is a cohort labeled by the number of mice of each coat color.
*Describing the subject.*
The participants table has one row per pair or cohort.
A mixed pair has no single sex, which is entered as unknown, and the age, strain, and genotype of each animal moved to an additional table of individual animals that tools written for the standard do not read.
*Telling the animals apart.*
The 3D pose files name each track after the animal, but the 2D files of each camera only number their tracks, so which track is which animal had to be confirmed with the laboratory, and a small fraction of frames keep identity swaps after proofreading.
*Placing shared files.*
In the ferret dataset the videos of a session are stored once, beside one animal's file, and referenced from the other by a relative path.
Whoever downloads only the second animal's folder obtains references that do not resolve, and anything that describes the session as a whole, such as intervals of experimenter intervention, has to be written into both files.
*Annotating interactions.*
None of the three deposits contains annotations of social interactions yet.
When they are added, a bout of approach, chasing, or mounting will have to name two animals and the role of each, and in the layout with one file per animal there is no evident file in which to write it.
The general question of how the standards should represent several subjects is taken up in Section 8.

**Interim guidance.**
From these conversions we suggest five conventions for comparable data.
Keep data that belong to one animal in that animal's own file or folder, where the existing mechanisms apply unchanged.
Give every animal a persistent identifier, list all animals in one described table (R7), and state for each pose track which animal it is.
Name shared recordings after the group in a documented and reproducible way, for example the sorted identifiers of its members.
Where a session is split into one file per animal, use the same session identifier and the same clock in every file and name the partners in each.
Annotate interactions in a table with explicit columns for the participating animals and their roles, with labels defined in machine-readable form (R6).
