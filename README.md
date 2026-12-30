# Differential Analysis Tab — User Guide
use the below link to download the pipeline

https://syncandshare.lrz.de/getlink/fi5RK3CeRrCUt7N5HMtgrV/BayLynx-LCMS-GUI.exe


This guide covers the **Differential Analysis** tab 

## What the tab provides

The tab can:

- Load normalized feature data.
- Run pairwise t-tests between sample conditions.
- Display a volcano plot.
- Filter and search the comparison-result table.
- Display a whisker plot for a selected feature.
- Import previously saved differential-test results.
- Optionally load normalized data for whisker plots and optional MS2/XIC views.

## 1. Prepare the normalized CSV

A normalized CSV can be exported from the **PCA** tab using **Save Positive Normalized...** or **Save Negative Normalized...**.

Alternatively, use a compatible CSV containing:

- `sample`
- `condition`
- `feature_id`
- `value`
- `annotation`
- `mz`
- `rt_seconds`
- `polarity`
- `normalization`
- `missing_value_method`
- `intensity_scale`

Do not combine positive and negative features in one differential-analysis import.

## 2. Load normalized data

1. Open the **Differential Analysis** tab.
2. Under **Normalized CSV**, select the normalized CSV file.
3. Alternatively, enter or browse to the **LC-MS output folder** and select the pipeline project directory.
4. Click **Load Normalized Data**.

The table does not calculate any test until normalized data has been loaded.

## 3. Run t-tests

1. Select a test from the **Test** box:
   - **Unpaired (Student)**
   - **Welch**
   - **Paired**
2. Click **Run All Pairwise Comparisons**.
3. Select one condition pair from the **Comparison** box.

All comparisons are calculated and displayed in the volcano plot and result table.

## 4. Interpret and filter the results

- The volcano plot shows effect size versus statistical significance.
- The result table contains feature ID, annotation, effect, p-value, and q-value.
- **Show annotated features only** is enabled by default.
- Use **Search annotation pattern** to search the annotation column. The pattern is case-insensitive and supports regular-expression patterns.

For example:

- `glucose` matches annotations containing “glucose”.
- `^caff` matches annotations beginning with “caff”.

## 5. View a selected feature

Click a volcano point or select a row in the result table.

The **Selected feature across all conditions** panel displays a whisker plot using sample values from the loaded normalized CSV.

The Y-axis is the normalized feature value. It may be linear or log2 scale depending on how the normalized CSV was created. Negative values can occur after log2 transformation or median centering; they do not represent negative raw detector measurements.

## 6. Import previously saved t-test results

Use **Import Saved Results...** to open a CSV previously created by **Save All Results...**.

Importing saved results:

- Restores all saved pairwise comparisons.
- Restores the selected comparison.
- Restores the result table.
- Restores the volcano plot.
- Restores the saved test method when all results use one recognized method.
- **Does not recalculate** the t-tests.
- **Does not require normalized data** for the table or volcano plot.

This is useful for reviewing or sharing a completed differential analysis without repeating the statistical calculation.

If normalized data is not already loaded, the import dialog asks whether to select a normalized CSV. This is optional for saved-result and volcano review.

## 7. Load normalized data separately from saved results

For whisker plots, follow these steps after importing results:

1. Enter or browse to the normalized CSV in **Normalized CSV**.
2. Click **Load Normalized Data**.
3. Select a feature from the result table or volcano plot.
4. View the whisker plot in **Selected feature across all conditions**.

The saved result CSV and normalized CSV serve separate purposes:

| File | Purpose |
|---|---|
| Saved differential-results CSV | T-test statistics, comparisons, annotations, effect sizes, p-values, and q-values |
| Normalized CSV | Raw per-sample feature values used for whisker plots |

## 8. Optional MS2 mirror and raw-file XIC

Keep **Show selected-feature MS2 mirror and raw-file XIC** unchecked unless these views are needed. It is off by default.

For this panel to work:

1. Select an **LC-MS output folder** or use **Use Current Pipeline Output**.
2. Load normalized data or import normalized data afterward.
3. Select an annotated or unannotated feature.

The panel can display:

- Experimental MS2 versus reference-mirror spectra.
- Raw-file extracted ion chromatograms.

## 9. Save outputs

Available save actions include:

- **Save Volcano...** — saves the volcano plot.
- **Save Whisker...** — saves the selected feature whisker plot.
- **Save All Results...** — saves every pairwise differential result to CSV for later import.

## Typical workflows

### Calculate results now

1. Load normalized data.
2. Select the test method.
3. Run all pairwise comparisons.
4. Filter or search the table.
5. Select features for whisker plots.
6. Save all results as CSV.

### Review results later

1. Click **Import Saved Results...**.
2. Select the previously saved differential-results CSV.
3. Choose a comparison.
4. Review the table and volcano plot.

### Review whisker plots after later import

1. Import saved differential results.
2. Load the matching normalized CSV.
3. Select a feature in the table or volcano plot.

The normalized CSV should correspond to the data used to generate the imported t-test results.



# Whole pipeline


This bundle runs:

1. `mzxml_peak_picker.py` — chromatographic peak picking
2. `deisotope_features.py` — isotope-envelope grouping, charge deconvolution, and MS2 extraction
3. `group_adducts.py` — adduct grouping and MGF annotation
4. `align_retention_times.py` — retention-time alignment and cross-run feature grouping
5. final CSV/MGF generation in separate positive- and negative-mode result folders

Version 2.4 uses `sample_groups.csv` as the single source for input filenames, sample groups, and ion polarity. It uses `sample_group` during retention-time alignment and writes each sample's total raw MS1 TIC into the final feature table. The TOML file does not contain input filenames, polarity, or default charge.

## Installation

Python 3.10 or newer is recommended.

```bash
conda create -n baylynx python=3.11 pip -y
conda activate baylynx
python3 -m pip install -r requirements.txt
```

Keep the pipeline modules together in `GUI/`: `lcms_pipeline.py`, `mzxml_peak_picker.py`, `deisotope_features.py`, `group_adducts.py`, `align_retention_times.py`, `pipeline_config.toml`, and `sample_groups.csv`.

## Files to edit before running

### 1. `sample_groups.csv`

The sample sheet is now the only input list. It must have exactly these three columns in this order:

```csv
mzxml_file,sample_group,polarity
261014_M360_01_Lipid_RP_pos_M360_01_01.mzXML,treated,positive
261014_M360_01_Lipid_RP_pos_M360_01_02.mzXML,treated,positive
261014_M360_01_Lipid_RP_neg_M360_01_01.mzXML,treated,negative
261014_M360_01_Lipid_RP_neg_M360_01_02.mzXML,treated,negative
```

Rules:

- `mzxml_file` is an mzXML filename or path. Relative paths are resolved relative to `sample_groups.csv`.
- The file must exist and end in `.mzXML` or `.mzXML.gz` (case-insensitive).
- `sample_group` is the biological or experimental label, such as `treated` or `control`.
- `polarity` must be exactly `positive` or `negative` (case-insensitive on input).
- Every file must occur exactly once. Duplicate basenames and output-safe stems are rejected.
- Positive and negative files can be mixed in one sample sheet; the pipeline separates them automatically.

### 2. `pipeline_config.toml`

Input filenames, `polarity`, and `default_charge` are intentionally absent. Edit the sample-sheet path and parent output directory as needed:

```toml
[pipeline]
sample_groups_csv = "GUI/sample_groups.csv"
output_dir = "results/M360"
allow_profile = false
keep_intermediate_mgf = false
```

Paths in the TOML file are resolved relative to that TOML file. Optional settings such as `adducts_json` and `reference` use an empty string when unset.

