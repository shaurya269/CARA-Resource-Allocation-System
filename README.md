# CARA — Channel-Aware Resource Allocation System

> **Patent-pending research project** on AI-assisted dynamic spectrum and channel resource allocation for vehicular networks (V2V / V2X).

---

## Overview

CARA (Channel-Aware Resource Allocation) is a machine-learning-augmented framework for allocating communication channels across vehicles in a dense vehicular network. It combines:

- **Sweep-line spatial proximity detection** to identify candidate V2V communication links efficiently
- **Greedy baseline scheduling** for fast channel assignment
- **Random Forest throughput prediction** (pre-trained ML model) to estimate per-link quality
- **CARA scoring** — a composite utility function that penalises uncertainty (σ), channel load entropy, and interference — to select the best channel per link
- **SINR-based ground-truth baseline** for comparative evaluation

The system is evaluated on a 1 000-vehicle synthetic dataset across 27 network features including position, signal strength, slice type, congestion level, and weather.

---

## Repository Structure

```
CARA-Resource-Allocation-System/
│
├── notebooks/
│   ├── CANARA_main.ipynb                  # ✅ Primary notebook — full CARA pipeline
│   ├── RF_greedy_sweepline_baseline.ipynb # Earlier RF + greedy sweep baseline
│   └── RF_greedy_sweepline_CARA.ipynb     # Intermediate: CARA scoring added to baseline
│
├── data/
│   └── vehicle_network_dataset.csv        # 1 000-vehicle synthetic network dataset (27 features)
│
├── models/
│   └── rf_throughput_model.pkl            # Pre-trained Random Forest throughput predictor
│
├── diagrams/
│   └── vehicular_channel_architecture.svg # System architecture diagram
│
├── requirements.txt
└── README.md
```

---

## Notebooks — What Each Does

| Notebook | Date | Purpose |
|---|---|---|
| `CANARA_main.ipynb` | Mar 6 2026 | **Start here.** Full pipeline: EDA → sweep-line → greedy → CARA allocation → SINR baseline → gain analysis |
| `RF_greedy_sweepline_baseline.ipynb` | Jan 29 2026 | Baseline: RF predictions + greedy channel assignment, no CARA scoring |
| `RF_greedy_sweepline_CARA.ipynb` | Jan 29 2026 | Adds CARA utility scoring and Wilcoxon significance test to baseline |

---

## Dataset

**`vehicle_network_dataset.csv`** — 1 000 rows × 27 columns

Key features include:

| Column | Description |
|---|---|
| `Vehicle_ID`, `Vehicle_Type` | Identity and type of vehicle |
| `Position_X`, `Position_Y` | Spatial coordinates (metres) |
| `Speed (km/h)`, `Vehicle_Mobility_Index` | Mobility characteristics |
| `Signal_Strength (dBm)` | Received signal level |
| `Slice_Type`, `Slice_ID` | Network slice assignment |
| `Throughput (Mbps)` | Observed throughput (target variable) |
| `Scheduling_Algorithm` | Algorithm used for scheduling |
| `Congestion_Level`, `Traffic_Density` | Network load indicators |
| `Weather_Condition` | Environmental context |

---

## Methodology

```
Vehicle Dataset
      │
      ▼
 Sweep-Line Algorithm  ──►  Candidate V2V Links
      │
      ▼
 RF Throughput Model   ──►  Predicted Throughput per Link
      │
      ▼
 CARA Scoring          ──►  Utility = f(pred_thr, σ, entropy, interference)
      │
      ▼
 Channel Assignment    ──►  Optimised Allocation
      │
      ▼
 SINR Baseline         ──►  Comparison & Gain Analysis
```

**CARA Utility Function:**
```
U(link) = pred_throughput  −  α·σ  −  β·entropy(channel_load)  −  λ·channel_load
```
where α=0.6, β=0.4, λ=0.15

---

## Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Running

1. Clone this repository
2. Place `vehicle_network_dataset.csv` and `rf_throughput_model.pkl` in `/content/` (if using Google Colab) or update `DATA_PATH` / `PKL_PATH` at the top of `CANARA_main.ipynb`
3. Open `notebooks/CANARA_main.ipynb` and run all cells

> **Recommended environment:** Google Colab (the path constants at the top of the main notebook default to `/content/`)

---

## Requirements

See `requirements.txt`. Core dependencies:

- `numpy`, `pandas` — data handling
- `scikit-learn`, `joblib` — ML model loading and prediction
- `matplotlib`, `seaborn` — visualisation
- `scipy` — statistical testing (Wilcoxon)

---

## Status

🔒 **Patent Published** — Core algorithmic contributions are under patent protection.

---

## Author

**Shaurya** — Research project, 2025–2026
