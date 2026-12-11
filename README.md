# Wireless Coverage Explorer

An interactive, single-page website for **ECE 441 – Wireless and Mobile Communications**. It shows how **carrier frequency**, the **propagation environment** and **random shadowing** affect received signal strength, coverage probability and cell radius. It compares **900 MHz** and **3.5 GHz** under three propagation models.

It is the interactive companion to the presentation *"Wireless Propagation and Cellular Coverage Analysis"*. It opens on the same parameters as the slides, so the first screen reproduces the presented results. The sliders let you explore what happens when those parameters change.

**Live demo:** https://claude.ai/artifact/C93BJBL8FZ57Qag1Aee9nq

---

## Features

- **Three propagation models**, one tab each: Free space, Log-distance, Shadowing & coverage
- **Live sliders** for frequency, path-loss exponent `n`, shadowing `σ`, transmit power, antenna gains and receiver sensitivity
- **Environment presets:** Free space, Suburban, Urban, Indoor
- **Analytical vs Monte Carlo** coverage curves (up to 20,000 trials per distance)
- **2D coverage heat map** (5 km × 5 km), shown side by side for both frequencies
- **Key figures update live:** path loss, cell radius, coverage %, fade margin
- **Reproducible randomness:** fixed seed 42, plus a "New random draw" button
- **"Slide defaults" button** to return to the presentation values at any time
- Works on phones, tablets and projectors; keyboard shortcuts **1 / 2 / 3** switch tabs

---

## The three cases

### 1 · Free space
Path loss when nothing blocks the signal (ITU-R P.525).

```
FSPL(d, f) = 20 log10(4π d f / c)
```

- Loss grows **20 dB per decade** of distance.
- The gap between two carriers is `20 log10(fB / fA)` at **every** distance: **11.80 dB** for 900 MHz vs 3.5 GHz.

**Shows:** both FSPL curves, the gap in dB, and the gap as a linear power ratio (≈ 15×).

### 2 · Log-distance
Real environments make loss grow faster than in free space.

```
PL(d) = PL(d0) + 10 · n · log10(d / d0),   d0 = 1 m
```

| Environment | n |
|---|---|
| Free space | 2.0 |
| Suburban | 3.0 |
| Urban | 3.5 |
| Indoor | 4.0 |

**Shows:** the four reference environments, plus your own `n` at both frequencies. Also shows the extra loss the environment adds and the slope in dB per decade.

### 3 · Shadowing & coverage
Buildings and terrain add a random component, so coverage becomes a **probability**.

```
PL_total = PL + X,          X ~ N(0, σ²)                (log-normal shadowing)
Pr       = Pt + Gt + Gr − PL_total                      (link budget)
Pcov(d)  = Φ( (Pr,mean(d) − Pmin) / σ )                 (analytical)
Pcov,MC  = (1/N) Σ I(Pr ≥ Pmin)                         (Monte Carlo)
```

This tab has three views:

| View | What it shows |
|---|---|
| **Received power** | Mean power, one random shadowing realisation, and the sensitivity line |
| **Coverage probability** | Analytical curve (line) vs Monte Carlo (circles), and the largest gap between them |
| **2D coverage map** | Heat map around the base station, with a white outline where `Pr ≥ Pmin` and the % of area covered |

**Key figures:** mean cell radius, coverage at the probe distance, and the fade margin for 90% / 95% edge reliability (`1.28σ` / `1.645σ`).

---

## Default parameters (slide values)

| Parameter | Value |
|---|---|
| Carrier frequencies | 900 MHz, 3.5 GHz |
| Transmit power Pt | 30 dBm (1 W) |
| Antenna gains Gt, Gr | 0 dBi |
| Receiver sensitivity Pmin | −100 dBm |
| Reference distance d0 | 1 m |
| Distance range | 10 m – 5 km (150 log-spaced points) |
| Environment | Urban: n = 3.5, σ = 8 dB |
| Monte Carlo trials | 20,000 per distance |
| Random seed | 42 |
| 2D map | 250 × 250 cells over 5 km × 5 km |

