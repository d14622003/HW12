# Week 12 Homework: ARIA v8.0 The Classification Engine

**Student:** 陳冠嘉  
**Course:** 遙測與空間資訊之分析與應用  
**Case Study:** 秀林 / 太魯閣震後土地覆蓋分類  
**Main notebook:** `scripts/Week12_ARIA_v80_陳冠嘉.ipynb`

## Abstract

This homework upgrades ARIA from threshold-based change detection to a classification workflow. Using a post-earthquake Sentinel-2 scene over Xiulin / Taroko, the notebook performs K-means clustering, Random Forest supervised classification, internal accuracy assessment, and independent comparison against the SWCB landslide inventory. The final workflow follows the Week12 exercise pattern as closely as possible and writes all deliverables into `HW12/output`.

## Folder Structure

```text
HW12/
├── .env
├── .gitignore
├── Homework-Week12.md
├── README.md
├── requirements.txt
├── data/
│   ├── 20240802新生崩塌地.kml
│   └── week12_taroko_roi.kml
├── output/
│   ├── ai_classification_report.csv
│   ├── analysis_summary.json
│   ├── classification_report.csv
│   ├── class_area_stats.csv
│   ├── confusion_matrix.png
│   ├── kmeans_classification.png
│   ├── kmeans_cluster_spectra.png
│   ├── kmeans_cluster_summary.csv
│   ├── kmeans_vs_rf_comparison.png
│   ├── rf_accuracy_metrics.csv
│   ├── rf_classification.png
│   ├── rf_feature_importance.png
│   ├── roi_training_summary.csv
│   ├── scene_reference.png
│   ├── swcb_overlap_metrics.csv
│   └── swcb_overlay.png
└── scripts/
    └── Week12_ARIA_v80_陳冠嘉.ipynb
```

## Study Area and Data Strategy

- **Study area BBOX:** `121.40, 24.10, 121.80, 24.25`
- **Sensor:** Sentinel-2 L2A
- **Selected scene:** `S2B_MSIL2A_20240802T022529_R046_T51QUG_20240805T144534`
- **Selected scene date:** `2024-08-02`
- **Search strategy:** progressive STAC search, matching the Week12 exercise logic
- **Why this scene:** it aligns with the SWCB reference inventory date and still leaves only `5.01%` residual cloud after SCL masking inside the study area

Bands used in the notebook:

- `B02`, `B03`, `B04`, `B08`, `B11`, `B12`
- `SCL` for cloud and shadow masking

## Workflow Summary

### Task 1: K-means Unsupervised Classification

The notebook reshapes the six-band Sentinel-2 stack into a pixel feature matrix, removes invalid pixels, then applies:

- `KMeans(n_clusters=5, random_state=42, n_init=10)`
- random subsampling for fitting to keep runtime stable
- full-scene prediction back to a 2D classification map

Outputs:

- `output/kmeans_classification.png`
- `output/kmeans_cluster_spectra.png`
- `output/kmeans_cluster_summary.csv`

Interpretation highlights:

- Forest has the strongest NIR response and highest NDVI.
- Water is spectrally darkest overall.
- Bare/Landslide absorbs both fresh scars and exposed riverbed sediment, which becomes important in Task 3.

### Task 2: Random Forest Supervised Classification

Following the Week12 exercise pattern, the notebook builds polygon-based training areas, writes them to `data/week12_taroko_roi.kml`, rasterizes the ROIs, then filters training pixels with simple spectral purity rules before training:

- `RandomForestClassifier(n_estimators=200, max_features="sqrt", random_state=42, oob_score=True, n_jobs=-1)`

Outputs:

- `output/rf_classification.png`
- `output/rf_feature_importance.png`
- `output/kmeans_vs_rf_comparison.png`
- `output/roi_training_summary.csv`

Training sample counts after purity filtering:

- Water: `77,025`
- Forest: `59,268`
- Cropland: `2,426`
- Bare/Landslide: `13,577`
- Built-up: `2,490`

