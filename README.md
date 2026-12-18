# Patch-clamp electrophysiology of mouse olfactory bulb mitral cells

These preliminary slice experiments explored mitral cell responses to oxytocin and included vasopressin bath application and experiments with an oxytocin receptor blocker. The archive includes exploratory recordings, unsuccessful attempts and recordings with artifacts. Inclusion does not imply that a trace passed a quality threshold.

## Finding a recording

- The 752 original pClamp ABF files are the primary records. The 31 NWB files provide a derived view of the recorded signals. For example, in `sub-20180904`, the file `sub-20180904_ses-20180904A_ephys.nwb` corresponds to ABFs in `ses-20180904A/`. Use the session and filename together because ABF names repeat across cells.
- A different mouse was used on each of the nine experiment days, giving nine independent animals. Each mouse is identified by its recording date (YYYYMMDD) because individual mouse IDs were unavailable. Age ranges are project estimates where precise ages were unavailable. The source tables retain the original labels.
- July 24 and 25 each have one NWB file covering several cells. Use `olfactory_bulb_july_recordings.csv` to identify the seven neuron folders and file-level bath labels. An unlabeled file has unknown exposure. For neuron 20180725D, channel 2 recorded the neuron throughout files 18725041–18725053. The failed channel 1 patch in 18725041 is preserved in the ABF only.
- The September 2 B and C folders contain cell-attached recordings. The NWB session names omit the underscore before "cellAttached".

Consult the handwritten notes for recording configuration, break-in, cell quality, artifacts and solution changes.

## Signals and interventions

NWB acquisition names contain the ABF stem, zero-based segment number and input name. Vm is the primary voltage signal, Im the recorded current monitor, and IN 4 an auxiliary signal associated with puff protocols. Do not assume a pulse on IN 4 proves drug delivery. Apply the stored conversion and offset to obtain physical units. Protocol settings varied between recordings. Consult each ABF for its acquisition and stimulus settings.

Use `olfactory_bulb_experimentDays_metadata.csv` for day-level conditions and the ACSF and intracellular solution tables for recipes. See `olfactory_bulb_solution_units.txt` for units and join keys. August 26 has no day-table entry. Bath conditions could change within a session. A documented solution switch does not establish when the drug reached a cell. The microscopy images provide qualitative context. A reported pixel size of zero indicates no usable spatial calibration.

## Timing and data quality

File times use the ABF header clock interpreted as local time in Jerusalem. Each NWB series uses its source file's nominal sampling rate (20 or 50 kHz). The acquisition setting requested immediate starts for successive sweeps. In 509 multi-sweep episodic ABFs, NWB retains the first sweep offset and places subsequent sweeps back to back using the preceding sample count and sampling rate. This is an approximation. Small gaps sometimes occurred and are not reconstructed. Do not rely on exact elapsed time across sweeps or files for event alignment. Continuous recordings retain the original reader's segment offsets.

The following exceptions retain their earlier NWB timing and header-based channel assignments. Check the raw data before quantitative use. No alternative rates or channel layouts have been imposed.

| Recording group | ABF | Reason for caution |
|---|---|---|
| 20180805B | 18805001.abf | Uncertain interval between two continuous segments |
| 20180828C | 18828013.abf | Possible sampling-rate discrepancy |
| 20180828C | 18828017.abf | Unusual sample pattern and external tags |
| 20180829A | 18829007.abf | Unusual sample pattern and apparent timing overlap |
| 20180902B cell-attached | 18902006.abf | Possible channel interleaving discrepancy |
| 20180904A | 18904008.abf | Possible sampling-rate discrepancy and apparent timing overlap |

Some file spans still overlap.

The original ABF files have been preserved without any changes or edits since acquisition.
