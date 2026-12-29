# Mouse inferior olive patch-clamp recordings

This draft is being assembled in batches. It includes exploratory recordings and unsuccessful patch attempts. Inclusion does not imply suitability for analysis.

## Finding the anatomical subdivision

The [anatomical subdivision index](Anatomical_location_subdivisions_index.pdf) at the Dandiset root explains the codes in `IO_recordings_metadata.csv`. Page 1 gives the key and page 2 shows the anatomical reference figure.

For example, `IOM / POC_PVO-u` identifies the medial accessory olive under the classical scheme. In the Altman and Bayer scheme, the assignment to the posteroventral olive within the posterior olivary complex is uncertain. The slash separates the two classifications of the same site, an underscore introduces a finer subdivision, and `-u` marks an uncertain assignment.

Open IO_recordings_metadata.csv and match the neuron identifier to the name column. For a paired recording, look up each cell separately. For example, session 20220413D1D2 has rows 20220413D1 and 20220413D2.

The anatomical_location column gives the brain region. Most rows explicitly labeled inferior_olive also have a more detailed anatomical assignment in location_subdivision_details. The original subdivision labels are preserved. A blank field means no subdivision was recorded in the table. See the recording outside the inferior olive described below for the A2 exception on November 6, 2019.

## Finding a recording

Each experiment date (YYYYMMDD) identifies one mouse. Sessions from the same day share a subject, even across slices. A session can contain two neurons. Match session and cell identifiers to IO_recordings_metadata.csv and the date to IO_experimentDays_metadata.csv. The experimenter confirmed inferior olive targeting for included recordings with blank anatomical locations. An age interval of six weeks to one year represents the experimenter's estimate when age was unrecorded. U indicates unknown sex.

Original ABF and TXT file contents are preserved. Some TXT filenames use a hyphen in place of a semicolon between hours and minutes. NWB comments retain source names. Recording-day photographs show slices and patch locations. Look in the session directory and the subject's images directory. A slice photograph may show multiple sites. Confocal z-stacks are outside this collection.

## Interpreting the signals

For Smith lab ABFs, NWB timing uses the acquisition rate of each file and interprets local times in Asia/Jerusalem. For immediate-start protocols, consecutive sweep durations approximate sweep starts from the first offset. Small gaps can be missing. Avoid inferring uninterrupted acquisition across sweeps or protocol changes. Auxiliary inputs such as IN4 are monitors and alone do not establish stimulus delivery.

For Yarom lab TXT files, conversion follows SingleNeuron.files_reader_txt. Voltage is in mV and current is in pA for Dumper or nA for TrigIn in the source. NWB represents the two identified recording signals. Midnight is a date placeholder. Dumper filenames give local time to the minute. TrigIn sweeps each start at relative time zero. Do not infer elapsed time between these sweeps or files.

## Reading notes

Where available, rawdata_readingnotes JSON files document analysis decisions for individual cells. A recording can begin before break-in or extend beyond deterioration of the seal or cell. Review these notes before selecting analysis intervals.

- nonrecordingblocks identifies files excluded for that cell.
- In nonrecordingchannels, nonrecordingchannel identifies the input to omit for that cell. Channel groups 1 and 2 refer to the first and second voltage/current pairs. In paired recordings the other input can belong to a second neuron. Read both cells' notes and the NWB electrode descriptions before selecting channels. Failed inputs are omitted from NWB where identified.
- In nonrecordingtimeslices, t_start and t_end delimit retained analysis times in seconds for the first segment. segment_idx identifies zero-based segments to exclude. These analysis windows do not trim the stored traces.
- chemicalsapplied_blocks records application annotations. getdepolarizingevents_settings contains analysis parameters.

## Solutions

Use acsf# in IO_acsf_types.csv and batch_no in IO_intras.csv to look up numeric references in the experiment-day table. Concentrations are in mM unless specified otherwise. Some entries have no recorded recipe, including batch 14 and the text reference to Vitaly's solution with biotin. Blank entries are preserved. Day-level chemical notes do not establish exposure in each sweep.

## Lower age bounds and recording photographs

An age such as P18M/ in NWB gives a lower bound with no recorded upper limit. The original >18 (older than 18 months) is preserved in IO_experimentDays_metadata.csv and the strict wording in the subject description. These ages take precedence over the estimate for unknown ages.