## Validation against the slides

With the defaults, the website reproduces the presented results:

| Quantity | 900 MHz | 3.5 GHz |
|---|---|---|
| FSPL at 1 km | 91.53 dB | 103.32 dB |
| Frequency penalty | — | +11.80 dB |
| Mean urban cell radius | ≈ 651 m | ≈ 300 m |
| Coverage at 500 m | 69.19% | 16.52% |
| Coverage at 1 km | 20.73% | 1.10% |
| Fade margin 90% / 95% | 10.3 / 13.2 dB | 10.3 / 13.2 dB |
| Max analytical vs Monte Carlo gap | ≈ 0.7% | ≈ 0.7% |

> The site uses its own JavaScript random generator, not NumPy's. Individual random draws therefore differ from the Python simulation, while the statistics (coverage %, Monte Carlo agreement) match.

---

## How to use it

1. Open the link, or open `coverage-explorer.html` in any modern browser. No installation or internet connection is needed, apart from loading the fonts.
2. Choose a case with the tabs at the top, or press **1**, **2** or **3**.
3. Move the sliders or click an environment preset. Charts and figures update instantly.
4. Drag **Probe distance** to read values at a specific point (the dotted line on the chart).
5. Click **Slide defaults** to return to the presentation values.

### Suggested live demos
- **Frequency penalty:** on tab 1, move Frequency B and watch the gap follow `20 log10(fB / fA)`.
- **Environment dominates:** on tab 2, drag `n` from 2 to 4. Loss at 1 km rises by 60 dB, far more than the 11.8 dB frequency gap.
- **Why fade margin matters:** on tab 3, set `σ` to 0. Coverage becomes a sharp step and the map becomes a perfect circle. Raise `σ` and the cell edge breaks into patches.
- **Closing the gap:** on tab 3, raise Gt by about 12 dBi. The 3.5 GHz radius approaches the 900 MHz one, which is the idea behind Massive MIMO.

---

## Technical details

- **One file:** `coverage-explorer.html`, with plain HTML, CSS and JavaScript. No frameworks, build step or server.
- **Charts:** hand-drawn SVG, resized with `ResizeObserver`.
- **2D map:** HTML canvas, one shadowing sample per cell, with the same samples for both frequencies so they are comparable.
- **Randomness:** seeded `mulberry32` generator with the Box–Muller transform. Samples stay fixed while sliders move, so changing `σ` scales the same pattern.
- **Φ (normal CDF):** polynomial approximation (Abramowitz & Stegun 26.2.17, error < 1e-7).
- **Settings memory:** the last-used values are saved in the browser's `localStorage`.

### Code map

| Section | Purpose |
|---|---|
| `/* physics */` | FSPL, log-distance, link budget, cell radius, coverage probability |
| `/* seeded randomness */` | Random generator, Gaussian samples, Monte Carlo |
| `/* controls */` | Slider definitions and ranges |
| `/* chart */` | SVG chart drawing |
| `/* 2D map */` | Heat map and colour scale |
| `/* render */` | What each tab and view shows |
| `/* events */` | Slider, button, tab and keyboard handling |

---

## Scope and limitations

Like the underlying study, the website models **large-scale effects only**:

- Shadowing is independent per point; real shadowing is **spatially correlated**.
- There is **no small-scale fading** (Rayleigh/Rician).
- There is **a single cell**: no co-channel interference (SINR), handover or beamforming.
- Long-distance results for `n = 4` (Indoor) are extrapolations for comparison only.

---

## References

1. ITU-R Recommendation P.525-5, *Calculation of free-space attenuation*, ITU, 2024.
2. T. S. Rappaport, *Wireless Communications: Principles and Practice*, 2nd ed., Prentice Hall, 2002.
3. A. Goldsmith, *Wireless Communications*, Cambridge University Press, 2005.
4. MathWorks Documentation, *Free Space Path Loss (fspl)*.

---

*ECE 441 – Wireless and Mobile Communications · Faculty of Engineering, Communications and Electronics Engineering Department.*
