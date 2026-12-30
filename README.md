# Differential Analysis Tab — User Guide
use the below link to download the pipeline

https://syncandshare.lrz.de/getlink/fi5RK3CeRrCUt7N5HMtgrV/BayLynx-LCMS-GUI.exe


This guide covers the **Differential Analysis** tab only.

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
