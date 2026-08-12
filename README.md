# CHIMERA

## Environment

```bash
conda env create -f environment.yml
conda activate chimera
```

## Run

The four final configurations use seed 42, 10-fold cross-validation, 200 epochs, batch size 128, and chirality factor α=2.0. Run the complete experiment once on four GPUs:

```bash
GPUS=0,1,2,3 bash run.sh
```

Each task uses one GPU. The script trains all four tasks, validates the recorded splits, removes model checkpoints, and creates:

```text
output/chimera_summary.csv
output/dataA_classification/fold_metrics.csv
output/dataA_regression/fold_metrics.csv
output/dataB_classification/fold_metrics.csv
output/dataB_regression/fold_metrics.csv
```

The complete per-fold histories, split indices, protocol metadata, and summary metrics are also written below each task directory. To check the setup without training:

```bash
bash run.sh --dry-run
```

## Results

The reported result table is available at [`results/chimera_summary.csv`](results/chimera_summary.csv). Detailed 10-fold results are stored in the four task directories under `results/`; model checkpoints are not included.

| Dataset | REC | F1 | AUC | R² | RMSE |
|---|---:|---:|---:|---:|---:|
| DataA | 0.787 ± 0.026 | 0.788 ± 0.027 | 0.864 ± 0.020 | 0.445 ± 0.069 | 0.728 ± 0.045 |
| DataB | 0.773 ± 0.037 | 0.770 ± 0.039 | 0.857 ± 0.033 | 0.650 ± 0.092 | 1.572 ± 0.219 |
