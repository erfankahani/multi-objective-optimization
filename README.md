# Multi-Objective Truss Optimization — NSGA-II · AHP · TOPSIS

**System Analysis course project · Erfan Kahani**

This project chooses the steel section for each member of a **14-member 2D truss**, balancing **cost** against **stiffness**. It combines a hand-written **finite-element solver**, a **genetic algorithm** (NSGA-II) and two **multi-criteria decision-making** methods (AHP and TOPSIS).

![Truss geometry](images/truss_geometry.png)

## Workflow

| Step | Task | Method |
|---|---|---|
| 1 | Geometry: 12 m × 3 m truss, 8 nodes, 14 members, pin and roller supports, 170 kN load | — |
| 2 | Structural analysis and validation | **Direct stiffness method** (NumPy, from scratch) |
| 3 | Catalog of 12 discrete steel sections (area and cost per meter) | — |
| 4 | Objective function: cost + stress penalty, deflection at mid-span | Stiffness solver + penalty (σ_allow = 240 MPa) |
| 5 | Pareto front of cost vs. deflection | **NSGA-II** (`pymoo`, population 80, 50 generations) |
| 6 | Weights for 4 criteria: cost, deflection, constructability, repetition | **AHP** (consistency ratio CR = 0.026) |
| 7 | Final selection and sensitivity analysis | **TOPSIS** |

## Highlights

- **Validated solver:** support reactions of 85 + 85 kN balance the 170 kN load, with the bottom chord in tension and the top chord in compression.
- **Pareto front:** 80 non-dominated designs, from about 1,160 in cost with 21 mm deflection to about 5,270 with 5.1 mm.
- **AHP weights:** cost 0.42 · constructability 0.27 · repetition 0.19 · deflection 0.12, with consistent judgments (CR < 0.10).
- **TOPSIS winner:** a low-cost, buildable design (cost ≈ 1,867, deflection ≈ 13.0 mm, closeness 0.794).
- **Sensitivity:** when the deflection weight is doubled, the choice shifts to a stiffer design (cost ≈ 2,449, deflection ≈ 9.8 mm). The most expensive design ranks last in both cases.

*The NSGA-II results were produced with `pymoo 0.6.2` and `seed=1`.*

## Repository Structure

```
├── truss_optimization.ipynb   # Full workflow, Steps 1–7
├── images/
│   └── truss_geometry.png
├── reports/
│   ├── Phase1_Report.pdf      # Phase 1 report (Persian)
│   └── Final_Report.pdf       # Final report (Persian)
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook truss_optimization.ipynb
```

Run all cells from top to bottom. The NSGA-II step takes a few seconds.