The patch-location images for sessions 20210105A through 20210105E retain the filename prefix 20210501. The source folder and file modification dates indicate January 5, 2021. Each image is linked by its cell letter.

## Recording outside the inferior olive

Session 20191106A1A2 includes a simultaneous recording from two locations. A1 was in the inferior olive. A2 was outside the inferior olive and retains the source label medial_lemniscus-u. Exclude A2 when selecting inferior olive neurons. Both reading notes exclude ggapFree_0000.abf from the NWB signals. The unmodified ABF accompanies the session.

## Interpreting recordings with two amplifier inputs

For sessions such as 20220413D1D2, the final digit of each cell identifier corresponds to amplifier 1 or 2. Use electrode cell IDs and acquisition comments to identify the source of each trace. IN 4 is a shared auxiliary monitor. A session may include stretches with only one input. Two signals in the same sweep do not establish simultaneous viable whole-cell access or electrical coupling.

Brief recordings, early cell death and uncertain break-in are retained where documented. Check the NWB notes, elphysrecording_notes in the recording table and any available per-cell JSON before selecting data. Some quality observations come from handwritten experiment-day records. Absence of a quality note does not establish a successful patch.

## Unsuccessful second patches

When only one neuron was successfully recorded, the NWB session can be named for that neuron. Original ABFs preserve both amplifier inputs where acquired. The recording table preserves the source rows for unsuccessful attempts, so counting table rows can overestimate the number of recorded neurons. For example, session 20190408C1 includes the later IV recordings from the nested folder 20190408C.

## Calibration and recording mode

Search NWB session notes and acquisition comments for ?Calibration uncertain?. In the flagged ABFs, a primary input labeled Im has units of mV. The NWB series type follows the recorded units and mode. The original samples, source channel name and nominal ABF conversion are preserved. The experimenter reported occasional pClamp labeling and amplifier telegraph problems. Treat the affected signals as qualitative unless the gains, offsets and conversion factors can be independently verified. A stimulus monitor does not establish stimulus delivery.

For sessions with individual reading notes, an unpaired flag can indicate that two cells were recorded at different times. Shared acquisition timestamps alone do not show that both cells were viable simultaneously. Consult the cell-specific notes before studying coupling.

## Date labels and acquisition timestamps

Use the original subject and cell identifiers to join the metadata tables to NWB files. The dates embedded in those identifiers can differ from the acquisition timestamps. NWB session start times retain the ABF clock.

| Original subject ID | ABF date | Interpretation |
| --- | --- | --- |
| 20210123 | 2021-01-26 | The day sheet uses January 23. Photo modification dates agree with the ABFs. The calendar date is uncertain. |
| 20210124 | 2021-01-27 | The day sheet uses January 24. Photo modification dates agree with the ABFs. The calendar date is uncertain. |
| 20220722 | 2022-07-20 | The handwritten record documents the file naming error. |
| 20220723 | 2022-07-21 | The handwritten record documents the file naming error. |

Each row represents a single mouse. These discrepancies do not indicate additional subjects.

## March 2020 recordings on the nRiM rig

One Igor Pro packed experiment (PXP) normally corresponds to one recording session. The PXP preserves the original SutterPatch experiment. Match its cell identifier to the recording table. The raw files include unsuccessful attempts. For example, 20200310D was described by the experimenter as a possible astrocyte. Do not assume all recorded cells are neurons.

NWB acquisitions use the original SutterPatch wave names. S1 is voltage in volts, S2 is current in amperes, and S3, when present in the converted runs, is an auxiliary signal in volts. The sample interval comes from each wave. For spontaneous activity, consecutive columns are joined in acquisition order. Other protocols use separate sweeps with the recorded SweepStartTimes offsets. The earliest Igor wave creation time for each run supplies an approximate common clock for its channels, interpreted in Japan local time. Do not infer precise intervals across runs from these whole-second timestamps.

- 20200306A retains runs 1 and 2 in NWB. The reading notes exclude runs 3 through 28. All runs remain in the PXP.
- 20200307B contains no recorded SutterPatch signal waves. Only the original PXP is included.
- 20200310G has 50 standalone IBW exports matching the packed waves by name, samples, dimensions, units, timing and notes. These waves are archived once in the PXP. References ending in .ibw in the JSON refer to the corresponding packed runs.
- 20200312A is incomplete. The available PXP and NWB cover only the three runs after a software crash. The earlier recording and the restart belong to the same neuron. Run numbers in this file restart at 1.