## Run the pipeline

```bash
python3 GUI/lcms_pipeline.py --config GUI/pipeline_config.toml
```

No input filenames, polarity option, or charge option is required on the command line. The pipeline reads all of those from `sample_groups.csv`.

Explicit command-line values still override TOML settings that remain configurable. For example:

```bash
python3 GUI/lcms_pipeline.py --config GUI/pipeline_config.toml \
  --output-dir results/M360_repeat
```

The TOML file is optional. To run without it:

```bash
python3 GUI/lcms_pipeline.py \
  --sample-groups-csv GUI/sample_groups.csv \
  --output-dir results/M360
```

## Automatic polarity and charge behavior

Each sample is assigned to a polarity batch from the third CSV column:

| CSV polarity | Automatic fallback charge | Output folder |
|---|---:|---|
| `positive` | `+1` | `<output_dir>/positive/` |
| `negative` | `-1` | `<output_dir>/negative/` |

Positive and negative samples are never aligned, grouped, or merged together. If the CSV contains only one polarity, only that polarity folder is produced. Before every run, the pipeline removes its `positive/` and `negative/` result folders so an old result cannot be mistaken for a result from the current sample sheet.

Final spectrum charge priority inside each polarity batch is:

1. isotope-spacing deconvoluted charge;
2. precursor charge recorded in mzXML;
3. automatic polarity fallback (`+1` or `-1`).

## Group-aware retention-time alignment

For each polarity, samples are partitioned by the `sample_group` column before
alignment:

1. The feature-richest run in each group is selected as that group's local RT
   reference.
2. Samples align first to their own group's local reference.
3. The local group references are aligned to one global reference so final RTs
   remain comparable across groups.

This means control, treated, or other biological groups no longer all align
directly to the same arbitrary input run. `combined_features.csv` records both:

- `alignment_reference_sample` — the local reference for that row's group;
- `alignment_global_reference_sample` — the run defining the final shared RT
  coordinate.

By default, the feature-richest local group reference becomes the global
reference. Set `reference_group` in TOML or use `--reference-group control` to
make a particular group define the final RT scale. The existing `reference`
option can still select an exact sample instead.

## MS1 total TIC

For each sample, `ms1_total_tic` is calculated as the sum of every decoded,
finite, positive centroid intensity in all MS1 scans, before the
`min_intensity` peak-picking threshold is applied. `ms1_scan_count` is stored
alongside it.

Both fields are written to:

- `combined_features.csv` (repeated on every feature from that sample);
- stage and per-sample feature tables;
- `sample_metadata.csv` (one row per sample).

Raw feature areas are not normalized automatically. A downstream TIC-normalized
value can be calculated as `area / ms1_total_tic`.

## Output layout

For a mixed-polarity sample sheet:

```text
results/M360/
├── sample_metadata.csv
├── pipeline_manifest.json
├── positive/
│   ├── combined_features.csv
│   ├── combined.mgf
│   ├── sample_metadata.csv
│   ├── pipeline_manifest.json
│   ├── 01_peak_picking/
│   ├── 02_deisotoping/
│   ├── 03_adduct_grouping/
│   └── 04_retention_time_alignment/
└── negative/
    ├── combined_features.csv
    ├── combined.mgf
    ├── sample_metadata.csv
    ├── pipeline_manifest.json
    ├── 01_peak_picking/
    ├── 02_deisotoping/
    ├── 03_adduct_grouping/
    └── 04_retention_time_alignment/
```

### Top-level files

- `sample_metadata.csv` — validated filename, group, polarity, `ms1_total_tic`, and `ms1_scan_count` for every sample.
- `pipeline_manifest.json` — summary of processed polarities, input counts, automatic charges, and polarity-specific output locations.

### Files inside each polarity folder

- `combined_features.csv` — final adduct-annotated, RT-aligned features for that polarity; includes `sample_group`, `ms1_total_tic`, `ms1_scan_count`, the group-local alignment reference, and the global alignment reference.
- `combined.mgf` — all real matched MS2 spectra for that polarity. It is not a consensus spectrum file.
- `sample_metadata.csv` — the sample-sheet subset for that polarity.
- `pipeline_manifest.json` — input files, sample groups, polarity, automatic default charge, effective parameters, output paths, and counts.
- `01_peak_picking/` — per-run peak tables and `combined_peak_features.csv`.
- `02_deisotoping/` — isotope-envelope representatives/members and optional stage MGF files.
- `03_adduct_grouping/` — adduct group/member tables and optional grouped MGF files.
- `04_retention_time_alignment/` — aligned features, consensus features, intensity matrix, landmarks, per-sample tables, alignment summary, and optional aligned MGF files.

Intermediate MGF files are deleted by default. Set `keep_intermediate_mgf = true` or pass `--keep-intermediate-mgf` to retain them.

## TOML parameter reference

The supplied `pipeline_config.toml` contains every adjustable parameter.

### `[pipeline]`

- `sample_groups_csv` — path to the required three-column sample sheet
- `output_dir` — parent result directory; polarity folders are created below it
- `allow_profile` — permit mzXML files marked as profile mode
- `keep_intermediate_mgf` — retain stage-level MGF files

### `[peak_picking]`

- `peak_ppm`
- `min_intensity`
- `min_trace_points`
- `max_gap_scans`
- `smooth_sigma_sec`
- `min_peak_height`
- `min_prominence`
- `snr`
- `min_width_sec`
- `max_width_sec`
- `min_peak_distance_sec`
- `boundary_rel_height`

### `[deisotoping]`

- `isotope_ppm`
- `max_isotope_charge`
- `max_isotopes`
- `min_isotopes`
- `max_missing_isotopes`
- `isotope_rt_tolerance_sec`
- `isotope_min_rt_overlap`
- `ms2_ppm`
- `ms2_rt_pad_sec`
- `min_fragment_intensity`

### `[adduct_grouping]`

- `adduct_ppm`
- `adduct_rt_tolerance_sec`
- `adduct_min_rt_overlap`
- `ignore_input_charge`
- `adducts_json`
- `extend_default_adducts`
- `representative_adduct_order`
- `mgf_mode` — `all` or `representative`

### `[alignment]`

- `reference` — optional filename of a reference sample; it is used only for the polarity batch containing that file
- `reference_group` — optional group label whose local reference defines the global RT scale
- `alignment_ppm`
- `landmark_rt_window_sec`
- `min_landmark_intensity`
- `top_landmarks`
- `min_anchors`
- `warp_nodes`
- `anchor_outlier_floor_sec`
- `rt_group_ppm`
- `rt_group_tolerance_sec`

Run this for the complete command-line option list:

```bash
python3 GUI/lcms_pipeline.py --help
```

## Validation and reproducibility

The pipeline rejects unknown TOML keys, obsolete TOML fields such as `inputs`, `polarity`, and `default_charge`, invalid numeric ranges, missing mzXML files, invalid polarity values, duplicate sample entries, and ambiguous basenames/stems. Each polarity manifest records the automatic fallback charge and effective parameters used for that batch.

The included `tests/test_updates.py` checks raw-MS1 TIC accumulation,
within-group-first alignment, different local references for different groups,
and a complete synthetic two-sample pipeline run. Run it from the package root:

```bash
python3 tests/test_updates.py
```

## Complete Linux CLI workflow (no GUI)

The command-line workflow below runs the complete LC-MS processing pipeline
and optional spectral-library annotation on Linux. It requires no Tkinter GUI.

