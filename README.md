# Three notebook reproduction workflow

The package contains exactly three notebooks. No private Kaggle notebook, combined-output notebook, or external code script is required. Supply the original datasets separately; they are not bundled in these files.

1. Dataset1_Consolidated_Analysis.ipynb reads extracted milling HDF5 recordings and runs the main comparisons, retention, replay, sensitivity and sequence explanations, with integrated numerical figure exports.
2. Dataset2_Preparation.ipynb reads the beverage workbook and writes the approved timestamped machine sequences.
3. Dataset2_Consolidated_Analysis.ipynb reads those prepared sequences and runs the complete production analysis, reporting metadata and integrated figures.

## Locations

All three begin with the same configurable PROJECT_DIR, defaulting to revision_run under the current working directory. On Kaggle this is normally beneath /kaggle/working. Set PROJECT_DIR directly, or use the REVISION_PROJECT_DIR environment variable before starting the notebook.

The defaults are:
- PROJECT_DIR/data/dataset1 — extracted raw milling .h5 files, searched recursively.
- PROJECT_DIR/data/dataset2/beverage.xlsx — source beverage workbook.
- PROJECT_DIR/prepared/dataset2 — preparation output and Dataset 2 analysis input.
- PROJECT_DIR/outputs/dataset1 — main and downstream milling outputs.
- PROJECT_DIR/outputs/dataset2 — production analysis output.

Edit DATA_DIR, INPUT_PATH or PREPARED_DATA_DIR if your original data are elsewhere. On Kaggle, these may point to a mounted public dataset or your uploaded dataset. No account or dataset slug is assumed. The data source and any applicable access conditions still need to be documented in the manuscript/data availability statement.

When preparation and analysis run in separate sessions, preserve the preparation output and attach or copy it in the analysis session. Set PREPARED_DATA_DIR to that location. The analysis notebook does not execute a remote preparation notebook or require the author's account.

## Execution and recovery

Dataset 1 defaults to fresh full training from raw data, nine tools and seeds 42/123/2026. It retains the original raw inventory, partition, alignment, preprocessing and recoverable training implementation. It can take substantial computing time. To reuse a completed main run, disable RUN_MAIN and point optional MAIN_INPUT to your own saved main directory. To restore interrupted main training in a new output destination, set RESUME_MAIN to your saved run and leave RUN_MAIN enabled. Raw recordings are still required when that stage runs.

Dataset 1 major analyses execute as separate Python processes using standard IPython script cells. Run the configuration cell before the analysis cells. The saved JSON configuration is passed to children via an environment variable, avoiding a fixed machine-specific configuration path. Process boundaries isolate names and release TensorFlow allocations between analyses, not between epochs. Each downstream stage has its own optional recovery source and complete saved stage directory. Summary ZIPs are not sufficient for training recovery.

Dataset 2 defaults to full analysis across seeds 42/43/44. Its existing stage controls and checkpoint/completion boundaries are retained. The optional RESUME_FROM copies a complete previous output into a new writable destination. Do not overwrite an existing output; leave recovery source unset when reusing the local directory. Compatibility checks remain strict. Uncommitted interrupted work may repeat under the original recovery implementation; epoch-level continuation is not newly guaranteed for every Dataset 2 stage.

Numerical figure cells read generated results without retraining models. All required tool/machine/seed outputs must exist for the full layouts. The three conceptual workflow diagrams are separate illustrations, not numerical analyses.

## Environment and checks

Analysis dependencies include Python, TensorFlow, numpy, pandas, matplotlib, scikit-learn, joblib and scipy. Dataset 1 also uses h5py and psutil. Dataset 2 uses keras-tuner; preparation requires openpyxl for XLSX input. Use an environment compatible with the recorded experiment versions. No automatic package installation or dataset download is performed.

Every code cell passed syntax parsing; Dataset 1 script directives were removed only for that static check. The five Dataset 1 figure cells were previously executed on the verified numerical exports and produced six PNG/PDF pairs. The added preparation notebook executed on the supplied 3319-record workbook, producing 3720 expanded intervals; all 15 machine/partition run counts, observation counts and target distributions matched the existing saved supplementary table. The raw-data Dataset 1 training and full Dataset 2 training were not rerun here. Both analysis notebooks require execution validation in the intended compute environment.
