# Greedy Wavelet Method (GWM) Week 7: Power Spectral Density (PSD) Smoothing — A Cubic Spline in Log–Log Space

Weekly series: Week 7, Wednesday, February 3, 2027.

Work by Jiro Muse, guided and reviewed by Jinsuo Nie.

Industry-standard ±20% arithmetic power spectral density (PSD) averaging is biased where the target PSD falls steeply (defined central and eastern United States (CEUS) case, record sequence number (RSN) 1771: apparent 2.0–2.3× target above 80 Hz). A cubic smoothing spline of log PSD versus log frequency estimates the trend without that bias and indicates deficiency near the zero-period acceleration (ZPA) instead. The page compares the two methods, explains the pre-binned log–log spline in plain language with RSN1771 intermediate results (raw ordinates, bin means, corrected means, spline and target ratio), and states validation and limitations; other estimators appear only in their testing roles. Computation for RSN1771 (1,312 ordinates): 2.15 ms per pre-binned-spline estimate versus 0.092 ms for arithmetic averaging — about 23×, but only 2.05 ms more.

## Contents

- `index.html` — web page with native MathML equations and five figures
- `assets/` — figures used by the page

Code (GitHub): https://github.com/NRC-Research/GWM · Introduction (GitHub): https://ronaldnie.github.io/GWM-Introduction/

Posted in a personal capacity; views are my own.