### 1. Create and activate an environment

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
```

For an editable installation that also provides the annotation commands:

```bash
python3 -m pip install -e ./GUI
```

This install provides:

- `lcms-pipeline` — peak picking through final CSV/MGF generation
- `lcms-annotate-results` — mixed JSON/JSONL/TSV spectral-library annotation
- `lcms-standard-annotate` — standard-library/TSV annotation

### 2. Prepare the inputs

Create `GUI/sample_groups.csv` in the GUI directory. It is the only file that
lists input mzXML files, biological groups, and polarities:

```csv
mzxml_file,sample_group,polarity
/data/lcms/control_01.mzXML,control,positive
/data/lcms/control_02.mzXML,control,positive
/data/lcms/treated_01.mzXML,treated,positive
/data/lcms/treated_02.mzXML,treated,positive
/data/lcms/control_01.mzXML.gz,control,negative
/data/lcms/treated_01.mzXML.gz,treated,negative
```

The mzXML paths may be absolute or relative to `sample_groups.csv`. Keep the
original files in place because the pipeline manifest and XIC-extraction code
refer to their original paths.

Edit `GUI/pipeline_config.toml` or create a project-specific copy:

```toml
[pipeline]
sample_groups_csv = "GUI/sample_groups.csv"
output_dir = "results/my_study"
allow_profile = false
keep_intermediate_mgf = false
```

### 3. Run all core pipeline stages

A single command runs peak picking, deisotoping, adduct grouping,
retention-time alignment, cross-sample feature grouping, and final CSV/MGF
generation:

```bash
lcms-pipeline --config GUI/pipeline_config.toml
```

Using the repository script without installation is equivalent:

```bash
python3 GUI/lcms_pipeline.py --config GUI/pipeline_config.toml
```

Override the output directory or sample sheet for a repeat analysis:

```bash
lcms-pipeline --config GUI/pipeline_config.toml \
  --sample-groups-csv GUI/sample_groups.csv \
  --output-dir results/my_study_repeat
```

This produces one or both polarity folders below `output_dir`:

```text
results/my_study/
├── pipeline_manifest.json
├── sample_metadata.csv
├── positive/
│   ├── combined_features.csv
│   ├── combined.mgf
│   ├── sample_metadata.csv
│   ├── pipeline_manifest.json
│   ├── 01_peak_picking/
│   ├── 02_deisotoping/
│   ├── 03_adduct_grouping/
│   └── 04_retention_time_alignment/
└── negative/
    ├── combined_features.csv
    ├── combined.mgf
    ├── sample_metadata.csv
    ├── pipeline_manifest.json
    ├── 01_peak_picking/
    ├── 02_deisotoping/
    ├── 03_adduct_grouping/
    └── 04_retention_time_alignment/
```

The stage-specific directories are also written for reproducibility:

- `01_peak_picking/`
- `02_deisotoping/`
- `03_adduct_grouping/`
- `04_retention_time_alignment/`

Intermediate MGF files can be retained with
`--keep-intermediate-mgf`.

### 4. Optional: annotate against JSON/JSONL/TSV libraries

Run unified mixed-library annotation after the core pipeline:

```bash
lcms-annotate-results results/my_study \
  --library /data/libraries/library.json \
  --library /data/libraries/standards.tsv \
  --top-k 5 \
  --min-cosine 0.70 \
  --min-matched-ions 3 \
  --precursor-ppm 10 \
  --fragment-ppm 20 \
  --compare-retention-time \
  --rt-tolerance-seconds 10
```

The same command can also be run from source:

```bash
python3 GUI/annotation_cli.py results/my_study \
  --library /data/libraries/library.json \
  --library /data/libraries/standards.tsv
```

Annotation creates, for each detected polarity:

- `positive/annotation.csv`
- `positive/combined_features_with_annotations.csv`
- `negative/annotation.csv`
- `negative/combined_features_with_annotations.csv`

It also creates these files at the result root:

- `final_merged_annotations.csv`
- `annotation_manifest.json`

For standard-library annotation using the dedicated CLI:

```bash
lcms-standard-annotate results/my_study \
  --library /data/libraries/standards.tsv \
  --rt-mode Auto \
  --rt-tolerance-seconds 10 \
  --top-k 5
```

Run `lcms-annotate-results --help` or
`lcms-standard-annotate --help` for all options.

### 5. Example complete Linux shell run

```bash
#!/usr/bin/env bash
set -euo pipefail

cd /path/to/baylynx
source .venv/bin/activate

lcms-pipeline --config GUI/pipeline_config.toml

lcms-annotate-results results/my_study \
  --library /data/libraries/library.json \
  --library /data/libraries/standards.tsv \
  --top-k 5 \
  --min-cosine 0.70 \
  --min-matched-ions 3 \
  --precursor-ppm 10 \
  --fragment-ppm 20
