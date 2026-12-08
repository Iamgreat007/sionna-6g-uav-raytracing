# 6G FR3 vs. 5G Urban UAV Ray-Tracing (NVIDIA Sionna RT)

A physics-grounded 3D electromagnetic ray-tracing study using **NVIDIA Sionna RT** to evaluate how urban canyon geometry impacts **3.5 GHz (5G Mid-Band)** vs. **12 GHz (6G Upper Mid-Band / FR3)** wireless links as a receiver climbs from street level (**1.5 m**) to UAV airspace (**50 m**).

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![NVIDIA Sionna](https://img.shields.io/badge/NVIDIA-Sionna%20RT-76B900?logo=nvidia&logoColor=white)
![Google Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## Visual Results

### 1. 3D Multipath Ray-Tracing & Coverage Sweep (1.5 m → 50 m)
Side-by-side 3D propagation renders in the Munich urban scene comparing 3.5 GHz and 12 GHz on a **locked color scale (`-130 dB` to `-65 dB`)** so attenuation differences remain directly comparable across frequencies and altitudes.

![3D Ray-Tracing Altitude Sweep](outputs/sionna_3d_sweep_3_5_vs_12GHz.gif)

### 2. 2D Radio Map Altitude Slice Sweep (1.5 m → 50 m)
Horizontal coverage slices centered on the TX/RX corridor (`250 m × 250 m`) moving upward with the receiver altitude, showing building shadowing dissolve once the UAV clears rooftop height.

![2D Coverage Heatmap Altitude Sweep](outputs/sionna_heatmap_sweep_3_5_vs_12GHz.gif)

### 3. Quantitative Channel Metrics vs. Altitude
Mean wideband path gain and RMS delay spread extracted from the complex channel impulse response (CIR) across all six altitudes.

![Path Gain and RMS Delay Spread vs Altitude](outputs/altitude_comparison.png)

---

## Key Findings

| Metric | 3.5 GHz (5G) | 12 GHz (6G FR3) | Takeaway |
| :--- | :---: | :---: | :--- |
| **Mean Path Gain (1.5 m – 50 m)** | `-71.4` to `-72.1 dB` | `-82.1` to `-82.8 dB` | Consistent **~10.7 dB** offset matching theoretical Friis scaling ($20\log_{10}(12/3.5) \approx 10.70\text{ dB}$). |
| **RMS Delay Spread at 1.5 m** | `~112 ns` | `~114 ns` | Dense urban-canyon reflections create heavy late-arriving multipath at street level. |
| **RMS Delay Spread at 50 m** | `~4 ns` | `~4 ns` | **~96% reduction** once above rooftop height, yielding a much wider coherence bandwidth. |

* **Link budget vs. channel cleanliness:** Moving to 12 GHz incurs a predictable ~10.7 dB free-space penalty under LOS beam tracking, plus sharper shadowing behind buildings.
* **Why aerial 6G links benefit:** Elevating the receiver above the surrounding roofline (35–50 m) strips away urban multipath, collapsing delay spread from >110 ns down to ~4 ns and drastically simplifying equalization for high-throughput UAV links.
* **Slant-range taper:** Above 35 m, both frequencies show a slight ~0.7 dB path-gain taper as the 3D slant distance from the 27 m rooftop base station increases.

---

## Simulation Setup

* **3D Scene:** Built-in Munich urban mesh (`sionna.rt.scene.munich`)
* **Transmitter (BS):** 8×2 planar MIMO array (`tr38901`, vertical polarization) at `[8.5, 21.0, 27.0]` m with beam-tracking (`tx.look_at(rx)`)
* **Receiver (UE / UAV):** Single-antenna vertical dipole at `[45.0, 90.0, z]` m, swept over `z ∈ {1.5, 10.0, 20.0, 35.0, 45.0, 50.0}` m
* **Ray Tracing:** `PathSolver` and `RadioMapSolver` with `max_depth=5`, `diffraction=True`, and `10^6` samples per TX

---

## Repository Structure

```text
.
├── README.md
├── *.ipynb                                      # Google Colab simulation & visualization notebook
└── outputs/
    ├── sionna_3d_sweep_3_5_vs_12GHz.gif         # Animated 3D ray-tracing comparison
    ├── sionna_heatmap_sweep_3_5_vs_12GHz.gif    # Animated 2D coverage slice comparison
    ├── altitude_comparison.png                  # Path Gain & RMS Delay Spread plots
    ├── 1.5m Height/
    │   ├── Heatmaps/
    │   └── Paths with heat maps/
    ├── 10m Height/
    ├── 20m Height/
    ├── 35m Height/
    ├── 45m Height/
    └── 50m Height/
