# Figure assets

Drop one image per figure using the **basename** below (extension `.pdf`, `.png`, or `.jpg`). LaTeX will pick the first file that exists.

| File basename | Paper figure | Section |
|---------------|--------------|---------|
| `fig01_benchmark_flow` | Fig. 1 — End-to-end benchmark evaluation flow | III.A |
| `fig03_robustness_pareto` | Fig. 2 — General robustness Pareto | V.A |
| `fig04_following_distribution` | Fig. 3 — Following Score distribution (zero perm. switches) | V.C |
| `09_family_vs_severity_side_by_side_combined_sim` | Fig. 4 — Tracker family vs. occlusion severity | V.E |

Example:

```text
figures/09_family_vs_severity_side_by_side_combined_sim.png
```

Recompile `root.tex`; placeholders are replaced automatically when the file is present.