```

PCA, differential/Volcano analysis, interactive molecular networks, mirror
plots, and XIC visualizations are GUI analysis features. The normalized CSV,
annotation CSV, combined feature tables, and XIC source mzXML files remain
available for separate command-line or scripting workflows.

## Technical reference: functions and algorithms

This section is the implementation-level reference for the core modules. It complements the usage sections above and the annotation-only document in `GUI/ANNOTATION_PIPELINE.md`.

### End-to-end algorithm

For a mixed-polarity sample sheet, `lcms_pipeline.py` performs the following sequence:

1. Validate the three-column sample sheet and split samples into positive and negative batches.
2. Process each polarity independently.
3. Decode MS1 mzXML scans and construct m/z traces.
4. Detect chromatographic peak features from each trace.
5. Match real MS2 spectra to features and write intermediate MGF files.
6. Deisotope features within each source and assign isotope-envelope, charge, and abundance metadata.
7. Infer neutral masses for configured adduct hypotheses and group features representing the same ion series.
8. Add sample-group and raw-MS1 TIC metadata.
9. Align retention times within biological groups and then align group references to a shared global reference.
10. Cross-group features by aligned RT and ppm and write consensus/intensity tables.
11. Merge RT-aligned MGF spectra and produce the final polarity table and MGF.
12. Optionally run unified JSON/TSV spectral-library annotation and left-merge annotation rows to features.

Positive and negative data never enter the same alignment or adduct-grouping batch. Each polarity receives its own stage directories and output files.

---

## Peak picking: `GUI/mzxml_peak_picker.py`

### Data structures

- `Scan`: one centroided MS1 scan containing scan number, RT, m/z array, and intensity array.
- `MS2Scan`: one centroided MS2 scan containing RT, precursor m/z, precursor charge, and fragment peaks.
- `Trace`: the observations of one tentative ion across consecutive or nearly consecutive MS1 scans.
- `PickerParams`: m/z trace, smoothing, peak-height, prominence, SNR, width, and distance parameters.

### mzXML and scan functions

| Function | Functionality |
|---|---|
| `local_name(tag)` | Removes an XML namespace prefix from an element tag. |
| `parse_bool(value)` | Parses mzXML boolean metadata as `True`, `False`, or `None`. |
| `parse_duration_seconds(value)` | Converts numeric or ISO-8601 mzXML retention times such as `PT63.2S` to seconds. |
| `open_maybe_gzip(path)` | Opens either plain mzXML or gzip-compressed mzXML. |
| `decode_peaks(peaks_element)` | Base64-decodes mzXML peak data, applies optional zlib decompression, resolves byte order and 32/64-bit precision, removes invalid values, and sorts m/z. |
| `iter_ms1_scans(path, allow_profile)` | Streams MS1 scans with `xml.etree.ElementTree.iterparse`, decodes peaks, enforces monotonically returned centroid metadata, and rejects profile data unless allowed. |
| `iter_ms2_scans(path)` | Streams MS2 scans and extracts RT, precursor m/z, precursor charge, and fragment peaks. |
| `match_ms2_to_features(features, ms2_scans, ppm, rt_pad_s)` | Associates at most one MS2 scan with each feature. |
| `write_mgf(...)` | Writes feature-matched MGF spectra with precursor and charge metadata. |
| `robust_noise_sigma(signal)` | Estimates first-difference noise using median absolute deviation. |
| `detect_features_from_trace(...)` | Converts one m/z trace into one or more chromatographic feature records. |
| `pick_features(...)` | Builds m/z traces across MS1 scans and detects features from all traces. |
| `safe_stem(path)` | Produces collision-safe output filenames from mzXML paths. |
| `discover_files(input_path, recursive)` | Finds mzXML or mzXML.gz inputs. |
| `write_feature_csv(path, rows)` | Writes peak-picked feature rows with a stable union of columns. |
| `build_parser()` | Builds the standalone peak-picker command-line interface. |
| `validate_args(args)` | Checks peak-picker parameter ranges and mode validity. |
| `main(argv)` | Runs per-file peak picking, TIC summary generation, and combined feature output. |

### Peak-picking algorithm

### 1. MS1 decoding

Each mzXML MS1 scan is decoded into finite positive m/z and intensity pairs. Empty or malformed peak arrays are skipped. Peak pairs are sorted by m/z. Profile-mode mzXML metadata is rejected unless `allow_profile` is enabled.

### 2. Raw TIC calculation

Before intensity filtering, the sample's TIC is accumulated as:

$$
TIC_{MS1}=\sum_s\sum_i I_{s,i}
$$

Only decoded, finite, positive centroid intensities are included. The result is independent of `min_intensity` and is stored as `ms1_total_tic`. The scan count is stored as `ms1_scan_count`.

### 3. Cross-scan m/z traces

For each scan, peak centroids above `min_intensity` are considered. Existing traces are compared using a binary-compatible m/z search window:

$$
|m/z_{scan}-m/z_{trace}|\le m/z_{scan}\times ppm\times10^{-6}
$$

Possible trace/peak assignments are scored by ppm error and candidate intensity. Candidate pairs are sorted and greedily assigned so that one trace and one scan peak can be used only once. A remaining peak starts a new trace.

A trace closes after more than `max_gap_scans` missed consecutive scans. RT values must be monotonically increasing.

### 4. Trace densification and smoothing

The trace interval is mapped onto its RT sequence. Missing observations are filled with zero intensity and no m/z. The trace is smoothed by `scipy.ndimage.gaussian_filter1d` using:

$$
\sigma_{scans}=\max(\sigma_{seconds}/\Delta t,0.01)
$$

where $\Delta t$ is the median positive RT step.

### 5. Peak detection

The smoothed trace is passed to `scipy.signal.find_peaks` with:

- minimum peak height;
- minimum prominence;
- effective prominence `max(min_prominence, snr * robust_noise_sigma)`;
- minimum and maximum peak width;
- minimum inter-peak distance.

Robust noise is estimated from the median absolute deviation of first differences:

$$
\sigma \approx1.4826\operatorname{MAD}(\Delta I)/\sqrt{2}
$$

### 6. Peak boundaries and feature statistics

Boundary positions are found at the configured relative FWHM height. Overlapping candidate boundaries are split at the smoothed valley between the two peak maxima.

For each feature:

- **Apex m/z:** intensity-weighted average of observed m/z values inside the feature;
- **Apex RT:** RT of maximum raw intensity;
- **Height:** maximum raw intensity;
- **Area:** trapezoidal integration of raw intensity over RT;
- **FWHM:** right FWHM RT minus left FWHM RT;
- **SNR:** apex height divided by robust noise;
- **Observed points:** number of finite, positive observed trace points in the feature.

A feature must contain at least `min_trace_points` observed points.

### MS2 matching in peak picking

A real MS2 scan is matched to a peak when:

1. Its RT is inside the feature's RT boundaries plus `rt_pad_s`.
2. Its precursor ppm error is within the configured threshold.

Candidates are sorted first by RT distance from apex and then by precursor ppm error. One MS2 scan is assigned at most once per feature. MGF precursor m/z is the measured MS2 precursor m/z, while charge priority is:

1. mzXML `precursorCharge`;
2. configured polarity fallback charge;
3. omitted CHARGE if neither is available.

---

## Deisotoping: `GUI/deisotope_features.py`

### Data structures

- `Feature`: a parsed feature with source, IDs, m/z, RT, area, height, and untouched input row.
- `MS2Scan`: parsed MS2 scan and fragment list.
- `MemberMatch`: a feature assigned to isotope index $M+k$.
- `AbundanceFit`: carbon/formula abundance fit result.
- `Envelope`: monoisotopic feature, absolute charge, member matches, and abundance fit.
- `DeisotopeParams`: isotope, RT, abundance, formula, and carbon-model settings.

### Input and mzXML functions

| Function | Functionality |
|---|---|
| `local_name(tag)` | XML namespace removal. |
| `parse_duration_seconds(value)` | mzXML retention-time parsing. |
| `open_maybe_gzip(path)` | Plain/gzip mzXML opening. |
| `decode_peaks(peaks_element)` | mzXML peak decoding. |
| `iter_ms2_scans(path)` | Streams MS2 RT, precursor, charge, and centroid fragment peaks. |
| `parse_finite_float(value, column, row_number)` | Parses finite CSV numeric values and reports row-specific errors. |
| `read_features(path)` | Reads peak-feature CSVs and validates required m/z, RT, width, area, and height fields. |
| `discover_csv_files(...)` | Finds combined/deisotoped feature CSV inputs. |
| `discover_mzxml_files(...)` | Finds source mzXML files. |
| `index_mzxml_files(paths)` | Builds basename lookups for mzXML source matching. |
| `mzxml_stem(path)` | Creates a stable source stem. |

### Envelope and charge functions

| Function | Functionality |
|---|---|
| `ppm_error(observed, expected)` | Computes signed-independent ppm error relative to the expected m/z. |
| `rt_overlap_fraction(a, b)` | Computes intersection RT width divided by the shorter feature width. |
| `candidate_score(match, params)` | Scores a proposed isotope member using normalized ppm, RT, overlap, and height. |
| `find_best_member(...)` | Searches sorted features for the best M+$k$ feature under m/z, RT, overlap, and reuse constraints. |
| `signed_charge(charge_abs, polarity)` | Converts absolute isotope charge to a signed string. |
| `inferred_signed_charge(envelope, polarity)` | Returns a signed charge integer for envelope/matching logic. |

### Isotope proposal and abundance functions

| Function | Functionality |
|---|---|
| `intensity_for(feature, metric)` | Selects area or height as the abundance metric. |
| `carbon_relative_distribution(carbon_count, max_shift)` | Creates $P(M+k)/P(M)$ from a binomial carbon-13 model. |
| `convolve_truncated(a, b, max_shift)` | Truncated convolution of isotope distributions. |
| `polynomial_power_truncated(base, exponent, max_shift)` | Raises an isotope polynomial to an elemental count using binary exponentiation. |
| `parse_formula(formula)` | Parses plain formulas such as `C6H12O6` and rejects unsupported syntax. |
| `formula_relative_distribution(composition, max_shift)` | Convolves natural-isotope distributions for all formula elements. |
| `observed_relative_abundances(envelope, metric)` | Calculates observed $M+k/M$ ratios from feature area or height. |
| `abundance_fit_error(observed, expected)` | Computes weighted log1p RMSE of relative abundances, excluding M. |
| `fit_carbon_model(observed, params)` | Searches carbon counts and selects the smallest abundance-fit error. |
| `format_abundance_pairs(values)` | Formats relative abundance pairs as semicolon-separated `M+k:value` text. |
| `fit_abundance(envelope, params)` | Evaluates formula or carbon abundance models for one envelope. |
| `abundance_rank_value(envelope, params)` | Converts abundance error into a ranking penalty. |

### Envelope selection and output functions

| Function | Functionality |
|---|---|
| `propose_envelopes_for_source(features, params)` | Generates candidate isotope envelopes for all monoisotopic features and charge hypotheses. |
| `proposal_rank(envelope, params)` | Sorts envelopes by isotope count, abundance penalty, ppm, RT, overlap, m/z, charge, and UID. |
| `accept_nonoverlapping_envelopes(...)` | Filters and greedily resolves envelopes so no feature is used twice. |
| `deisotope(features, params)` | Runs proposal and conflict resolution separately for every source file. |
| `assign_group_ids(envelopes)` | Creates deterministic isotope IDs such as `source_ISO000001`. |
| `abundance_annotation(fit)` | Converts abundance fit values into CSV annotation columns. |
| `member_annotation(...)` | Creates member-level isotope, charge, ppm, RT, and abundance fields. |
| `summary_annotation(...)` | Creates representative-level isotope group summary fields. |
| `write_outputs(...)` | Writes the monoisotopic/deisotoped table and isotope-member table. |
| `match_ms2_to_envelopes(...)` | Matches MS2 precursor m/z and RT to envelope representatives. |
| `write_mgf(...)` | Writes representative envelope MGF spectra with signed charge and isotope metadata. |
| `build_parser()` | Builds the standalone deisotoping CLI. |
| `validate_args(args)` | Validates isotope, abundance, RT, and MS2 parameters. |
| `main(argv)` | Runs CSV/MS2 source discovery, envelope generation, output writing, and MGF generation. |

### Isotope-envelope algorithm

For a monoisotopic feature of m/z $m$, candidate absolute charge $z$ is tested from 1 through `max_isotope_charge`. The expected position of isotope $k$ is:

$$
M_{k}=m+\frac{k\Delta_{^{13}C}}{|z|}
$$

where $\Delta_{^{13}C}=1.00335483507$ Da.

The candidate member must:

- have $m/z$ within isotope ppm tolerance;
- have apex RT within `isotope_rt_tolerance_sec`;
- have RT overlap at least `isotope_min_rt_overlap`;
- not already belong to the current local envelope.

The envelope's candidate member score is:

$$
score=\frac{ppm}{ppm_{limit}}+
\frac{RT_{delta}}{RT_{limit}}+(1-overlap)
$$

Ppm error is the primary selection criterion. One feature can be tested by several candidate charge hypotheses and monoisotopic starts, but the greedy resolution step accepts only envelopes whose member UID sets are disjoint.

An envelope is accepted only when it contains at least `min_isotopes`. Missing isotope levels are tolerated up to `max_missing_isotopes`, but missing peaks do not become envelope members.

### Envelope ranking

An accepted proposal is ranked by:

1. The implementation prefers **more** isotope members using `-isotope_count`.
2. optional abundance penalty;
3. mean ppm error;
4. maximum apex RT difference;
5. minimum RT overlap;
6. lower monoisotopic m/z;
7. lower absolute charge;
8. source feature UID.

### Natural-abundance modeling

Observed relative abundance is:

$$
R_k=I_k/I_0
$$

For a formula with elemental counts $n_e$, isotope probability ratios are normalized to the monoisotopic probability and convolved over elements using truncated polynomial convolution.

The carbon-only model uses:

$$
P(M+k)/P(M)=\binom{C}{k}\left(\frac{p_{13C}}{1-p_{13C}}\right)^k
$$

The fitted abundance error is weighted log1p RMSE:

$$
RMSE_{log}=\sqrt{
\frac{\sum_k w_k(\log(1+R_k)-\log(1+E_k))^2}{\sum_k w_k}
},\qquad w_k=1/k
$$

`auto` prefers a parsed formula model and falls back to carbon fitting when the formula is unavailable. `rank` adds abundance error to proposal ordering. `filter` rejects envelopes that fail the configured abundance threshold. `off` disables fitting.

### Singleton behavior

Features that are not assigned to a resolved envelope become singleton envelopes with:

- charge `None`;
- isotope count 1;
- monoisotopic status true for the feature itself;
- status `singleton` instead of `envelope`.

---

## Adduct grouping: `GUI/group_adducts.py`

### Data structures

- `Adduct`: adduct name, polarity, signed charge, and mass shift.
- `Feature`: feature ID, source, m/z, RT/apex boundaries, area, height, and charge.
- `Hypothesis`: one feature/adduct neutral-mass interpretation.
- `PairCandidate`: compatible pair of features and adduct hypotheses.
- `WorkingGroup`: provisional assignment between features and unique adduct names.
- `FinalGroup`: final members, assignments, neutral mass, and representative feature.
- `MGFBlock`: source MGF path, metadata, and fragment lines.

### Adduct and CSV functions

| Function | Functionality |
|---|---|
| `finite_float(value, field_name, row_number)` | Parses strict finite feature-table floats. |
| `optional_float(value)` | Parses optional finite floats or returns `None`. |
| `parse_charge(value)` | Parses integer charge fields, including trailing `+` or `-` text. |
| `safe_stem(name)` | Creates safe adduct/output stems. |
| `ppm_error(a, b)` | Midpoint-based ppm error. |
| `interval_overlap(left, right)` | Shared RT width divided by the shorter RT width. |
| `charge_compatible(feature, adduct, ignore_input_charge)` | Checks inferred feature charge against adduct charge. |
| `load_adducts(path, polarity, extend_defaults)` | Loads default/custom adduct definitions and validates charge/polarity. |
| `discover_csv_files(...)` | Finds deisotoped feature CSV inputs. |
| `choose_column(fieldnames, candidates)` | Case-insensitive field alias selection. |
| `read_features(path)` | Validates and loads feature rows for adduct grouping. |
| `build_hypotheses(...)` | Calculates every plausible neutral mass for every feature/adduct pair. |
| `generate_pair_candidates(...)` | Finds pairwise adduct relationships under neutral-mass and RT constraints. |
| `group_features(...)` | Resolves pair candidates into groups using disjoint adduct and neutral-mass constraints. |

### Adduct hypothesis formula

Each adduct defines a charge magnitude $|z|$ and mass shift $\Delta$:

$$
M_{neutral}=|z|m/z-\Delta
$$

For a feature assigned to adduct $A$, the candidate neutral mass must be positive and finite.

Charge compatibility is enforced unless `ignore_input_charge=true`. If feature charge is known, it must exactly match adduct charge.

### Pair-candidate algorithm

Hypotheses are sorted by neutral mass. For each current hypothesis, binary searching finds only nearby prior hypotheses, and the algorithm requires:

- different feature indices;
- different adduct names;
- the same source file;
- neutral-mass ppm error within tolerance;
- apex RT difference within tolerance;
- optional RT-overlap fraction at least the minimum.

Candidate pair score:

$$
score=\frac{ppm_{neutral}}{ppm_{limit}}+
\frac{RT_{delta}}{RT_{limit}}-0.25\,overlap
$$

Pairs are greedily processed from lowest to highest score. This is a provisional graph-resolution algorithm, not an exhaustive global optimization.

### Group-building constraints

A pair can create or extend a working group only if:

- a feature is not given a conflicting adduct assignment;
- one adduct name is not assigned twice in the group;
- all neutral-mass hypotheses remain within ppm tolerance of the group's average neutral mass;
- merging two groups does not create overlapping adduct names;
- the merged neutral-mass centers are compatible.

Singleton features are placed in one-member groups. The representative member is selected by:

1. preferred adduct rank;
2. largest area;
3. largest height;
4. feature ID.

Final group IDs use the source stem plus a sequential ID such as `SOURCE_ADDUCT000001`.

### Adduct output and MGF functions

| Function | Functionality |
|---|---|
| `fmt(value, digits)` | Formats values safely or returns an empty string for `None`. |
| `write_csv(...)` | Writes a CSV with declared field names. |
| `output_tables(...)` | Writes adduct group and adduct-member tables and annotations. |
| `discover_mgf_files(...)` | Finds MGF input files. |
| `iter_mgf_blocks(path)` | Streams complete MGF blocks. |
| `select_representative_blocks(matched, group_by_id)` | Keeps one representative MGF block per adduct group. |
| `write_annotated_mgf(...)` | Writes adduct-annotated MGF files in `all` or `representative` mode. |
| `preferred_adducts(...)` | Parses or constructs representative-adduct preference order. |
| `build_parser()` | Builds the standalone adduct grouping CLI. |
| `validate_args(...)` | Validates adduct grouping parameters. |
| `main(argv)` | Runs loading, grouping, table writing, MGF annotation, and CLI summaries. |

`write_annotated_mgf()` matches MGF blocks by `FEATURE_ID` or `TITLE`, removes old adduct-related keys, and injects:

- `ADDUCT_GROUP_ID`;
- `ADDUCT`;
- `NEUTRAL_MASS`;
- `ADDUCT_GROUP_SIZE`;
- `IS_GROUP_REPRESENTATIVE`;
- `TABLE_REPRESENTATIVE_FEATURE_ID`.

In `representative` mode it keeps the table representative member per group. In `all` mode it retains every matched member spectrum.

---

## Retention-time alignment: `GUI/align_retention_times.py`

### Core classes

- `Sample`: sample name, feature rows, and source input files.
- `WarpModel`: transform model and residual/anchor diagnostics.
- `AlignmentGroup`: cross-sample consensus feature group.

### Reference, landmark, and matching functions

| Function | Functionality |
|---|---|
| `safe_name(value)` | Produces a safe reference/sample label. |
| `natural_stem(path)` | Extracts a natural mzXML stem. |
| `discover_csv_files(...)` | Finds alignment input feature tables. |
| `_parse_finite(...)` | Parses finite, row-specific numeric values. |
| `choose_column(...)` | Resolves required or alias column names. |
| `read_feature_tables(...)` | Loads and validates per-sample feature tables. |
| `select_reference(samples, requested)` | Selects exact/fuzzy reference or feature-richest sample. |
| `landmark_rows(sample, min_intensity, top_n)` | Filters and ranks intensity landmarks. |
| `match_landmarks(...)` | Globally and greedily one-to-one matches reference/sample landmarks. |

### Warp fitting functions

| Function | Functionality |
|---|---|
| `robust_affine_inliers(x, y, floor_s)` | Iteratively fits an affine model and removes robust residual outliers. |
| `isotonic_increasing(values, weights)` | Weighted PAVA isotonic regression for monotonic RT transform nodes. |
| `_bounded_slope(...)` | Bounds interpolation segment slopes to 0.5--1.5. |
| `build_piecewise_nodes(...)` | Creates median nodes and monotonic RT values. |
| `fit_warp(...)` | Fits identity, median shift, robust affine, or piecewise monotonic warp. |
| `align_samples(...)` | Aligns one sample set to one reference and writes diagnostic matches. |

### Landmark matching score

Two landmarks are candidates only within both ppm and initial RT-window tolerances:

$$
score=\left(ppm_{error}/ppm_{limit}\right)^2+
\left(RT_{error}/RT_{limit}\right)^2
$$

Candidates are sorted and greedily de-duplicated in a one-to-one fashion.

### Warp model selection

1. Reference-to-self uses an identity transform.
2. No anchors uses `identity_no_anchors`.
3. Robust affine inlier count and RT range determine the piecewise or affine strategy.
4. Piecewise monotonic fitting uses median nodes, isotonic regression, and monotonic interpolation.
5. Too few anchors uses robust affine fallback or median shift fallback.

The robust affine stage repeatedly fits and removes residuals above:

$$
threshold=\max(outlier\_floor,3.5\sigma_{MAD})
$$

### Group-aware alignment

| Function | Functionality |
|---|---|
| `sample_groups_from_column(samples, column)` | Requires exactly one sample-group label per sample. |
| `_compose_models(...)` | Composes local and global warp models. |
| `align_samples_by_group(...)` | Performs within-group alignment, group-reference bridging, and composition. |

For each biological group:

1. Select a feature-richest or explicitly requested local reference.
2. Align all other samples in that group to the local reference.
3. Select or create a global reference.
4. Align local group references to the global reference.
5. Compose every sample's local transform and its group bridge transform.

This prevents features in condition A and condition B from being warped directly to an arbitrary cross-condition run.

### Cross-sample grouping

| Function | Functionality |
|---|---|
| `group_features(...)` | Groups per-sample features by aligned RT and m/z ppm. |
| `representative(group)` | Selects the feature nearest to group center m/z/RT with high intensity. |
| `consensus_rows(groups, sample_count)` | Creates consensus m/z, RT, detection rate, SD, and representative fields. |
| `intensity_matrix_rows(...)` | Creates sample-by-feature area/height/intensity data. |
| `output_fieldnames(rows)` | Builds public CSV field names without internal fields. |
| `public_row(...)` | Converts internal alignment row fields into public annotations. |
| `write_csv(...)` | Writes alignment CSV outputs. |
| `write_outputs(...)` | Writes aligned features, consensus features, matrix, landmarks, summaries, and per-sample tables. |

The cross-sample group score is:

$$
score=\left(ppm/limit\right)^2+
\left(RT_{delta}/RT_{limit}\right)^2
$$

Groups are constructed sequentially and each sample contributes at most one feature per group. The consensus m/z is the median of the member m/z values, and the consensus RT is the median of the member aligned RT values.

### MGF alignment functions

| Function | Functionality |
|---|---|
| `discover_mgf_files(...)` | Finds alignment-stage MGF inputs. |
| `parse_mgf_blocks(text)` | Parses complete MGF blocks. |
| `mgf_metadata(block)` | Converts MGF metadata lines to uppercase-keyed values. |
| `rewrite_mgf_files(...)` | Applies composed RT corrections to MGF metadata and/or RT fields. |
| `build_parser()` | Builds standalone RT alignment CLI options. |
| `validate_args(args)` | Validates alignment ranges and required inputs. |
| `main(argv)` | Runs alignment, feature grouping, output writing, and MGF rewriting. |

---

## Pipeline orchestration: `GUI/lcms_pipeline.py`

### Public configuration and input functions

| Function | Functionality |
|---|---|
| `SampleRecord` | Stores mzXML path, filename, biological group, and polarity. |
| `_config_path(value, config_dir)` | Resolves TOML-relative paths. |
| `load_toml_defaults(path)` | Loads and validates TOML configuration defaults. |
| `build_parser(config_defaults)` | Builds core pipeline CLI options and TOML defaults. |
| `parse_pipeline_args(...)` | Parses command-line arguments over TOML defaults. |
| `load_sample_sheet(path)` | Validates sample, group, polarity, basename, stem, extension, and file existence. |
| `split_sample_sheet(records)` | Creates ordered positive/negative batches. |
| `group_mapping(records)` | Maps sample filename to biological group. |
| `write_sample_metadata(...)` | Writes validated sample, group, polarity, TIC, and scan metadata. |
| `add_sample_metadata_columns(...)` | Adds sample group and TIC metadata to stage/final CSVs. |
| `add_sample_group_column(...)` | Adds or updates a sample-group column. |
| `validate_args(...)` | Validates numeric ranges and conflicting CLI/TOML settings. |

### Stage and I/O functions

| Function | Functionality |
|---|---|
| `run_module_stage(...)` | Runs a stage module through a controlled CLI invocation and verifies success. |
| `combine_csv_files(paths, output_path)` | Stable-union concatenates stage CSV files. |
| `count_csv_rows(path)` | Counts data rows for manifests. |
| `count_mgf_spectra(path)` | Counts `BEGIN IONS` blocks. |
| `run_peak_picking(...)` | Runs peak picking once per source and combines per-source feature tables. |
| `run_deisotoping(...)` | Builds isotope envelopes and per-source representative MGF. |
| `run_adduct_grouping(...)` | Builds adduct hypotheses, groups, tables, and representative/all MGF. |
| `load_single_sample(csv_path)` | Converts one adduct-member table to the alignment `Sample` representation. |
| `run_single_identity_alignment(...)` | Uses an identity RT transform for one-sample studies. |
| `run_multi_alignment(...)` | Runs group-aware cross-sample RT alignment. |
| `merge_mgf_files(...)` | Concatenates stage MGF files into a final polarity MGF. |
| `remove_intermediate_mgfs(...)` | Deletes stage MGF files unless retention is requested. |
| `parameter_snapshot(...)` | Returns effective JSON-safe parameters. |
| `run_polarity_batch(...)` | Runs all stages for one polarity. |
| `main(argv)` | Loads configuration, sample sheet, batches, and produces top-level manifests. |

### Pipeline ownership and cleanup

Before processing a polarity, `run_polarity_batch()` removes stale stage directories and final polarity files. This prevents old feature or MGF files from being discovered in a repeat run. It writes a polarity manifest containing:

- pipeline version;
- source mzXML files and counts;
- polarity and fallback charge;
- sample groups and sample TIC statistics;
- effective parameters;
- RT alignment mode;
- stage counts;
- output paths.

### Charge policy

The final signal charge is selected by decreasing confidence:

1. deconvoluted isotope-envelope charge;
2. precursor charge in mzXML;
3. polarity fallback charge (`+1` positive, `-1` negative).

### Final MS2 behavior

The pipeline writes real matched MS2 spectra rather than averaged consensus spectra. Consensus feature rows can summarize several samples, but `combined.mgf` contains the original matched representative spectra selected by deisotoping/adduct stages and RT rewriting.

---

## Spectral annotation: `GUI/annotator.py`, `annotation_pipeline.py`, and `standard_library.py`

A separate technical document provides the full annotation implementation reference:

- `GUI/ANNOTATION_PIPELINE.md`

The high-level annotation algorithms are:

1. Load JSON/JSONL/TSV library spectra and query MGF spectra.
2. Build polarity and precursor-m/z library indices.
3. Remove precursor-near fragment peaks.
4. Power-transform and normalize fragment intensities.
5. Perform a greedy normalized dot-product/cosine match.
6. Require precursor agreement, minimum cosine, and minimum matched ions where configured.
7. Assign confidence levels 1--4.
8. Optionally confirm level-3 matches with retention time.
9. Rank and keep `top_k` or `best_only` matches per query spectrum.
10. Left-merge annotation rows to feature rows by `feature_id`.

Key annotation function groups include:

- spectrum structures: `Spectrum`, `MatchingConfig`, `OutputConfig`, `PreparedSpectrum`, `LibraryIndex`;
- loading: `_as_float`, `_first`, `normalize_polarity`, `_extract_peaks`, `load_library`, `load_mgf`, `expand_paths`;
- matching: `_prepare_spectrum`, `_fragment_tolerance`, `cosine_similarity_prepared`, `cosine_similarity`, `_precursor_match`, `_polarity_compatible`;
- indexing: `_build_library_index`, `_compatible_groups`, `_precursor_candidate_indices`, `_all_polarity_candidate_indices`;
- ranking/output: `_make_annotation_row`, `annotate_library`, `write_annotations`;
- TSV libraries: `_clean`, `_float_or_none`, `_semicolon_numbers`, `_extract_adduct`, `precursor_from_monomass`, `_selected_rt`, `_canonical_headers`, `load_standard_library`, `annotate_standard_library`;
- mixed pipeline: `validate_parameters`, `validate_rt_config`, `discover_polarity_folders`, `_read_csv`, `_unique_suffixed_fields`, `merge_feature_annotations`, `_unified_rows`, `run_annotation_pipeline`.

Annotation matching is spectrum-level, not feature-level. If one feature has several query spectra or a query has several library candidates, the merged feature table can contain several annotation rows for that feature. `best_only` does not itself guarantee one final row per feature.

---

## Complete function inventory by module

The table below summarizes standalone modules and functions not already described line by line. It is intended as a navigational index to the source files.

| Module | Principal function names |
|---|---|
| `GUI/mzxml_peak_picker.py` | `local_name`, `parse_bool`, `parse_duration_seconds`, `open_maybe_gzip`, `decode_peaks`, `iter_ms1_scans`, `iter_ms2_scans`, `match_ms2_to_features`, `write_mgf`, `robust_noise_sigma`, `detect_features_from_trace`, `pick_features`, `safe_stem`, `discover_files`, `write_feature_csv`, `build_parser`, `validate_args`, `main` |
| `GUI/deisotope_features.py` | `local_name`, `parse_duration_seconds`, `open_maybe_gzip`, `decode_peaks`, `iter_ms2_scans`, `parse_finite_float`, `read_features`, `ppm_error`, `rt_overlap_fraction`, `candidate_score`, `find_best_member`, `intensity_for`, `carbon_relative_distribution`, `convolve_truncated`, `polynomial_power_truncated`, `parse_formula`, `formula_relative_distribution`, `observed_relative_abundances`, `abundance_fit_error`, `fit_carbon_model`, `format_abundance_pairs`, `fit_abundance`, `propose_envelopes_for_source`, `abundance_rank_value`, `proposal_rank`, `accept_nonoverlapping_envelopes`, `deisotope`, `signed_charge`, `fmt`, `safe_label`, `assign_group_ids`, `abundance_annotation`, `member_annotation`, `summary_annotation`, `write_outputs`, `match_ms2_to_envelopes`, `inferred_signed_charge`, `write_mgf`, `discover_csv_files`, `discover_mzxml_files`, `index_mzxml_files`, `mzxml_stem`, `build_parser`, `validate_args`, `main` |
| `GUI/group_adducts.py` | `finite_float`, `optional_float`, `parse_charge`, `safe_stem`, `ppm_error`, `interval_overlap`, `charge_compatible`, `load_adducts`, `discover_csv_files`, `choose_column`, `read_features`, `build_hypotheses`, `generate_pair_candidates`, `group_features`, `fmt`, `write_csv`, `output_tables`, `discover_mgf_files`, `iter_mgf_blocks`, `select_representative_blocks`, `write_annotated_mgf`, `preferred_adducts`, `build_parser`, `validate_args`, `main` |
| `GUI/align_retention_times.py` | `safe_name`, `natural_stem`, `discover_csv_files`, `_parse_finite`, `choose_column`, `read_feature_tables`, `select_reference`, `landmark_rows`, `match_landmarks`, `robust_affine_inliers`, `isotonic_increasing`, `_bounded_slope`, `build_piecewise_nodes`, `fit_warp`, `align_samples`, `sample_groups_from_column`, `_compose_models`, `align_samples_by_group`, `group_features`, `output_fieldnames`, `public_row`, `write_csv`, `representative`, `consensus_rows`, `intensity_matrix_rows`, `write_outputs`, `discover_mgf_files`, `parse_mgf_blocks`, `mgf_metadata`, `rewrite_mgf_files`, `build_parser`, `validate_args`, `main` |
| `GUI/lcms_pipeline.py` | `_config_path`, `load_toml_defaults`, `build_parser`, `parse_pipeline_args`, `load_sample_sheet`, `split_sample_sheet`, `group_mapping`, `write_sample_metadata`, `add_sample_metadata_columns`, `add_sample_group_column`, `validate_args`, `run_module_stage`, `combine_csv_files`, `count_csv_rows`, `count_mgf_spectra`, `run_peak_picking`, `run_deisotoping`, `run_adduct_grouping`, `load_single_sample`, `run_single_identity_alignment`, `run_multi_alignment`, `merge_mgf_files`, `remove_intermediate_mgfs`, `parameter_snapshot`, `run_polarity_batch`, `main` |
| `GUI/annotator.py` | `_as_float`, `_first`, `normalize_polarity`, `_extract_peaks`, `load_library`, `load_mgf`, `expand_paths`, `_prepare_spectrum`, `_fragment_tolerance`, `cosine_similarity_prepared`, `cosine_similarity`, `_precursor_match`, `_polarity_compatible`, `_metadata_value`, `_build_library_index`, `_compatible_groups`, `_precursor_candidate_indices`, `_all_polarity_candidate_indices`, `_make_annotation_row`, `annotate_library`, `write_annotations` |
| `GUI/standard_library.py` | `_clean`, `_float_or_none`, `_semicolon_numbers`, `_extract_adduct`, `precursor_from_monomass`, `_selected_rt`, `_canonical_headers`, `load_standard_library`, `_query_key`, `annotate_standard_library`, `write_standard_annotations`, `standard_config_dict` |
| `GUI/annotation_pipeline.py` | `validate_parameters`, `validate_rt_config`, `discover_polarity_folders`, `_read_csv`, `_unique_suffixed_fields`, `merge_feature_annotations`, `concatenate_csv_files`, `_library_kind`, `_metadata_first`, `_finite_number`, `_query_rt_seconds`, `_json_rt_seconds`, `_reference_rt_seconds`, `_query_key`, `_unified_rows`, `write_annotations`, `run_annotation_pipeline` |

This inventory documents source behavior at the level of public entry points and standalone module functions. GUI modules and analysis tools build on these files but are outside the core LC-MS processing stages described above.

### Retention-time alignment and grouping stages

Retention-time processing has two separate operations:

1. **Alignment/warping** changes each sample's RT coordinates onto a reference coordinate system.
2. **Grouping** identifies features from different samples that represent the same cross-sample feature after their RT values are aligned.

These operations use different tolerances and produce different outputs.

#### Landmark alignment

Before fitting a transform, the aligner selects the strongest features from the reference and each target sample:

- rows at or above `min_landmark_intensity` are eligible;
- candidates are ranked by descending intensity, ascending m/z, and ascending RT;
- at most `top_landmarks` rows are retained per sample.

Landmarks are matched only when they agree in both:

- m/z within `alignment_ppm`; and
- original RT within `landmark_rt_window_sec`.

The match score is:

$$
score=\left(\frac{ppm_{error}}{ppm_{limit}}\right)^2
+
\left(\frac{RT_{error}}{RT_{limit}}\right)^2
$$

Candidates are processed globally from the lowest score upward. The first candidate wins for both a sample row and a reference row, preventing one landmark from being used twice.

#### Warp transform

For a target sample $s$, the fitted model maps its original RT to a reference RT:

$$
RT_{aligned}=W_s(RT_{original})
$$

The aligner chooses the strongest supported model:

- `identity`: sample is already the reference;
- `median_shift`: fewer than two usable anchors exist;
- `robust_affine_fallback`: two or more anchors exist but the robust pieces do not support the configured anchor count or node fitting;
- `piecewise_monotonic`: enough retained anchors exist and node fitting is supported;
- `identity_no_anchors`: no landmark anchors were found.

A robust affine pre-fit iteratively removes anchor residuals above
$\max(anchor\_outlier\_floor, 3.5\sigma_{MAD})$. A piecewise model creates m/z-independent RT control nodes, applies weighted monotonic isotonic regression, and interpolates between nodes. Linear extrapolation outside the node range uses bounded segment slopes of 0.5--1.5.

The fitted transform is used on:

- feature apex RT;
- feature RT-start and RT-end boundaries, using the same apex correction rather than separately warping each boundary;
- MGF `RTINSECONDS` values;
- landmark RT diagnostics.

#### Within-group and between-group RT alignment

When multiple biological groups exist, alignment is performed in two levels:

```text
Within each sample_group:
  local feature-richest reference
  -> align all samples in that group to the local reference

