# Is Bigger Always Better? Efficiency Analysis in Resource-Constrained Small Object Detection

> *Submitted to EarthVision 2026 @ CVPR. Under review.*

---

## Overview

This repository contains the code and results for a systematic efficiency analysis of the [YOLO11](https://github.com/ultralytics/ultralytics) model family on rooftop photovoltaic (PV) detection in Madagascar. We study how **model size**, **dataset fraction**, and **input resolution** jointly affect detection efficiency in a data-scarce Earth observation setting.

**Key finding:** the smallest model (YOLO11-N, 2.6M parameters) achieves both the highest absolute mAP₅₀ (0.617) *and* a **24× efficiency advantage** over the largest variant (YOLO11-X) — directly contradicting the standard scaling intuition.

<p align="center">
  <img src="img/overparameterization.png" width="48%" alt="Overparameterization ratio vs mAP50"/>
  &nbsp;
  <img src="img/pareto-efficiency.png" width="48%" alt="Pareto frontier accuracy vs FPS"/>
</p>

*Left: mAP₅₀ as a function of the overparameterization ratio ρ = params/N_train, ranging from ~300 (YOLO11-N, 100% data) to ~80,000 (YOLO11-X, 10% data). A negative log-linear trend confirms that higher overparameterization consistently predicts lower detection performance. Right: mAP₅₀ vs. inference speed (FPS) across all 38 experimental configurations — small high-resolution configurations lie at the apex of the Pareto frontier.*

---

## Repository structure

```
.
├── data/                       # Dataset splits
│   ├── train_images.json       # Training split (image paths + bounding boxes)
│   ├── val_images.json         # Validation split (image paths + bounding boxes)
│   └── test_images.json        # Test split (image paths + bounding boxes)
├── src/                         # Replication scripts
│   ├── scaling_law_study.py    # Main experiment runner
│   └── run_all_experiments.py  # Run all experiments
├── notebooks/
│   └── analysis.ipynb          # Results analysis and figures
├── results/
│   ├── results.csv             # Pre-computed results (38 runs)
│   ├── results.json            # Pre-computed results (38 runs)
│   └── results_zs.csv          # Results in zero-shot setting
│   └── results_zs.json         # Results in zero-shot setting
├── img/                        # Figures for this README
│   ├── overparameterization.png
│   └── pareto-efficiency.png
└── README.md
```

---

## Dataset

We use the **OpenStat Madagascar** dataset — a crowdsourced collection of drone imagery of rooftop PV installations across Madagascar, curated by MAIDI with support from the Lacuna Fund.

| | |
|---|---|
| **Images** | 8,977 drone images (after filtering) |
| **Annotations** | 130,500 solar objects |
| **Split** | 80% train / 10% val / 10% test |
| **Object size** | 64% of boxes have normalized area < 0.01 (small object task) |

**Download:** [OpenStat Madagascar dataset on Zenodo](https://zenodo.org/record/15120875) 

After downloading, set the path in `src/config.yaml`:

```yaml
dataset:
  root_dir: "/path/to/openstat_madagascar"
  yaml_file: "solar_panel_dataset.yaml"
```

---

## Reproducing the results

### Requirements

```bash
pip install ultralytics torch torchvision
```

Python ≥ 3.9 and a CUDA-capable GPU are recommended. The full grid was run on an NVIDIA A2 (16GB). Configurations at 1280px with large models (YOLO11-M/L/X) require more than 16GB and are excluded from the study.

### Running experiments

All replication scripts are in the `src/` folder.

**Single experiment:**
```bash
python src/scaling_law_study.py \
    --dataset_fraction 0.25 \
    --model_variant yolo11n.pt \
    --resolution 640
```

**Full grid (bash):**
```bash
for dataset in 0.1 0.25 0.5 1.0; do
    for model in yolo11n.pt yolo11s.pt yolo11m.pt yolo11l.pt yolo11x.pt; do
        for resolution in 416 640 1280; do
            python src/scaling_law_study.py \
                --dataset_fraction $dataset \
                --model_variant $model \
                --resolution $resolution
        done
    done
done
```

**Check progress:**
```bash
python src/scaling_law_study.py --show_progress
python src/scaling_law_study.py --list_combinations
```

> ⚠️ Running your own experiments will overwrite `results/results.csv`. Back it up first if you want to preserve the original results.

### Experimental grid

| Dimension | Values |
|---|---|
| Model variants | YOLO11-N, -S, -M, -L, -X |
| Dataset fractions | 10%, 25%, 50%, 100% |
| Input resolutions | 416px, 640px, 1280px |
| Total runs | 38 (out of 60 nominal — GPU memory constraints at 1280px) |

All runs use identical hyperparameters: 50 epochs, Adam optimizer (lr=1e-3), batch size 32 (8 at 1280px), COCO-pretrained initialization.

### Reproducing figures

Once experiments are complete (or using the pre-computed `results/results.csv`), open `notebooks/analysis.ipynb` and run all cells. All figures from the paper are generated there.

---

## Key results

| Model | Avg Efficiency | Max mAP₅₀ | Best config |
|---|---|---|---|
| YOLO11-N | **1.128** | **0.617** | 10% / 1280px |
| YOLO11-S | 0.300 | 0.597 | 25% / 640px |
| YOLO11-M | 0.135 | 0.553 | 50% / 640px |
| YOLO11-L | 0.104 | 0.532 | 100% / 416px |
| YOLO11-X | 0.046 | 0.533 | 100% / 416px |

*Efficiency = mAP₅₀ / model size (MB) × 10. Higher is better.*

**Resource allocation recommendation:** invest in resolution first, then in data volume, and select the smallest model consistent with task requirements.

---

## Citation

```bibtex
@inproceedings{anonymous2026isbigger,
  title     = {Is Bigger Always Better? Efficiency Analysis in Resource-Constrained Small Object Detection},
  author    = {Anonymous Submission},
  booktitle = {Submitted to Eartvision},
  year      = {2026},
  note      = {Under review}
}
```

---

## License

Code: [MIT License](LICENSE).  
Dataset: subject to the OpenStat Madagascar terms of use — see the [Zenodo page](https://zenodo.org/record/15120875).