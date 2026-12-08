---
layout: single
title: "A Wave Propagating in Free Space"
date: 2026-12-08 12:00:00 +0600
categories: [Computational Photonics, FDTD]
tags: [meep, fdtd, one-dimensional, plane-wave, free-space]
series: meep-fdtd
series_section: one-dimension
series_order: 1
description: "Build a one-dimensional Meep simulation of a 500 nm free-space wave across ten wavelengths, including unit conversion, PML boundaries, and a field plot."
mathjax: true
toc: true
toc_sticky: true
classes: wide
---

# A Wave Propagating in Free Space

**Problem:** A plane wave has a free-space wavelength $\lambda_0 = 500\text{ nm}$. Simulate it so that we can see $10$ periods of the wave.

## 1. Characteristic Length & Meep Frequency

First, choose a characteristic length:

$$a = 1\ \mu\text{m}$$

$$\therefore \lambda_{0_{\text{meep}}} = \frac{500 \times 10^{-9}}{1 \times 10^{-6}} = 5 \times 10^{-7 + 6} = 0.5$$

$$\therefore f_{\text{meep}} = \frac{a}{\lambda_{0_{\text{meep}}}} = \frac{1}{0.5} = 2$$

Since we need to simulate $10$ periods of the wave, we need $10$ times the wavelength:

* **Simulation domain length:** $0.5 \times 10$
* **$L_{\text{meep}}$:** $5\text{ Meep units}$

---

## 2. Simulation Run Time

Now, how long should our simulation run? Let's say we want to watch the plane wave travel from one side of the simulation domain to the other. How long should that take?

Since this is free space, the plane wave travels at speed $c$, and it has to travel $10$ wavelengths ($L = 5\ \mu\text{m}$):

$$L = cT$$

$$T = \frac{L}{c} = \frac{5\ \mu\text{m}}{3 \times 10^8\text{ m s}^{-1}} = \frac{5 \times 10^{-6}}{3 \times 10^8\text{ m s}^{-1}} = 1.667 \times 10^{-14}\text{ s} = 16.67 \times 10^{-15}\text{ s}$$

$$\mathbf{T = 16.67\text{ fs}}$$

Converting to Meep time units:

$$\therefore T_{\text{meep}} = T \div \frac{a}{c} = 16.67 \times 10^{-15} \div \frac{10^{-6}}{3 \times 10^8} = \mathbf{5\text{ Meep time units}}$$

---

## 3. Resolution & Parameter Summary

For spatial resolution $R$:

$$R > 8 \times \frac{a}{\lambda} = 8 \times \frac{1\ \mu\text{m}}{0.5\ \mu\text{m}}$$

$$\mathbf{R = 16}$$

| Physical Parameters | Meep Simulation Parameters |
| --- | --- |
| $a = 1\ \mu\text{m}$ | $f_{\text{meep}} = 2$ |
| $\lambda_0 = 500\text{ nm}$ | $T_{\text{meep}} = 5$ |
| $L = 5\ \mu\text{m}$ | $L_{\text{meep}} = 5$ |
| $T = 16.67\text{ fs}$ | $R = 16$ |

---

## 4. Meep Code Structure

* **Simulation cell:** `Vector3(0, 0, L_meep + 2*dpml)` — *our problem is 1D with desired simulation domain length `L_meep`; the PML sits inside the cell, so we add its thickness on both ends*
* **Geometry:** None (free space)
* **Source:** Continuous source *(built-in Meep function)*, component `Ex` (transverse to the propagation direction `z`), placed at the left edge of the `L_meep` region
* **Boundary:** PML at both ends, so the wave is absorbed instead of reflecting
* **Resolution:** `16`

```python
import meep as mp
import numpy as np
import matplotlib.pyplot as plt

# ---------- physical -> Meep units (a = 1 μm, c = 1) ----------
lam_meep   = 0.5                  # 500 nm / 1 μm
f_meep     = 1 / lam_meep         # = 2
L_meep     = 10 * lam_meep        # = 5  (10 wavelengths)
T_meep     = L_meep               # = 5  (since c = 1, T = L/c)
resolution = 16                   # 8 pixels per wavelength
dpml       = 1.0                  # PML thickness

# ---------- cell: 1D along z; PML sits INSIDE the cell, so add it on both ends ----------
cell_size = mp.Vector3(0, 0, L_meep + 2 * dpml)

# ---------- source: continuous wave at the left edge of the 5-unit region ----------
sources = [
    mp.Source(
        mp.ContinuousSource(frequency=f_meep),
        component=mp.Ex,                       # E-field transverse to z (propagation direction)
        center=mp.Vector3(0, 0, -L_meep / 2),
    )
]

geometry        = []                           # free space
boundary_layers = [mp.PML(dpml)]               # absorb the wave at both ends

sim = mp.Simulation(
    cell_size=cell_size,
    sources=sources,
    geometry=geometry,
    boundary_layers=boundary_layers,
    resolution=resolution,
    dimensions=1,
)

# Run until our desired run time, calculated to be 5 Meep units
sim.run(until=T_meep)
print("time steps taken:", sim.timestep())     # ≈ 160

# ---------- plot the field at t = 5 ----------
ex = sim.get_array(center=mp.Vector3(), size=cell_size, component=mp.Ex)
z  = np.linspace(-cell_size.z / 2, cell_size.z / 2, len(ex))

plt.plot(z, ex)
plt.axvspan(-L_meep/2 - dpml, -L_meep/2, color="gray", alpha=0.3)   # PML (left)
plt.axvspan( L_meep/2,  L_meep/2 + dpml, color="gray", alpha=0.3)   # PML (right)
plt.xlabel("z (Meep units, a = 1 μm)")
plt.ylabel("Ex")
plt.title("Plane wave in free space at t = 5")
plt.show()
```
{: .meep-code}

---

## 5. Time Step Calculation

$$\Delta t = \frac{S}{R} \times \frac{a}{c} = \frac{0.5}{16} \times \frac{1 \times 10^{-6}}{3 \times 10^8} = \frac{1}{32} \times 0.33 \times 10^{-14} = 0.104\text{ fs}$$

$$\text{Number of time steps} = \frac{16.67}{0.104} \approx 160$$

---