# Mouse inferior olive patch-clamp recordings

This draft is being assembled in batches. It includes exploratory recordings and unsuccessful patch attempts. Inclusion does not imply suitability for analysis.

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
