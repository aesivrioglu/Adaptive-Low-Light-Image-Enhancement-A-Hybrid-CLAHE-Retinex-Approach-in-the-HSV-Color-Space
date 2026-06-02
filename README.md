# Adaptive Low-Light Image Enhancement: A Hybrid CLAHE–Retinex Approach in the HSV Color Space

Term project for the **Digital Image Processing** course (2026).

This repository implements and evaluates a lightweight hybrid low-light image
enhancement pipeline that fuses **Contrast-Limited Adaptive Histogram
Equalization (CLAHE)** and **Single-Scale Retinex (SSR)** on the Value (V)
channel of the HSV color space, using an **adaptive, luminance-driven fusion
weight** α. The method is compared against two classical baselines — Global
Histogram Equalization (GHE) and Gamma Correction — using full-reference
(PSNR, SSIM) and no-reference (NIQE) metrics.

## Method overview

```
RGB → HSV → split (H, S, V)
                 ├── CLAHE(V)         → V_CLAHE
                 └── SSR(V, σ)        → V_SSR
        V_out = α·V_CLAHE + (1−α)·V_SSR,   α = α_min + (α_max−α_min)·(mean(V)/255)
RGB ← HSV ← merge (H, S, V_out)
```

The adaptive weight pushes dark scenes toward Retinex (dynamic-range
compression) and brighter scenes toward CLAHE (local detail without halos).
The range `[α_min, α_max] = [0.5, 0.75]` was chosen from a fusion-weight sweep.

## Results (summary)

**Full-reference, synthetically degraded Kodak (N = 24):**

| Method   | PSNR (dB) ↑ | SSIM ↑ |
|----------|-------------|--------|
| GHE      | 12.05       | 0.142  |
| Gamma    | 7.63        | 0.031  |
| CLAHE    | 11.07       | **0.160** |
| SSR      | 12.09       | 0.107  |
| **Proposed** | **12.30** | 0.144 |

**No-reference NIQE on real ExDark night images (N = 36, lower is better):**

| Method   | NIQE ↓ |
|----------|--------|
| Input    | 5.04   |
| GHE      | 5.14   |
| Gamma    | 7.45   |
| CLAHE    | **4.74** |
| SSR      | 4.84   |
| **Proposed** | **4.74** |

## Repository structure

```
.
├── Hybrid_CLAHE_Retinex.ipynb   # self-contained Colab notebook (reproduces everything)
├── paper/                       # IEEE LaTeX source + figures
│   ├── main.tex
│   └── figures/
├── results/                     # generated CSV tables
├── figures/                     # generated plots and visual panels
└── README.md
```

## How to reproduce

1. Open `Hybrid_CLAHE_Retinex.ipynb` in [Google Colab](https://colab.research.google.com/).
2. *Runtime → Run all*. The notebook automatically downloads the Kodak suite.
3. (Optional) For the real-world NIQE track, add ExDark frames via the Kaggle
   cell (Section 1b) or by uploading images into `real/`.
4. All tables and figures are written to `results/` and `figures/`, and zipped
   for download at the end.

### Datasets
- **Kodak Lossless True Color Image Suite** — 24 clean images, synthetically
  degraded (non-linear darkening + Poisson–Gaussian noise) for full-reference
  evaluation.
- **ExDark (Exclusively Dark)** — real night images for no-reference NIQE.
  Loh & Chan, *CVIU* 2019.

### Dependencies
`opencv-python`, `numpy`, `scipy`, `scikit-image`, `matplotlib`. NIQE uses
`pyiqa` when available, otherwise a built-in fallback.

## GenAI usage
Generative AI tools (Google Gemini, Anthropic Claude) were used to assist with
document structuring, drafting, and code organization. All content, including
the mathematical formulation and every reference, was reviewed and verified by
the author, who takes full responsibility for the work.

## License
MIT (code). Datasets retain their original licenses.