### Task 3: Accuracy Assessment and SWCB Validation

Internal validation uses the held-out test split and OOB score. External validation compares the Random Forest `Bare/Landslide` class against the official SWCB KML inventory.

Internal metrics:

- Test Accuracy: `0.9821`
- OOB Accuracy: `0.9818`
- Cohen's Kappa: `0.9700`
- Macro F1: `0.8202`
- Weighted F1: `0.9804`
- Macro-Weighted F1 Gap: `0.1602`

External SWCB overlap metrics:

- SWCB polygons intersecting study area: `212`
- SWCB landslide pixels: `3,309`
- RF Bare/Landslide pixels: `255,174`
- Recall: `0.5793`
- Precision: `0.0075`
- IoU: `0.0075`
- FN west-half pixels: `503`
- FN east-half pixels: `889`

Outputs:

- `output/confusion_matrix.png`
- `output/classification_report.csv`
- `output/rf_accuracy_metrics.csv`
- `output/swcb_overlay.png`
- `output/swcb_overlap_metrics.csv`

Discussion:

The internal Random Forest metrics are strong, but the SWCB overlap is conservative because the homework class `Bare/Landslide` is a broad land-cover category. It captures exposed riverbed, sediment bars, and fresh scars, while the SWCB file is an event inventory of mapped landslide polygons. The mismatch is informative rather than accidental.

### Task 4: AI Classification Report

The notebook computes per-class area statistics and then writes:

- a structured Chinese prompt
- an LLM-style classification briefing
- a human critical evaluation paragraph

Outputs:

- `output/class_area_stats.csv`
- `output/ai_classification_report.csv`
- `output/analysis_summary.json`

Final mapped area statistics:

| Class | Area (ha) | Share |
|------|---------:|------:|
| Water | 15,693.04 | 23.75% |
| Forest | 36,780.24 | 55.67% |
| Cropland | 3,092.32 | 4.68% |
| Bare/Landslide | 10,206.96 | 15.45% |
| Built-up | 184.24 | 0.28% |

## AI Diagnostic Log

The file `output/ai_classification_report.csv` stores the full Week12 AI report package:

- `Prompt`: the exact Chinese prompt with scene metrics and area statistics
- `AI response`: a 300-500 word commander-style summary
- `Critical evaluation`: one paragraph explaining what the AI got right and what still needs human interpretation

Main diagnostic conclusion:

- The AI summary correctly identified forest as the dominant class and recognized the ambiguity of `Bare/Landslide`.
- The AI did not hallucinate strong external agreement.
- The human evaluation adds an essential caution: class 3 is a spectral land-cover class, not a one-to-one SWCB event polygon class.

## How To Run

Use the requested conda environment:

```powershell
cd "D:\Nitro\桌面\遙測與空間資訊之分析與應用\HW\HW12"
C:\Users\Nitro\miniconda3\envs\codex\python.exe -m jupyter lab
```

Then open:

```text
scripts/Week12_ARIA_v80_陳冠嘉.ipynb
```

Run all cells. The notebook:

- performs the STAC search
- loads Sentinel-2 data
- masks clouds using `SCL`
- generates K-means and Random Forest outputs
- performs SWCB overlay analysis
- writes every deliverable to `output/`

## Submission Checklist

- `scripts/Week12_ARIA_v80_陳冠嘉.ipynb`
- Captain's Log markdown before each code block
- `README.md`
- `requirements.txt`
- `.env`
- required output files:
  - `kmeans_classification.png`
  - `rf_classification.png`
  - `confusion_matrix.png`
  - `swcb_overlay.png`
  - `class_area_stats.csv`

## Notes

- The workflow stays close to `Exercise/week12/Week12-Student.ipynb`.
- The Taroko training ROIs were rebuilt for this homework study area rather than reused from the in-class exercise area.
- The notebook is intentionally self-contained: all required logic is inside the `.ipynb`, and intermediate helper scripts were removed after final generation.
