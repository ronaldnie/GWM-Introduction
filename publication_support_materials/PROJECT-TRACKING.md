# Project tracking table

Weekly GWM series tracker. Last updated: Jan 1, 2027.

Naming: `PRJ-<MAJOR>-<MINOR>-W<n>` (W0 = introduction/demo).
MAJOR families: GWM introduction, AGT agentic tool, UCA use case A,
UCB use case B, SMD strong-motion duration, PSD power spectral
density, DRS design response spectrum library.
Example: `PRJ-UCB-CEUS-W8` = use case B, CEUS case, Week 8.

## Weekly series

| Project | Week | Date | Description | Link | Status |
|---|---|---|---|---|---|
| PRJ-GWM-INTRO-W0 | W0 | Dec 5–6, 2026 | GWM interactive demonstration and introduction | [Introduction](https://ronaldnie.github.io/GWM-Introduction/) | Live, posted |
| PRJ-AGT-UCA-W1 | W1 | Wed Dec 23, 2026 | GWM as an agentic tool: response-spectrum matching from a phone (use case A) | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-a/) | Live, posted |
| PRJ-UCA-WUS-W2 | W2 | Wed Dec 30, 2026 | Use case A, WUS M6.5/R30 km spectrum, PGA 0.3 g, 30/30 converged | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-a-wus-m67/) | Live, posted Dec 30, 2026 |
| PRJ-UCA-CEUS-W3 | W3 | Wed Jan 6, 2027 | Use case A, CEUS M6.5/R30 km equivalent bin, PGA 0.3 g, 26/30 converged | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-a-ceus-m67/) | Live; post scheduled |
| PRJ-UCA-CEUSSEEDS-W4 | W4 | Wed Jan 13, 2027 | Use case A, CEUS seeds (pool-28), same spectrum, 29/30 converged | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-a-ceus-m67-w4/) | Live; post scheduled |
| PRJ-UCB-RG160-W5 | W5 | Wed Jan 20, 2027 | Use case B strategy/procedure on RG 1.60, precursor-retained, 10/10 converged | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-b-rg160-w5/) | Live; post scheduled |
| PRJ-SMD-WINDOW-W6 | W6 | Wed Jan 27, 2027 | Strong-motion duration: estimating the window that carries the power | [Details](https://ronaldnie.github.io/GWM-Introduction/strong-motion-duration-w6/) | Live; post scheduled |
| PRJ-PSD-SMOOTHING-W7 | W7 | Wed Feb 3, 2027 | PSD smoothing: ±20% arithmetic-averaging bias near ZPA vs pre-binned log–log spline | [Details](https://ronaldnie.github.io/GWM-Introduction/psd-smoothing-w7/) | Live; post scheduled |
| PRJ-UCB-CEUS-W8 | W8 | Wed Feb 10, 2027 | Use case B on all 20 CEUS seeds: spectrum 20/20, practical parity 20/20 | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-b-ceus-w8/) | Live; post scheduled |
| PRJ-UCB-TECH-W9 | W9 | Wed Feb 17, 2027 | Use case B technical note: current state of the technical details, equation-heavy, standalone implementable; may be enhanced in the future | [Details](https://ronaldnie.github.io/GWM-Introduction/use-case-b-technical-bases-w9/) | Live; post scheduled |
| PRJ-UCB-WUS-W10 | W10 | Wed Feb 24, 2027 | Use case B on WUS seeds/target (W2 spectrum), pairing with W8 CEUS around the W9 technical note | — planned `use-case-b-wus-w10/` | Planned; not built |
| PRJ-PSD-DRS-W11 | W11 | Wed Mar 3, 2027 | DRS-compatible PSD by inverse random vibration theory (RVT) | — planned `drs-psd-rvt-w11/` | Planned; method implemented/benchmarked, cap + floor decision pending |
| PRJ-DRS-INDEX-W12 | W12 | Wed Mar 10, 2027 | Publicly available DRS library index: U.S. nuclear (38 spectra) + non-nuclear (79) = 117 spectra, categories plotted separately | — planned `drs-library-w12/` | Package ready; not uploaded/posted/scheduled |
| PRJ-UCA-ROBUSTNESS-W13 | W13 | Wed Mar 17, 2027 | Use case A robustness capstone: Nyquist-frequency cap, gamma = 0.80 candidate, selective low-frequency FAS pre-conditioning, ZPA flip 1.05× true ZPA | — planned `use-case-a-robustness-w13/` | Planned; not built |

## Standing projects

| Project | Description | Status |
|---|---|---|
| PRJ-PSD-DRS | DRS-compatible PSD by inverse RVT | Implemented and benchmarked; scheduled as W11; cap + floor decision pending |
| PRJ-SMD-PAPER | Strong-motion-duration journal manuscript | Prepared, not submitted; deprioritized in favor of these pages |

## Notes

- All GWM LinkedIn posts are Wednesdays 8:30 AM Eastern.
- New pages are held until lessons from earlier posted weeks are in,
  to avoid unnecessary rework cycles.
- Work by Jiro Muse, guided and reviewed by Jinsuo Nie.
  Personal-capacity work; no employer endorsement.