Between sample_groups:
  each local reference
  -> align local references to one global reference

Final sample RT:
  group-local transform(local RT)
  -> then group bridge transform(global RT)
```

The local reference is normally the feature-richest sample in the group. An exact `reference` sample can override the local selection for its group, and `reference_group` can select the group that supplies the global reference. If no global reference is explicitly requested, the feature-richest local reference becomes the global reference.

The `_compose_models()` function combines both transforms and stores the original local reference and global reference on each feature. The model remains a bounded numerical representation for summary and interpolation, while the exact transformed RT is stored in every feature row.

#### Final RT/m/z grouping

After alignment, `group_features()` assigns feature rows from different samples to consensus alignment groups. A feature is eligible for a group only when:

- m/z error is at most `rt_group_ppm`; and
- aligned RT difference is at most `rt_group_tolerance_sec`.

The implementation ranks each candidate pair by:

$$
score=\left(\frac{ppm_{error}}{ppm_{limit}}\right)^2
+
\left(\frac{RT_{error}}{RT_{limit}}\right)^2
$$

Candidates are sorted globally and greedily assigned. One feature can join only one group, and one sample can contribute at most one feature to a group.

The consensus values are implementation-specific:

- consensus m/z = median of aligned feature m/z values;
- consensus RT = median of aligned feature apex RT values;
- representative = member nearest to the median m/z and median RT, favoring higher intensity on ties;
- `mz_sd_ppm` = population/sample ppm dispersion according to the number of members;
- `aligned_rt_sd_s` = sample standard deviation when more than one member exists;
- `detection_rate` = number of distinct samples in the group divided by total sample count;
- `complete_group_count` = number of groups containing every sample.

#### Alignment outputs

The RT alignment stage writes:

- `aligned_features.csv`: every feature row with original/aligned apex RT, corrected boundaries, local/global reference samples, alignment method, and alignment group ID;
- `per_sample/*_rt_aligned.csv`: one RT-aligned table per sample;
- `consensus_features.csv`: one cross-sample consensus row per RT/m/z alignment group;
- `aligned_intensity_matrix.csv`: alignment groups as rows and sample intensities as columns;
- `alignment_landmarks.csv`: matched landmarks, ppm/RT errors, inlier retention, and within/between-group stage;
- `alignment_summary.json`: reference, model methods, anchor counts, residuals, warp nodes, and group counts.

The intensity matrix uses the feature `area` or `height` value selected by the aligner as the quantitation metric. Missing sample detections are left empty rather than replaced with zero.


