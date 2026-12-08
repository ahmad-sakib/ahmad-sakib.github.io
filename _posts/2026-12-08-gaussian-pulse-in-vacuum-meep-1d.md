---
layout: single
title: "Gaussian Pulse in Vacuum: A First MEEP 1D Simulation"
date: 2026-12-08 13:00:00 +0600
categories: [Computational Photonics, FDTD]
tags: [meep, fdtd, 1d, gaussian-pulse, vacuum, python, yee-grid]
series: meep-fdtd
series_section: one-dimension
series_order: 1
description: "Learn to launch and observe a Gaussian electromagnetic pulse in one-dimensional vacuum using PyMeep."
mathjax: true
toc: true
toc_sticky: true
classes: wide
---

This is the first practical tutorial in the **MEEP in One Dimension** section. We will launch a broadband Gaussian electromagnetic pulse into vacuum, observe it propagate in both directions, and extract the electric field as a function of position.

The model is deliberately simple. It is not intended to include a material interface or absorber. Instead, it focuses on the essential one-dimensional MEEP workflow:

1. define the normalized computational domain;
2. specify vacuum as the default medium;
3. add a Gaussian electric-field source;
4. apply absorbing boundaries;
5. advance the FDTD solution in time; and
6. record and visualize the field.

## 1. Physical model

Consider electromagnetic propagation along the $x$ axis in vacuum. Suppose the electric field is polarized along $z$ and the magnetic field is polarized along $y$:

$$
\mathbf{E}=E_z(x,t)\,\hat{\mathbf{z}},
\qquad
\mathbf{H}=H_y(x,t)\,\hat{\mathbf{y}}.
$$

In vacuum, the electric field satisfies the one-dimensional wave equation

$$
\frac{\partial^2 E_z}{\partial x^2}
=
\frac{1}{c^2}\frac{\partial^2 E_z}{\partial t^2},
$$

where $c$ is the speed of light in vacuum.

MEEP uses normalized units. We choose

$$
a=1
$$

as the characteristic length unit. Consequently,

$$
c=1,
$$
and one MEEP time unit is the time required for light to travel one MEEP length unit.

See [Units in MEEP](/notes/units-in-meep/) for the conversion between MEEP and physical units.

## 2. Create the computational domain

Start by creating a Python script or Jupyter notebook and import the required packages:

```python
import meep as mp
import numpy as np
import matplotlib.pyplot as plt
```

The computational domain extends from $x=-8$ to $x=8$:

```python
cell = mp.Vector3(16, 0, 0)
resolution = 20
```

Here:

- `16` is the length of the cell in MEEP units;
- `resolution=20` places 20 grid points in every MEEP length unit;
- the zero-valued $y$ and $z$ components select a one-dimensional simulation.

The grid therefore contains approximately

$$
16\times20=320
$$

spatial points. The exact number can differ by one or two points because of the Yee grid and boundary placement.

## 3. Define a Gaussian source

A Gaussian source is broadband rather than perfectly monochromatic. Its `frequency` parameter specifies the center frequency, while `fwidth` specifies the approximate spectral width.

```python
sources = [
    mp.Source(
        src=mp.GaussianSource(
            frequency=1.0,
            fwidth=0.4,
        ),
        component=mp.Ez,
        center=mp.Vector3(0, 0, 0),
    )
]
```

The source has:

- center frequency $f_0=1.0$;
- approximate frequency width $\Delta f=0.4$; and
- electric-field polarization $E_z$.

Because no `size` is specified, this is a point source on the $x=0$ grid. In a one-dimensional simulation it produces waves that propagate in both the positive and negative $x$ directions.

## 4. Add absorbing boundaries

A finite computational domain needs to prevent reflections from the left and right edges. For this example, place a 1-unit-thick Perfectly Matched Layer (PML) at every boundary:

```python
boundary_layers = [mp.PML(1.0)]
```

The PML is intended to absorb outward-propagating waves. It should not be placed directly against the structure or source that is being measured.

## 5. Construct the simulation

```python
sim = mp.Simulation(
    cell_size=cell,
    sources=sources,
    boundary_layers=boundary_layers,
    resolution=resolution,
    dimensions=1,
)
```

`dimensions=1` tells MEEP to solve the explicit one-dimensional arrangement of Maxwell's equations. The default material is vacuum, with $\varepsilon_r=1$ and $\mu_r=1$.

It is useful to display the default geometry and grid setup before running:

```python
sim.reset_meep()
```

Resetting is not required at the beginning of a new simulation and is mainly useful after changing or reusing a simulation object.

## 6. Run the simulation

The following code advances the simulation and records $E_z(x)$ at several times:

```python
snapshots = {}

# Record the initial field.
snapshots[0.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)

# Record the pulse after it has propagated for 10 time units.
sim.run(until=10)
snapshots[10.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)

# Continue to 20 time units.
sim.run(until=20)
snapshots[20.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)
```

The first call obtains the field at the beginning of the simulation. The next calls advance time to 10 and 20 MEEP time units, respectively.

For a simulation with $PML(1)$ on both sides, 20 time units is long enough to observe propagation but not so long that the pulse must be interpreted after interacting strongly with the absorbing boundaries.

## 7. Plot the result

The saved arrays contain one value for each spatial sample. Construct the corresponding position coordinate and plot the three snapshots:

```python
n = snapshots[0.0].size
x = np.linspace(-cell.x / 2, cell.x / 2, n)

plt.figure(figsize=(10, 5))

for time, ez in snapshots.items():
    plt.plot(x, ez, label=f"t = {time:.1f}")

plt.axvline(0, color="gray", linestyle="--", linewidth=1, label="Source")
plt.xlabel("x (MEEP units)")
plt.ylabel("Ez (MEEP units)")
plt.title("Gaussian Pulse Propagating in 1D Vacuum")
plt.legend()
plt.grid(True, alpha=0.25)
plt.tight_layout()
plt.show()
```

The output should show:

- a localized pulse near $x=0$ at $t=0$;
- separated pulses moving toward the left and right at $t=10$; and
- further propagation toward the PML boundaries at $t=20$.

The pulse expands in time because a Gaussian source contains a range of frequencies. Components with different frequencies can experience slightly different numerical propagation because of FDTD grid dispersion.

## 8. Complete code

```python
import meep as mp
import numpy as np
import matplotlib.pyplot as plt

# Normalized 1D computational domain.
cell = mp.Vector3(16, 0, 0)
resolution = 20

# Broadband Gaussian source polarized along Ez.
sources = [
    mp.Source(
        src=mp.GaussianSource(frequency=1.0, fwidth=0.4),
        component=mp.Ez,
        center=mp.Vector3(0, 0, 0),
    )
]

# Initialize vacuum and absorbing boundaries.
sim = mp.Simulation(
    cell_size=cell,
    sources=sources,
    boundary_layers=[mp.PML(1.0)],
    resolution=resolution,
    dimensions=1,
)

# Record Ez at selected times.
snapshots = {}
snapshots[0.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)

sim.run(until=10)
snapshots[10.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)

sim.run(until=20)
snapshots[20.0] = sim.get_array(
    center=mp.Vector3(),
    size=cell,
    component=mp.Ez,
)

# Plot Ez against position.
x = np.linspace(-cell.x / 2, cell.x / 2, snapshots[0.0].size)

plt.figure(figsize=(10, 5))
for time, ez in snapshots.items():
    plt.plot(x, ez, label=f"t = {time:.1f}")

plt.axvline(0, color="gray", linestyle="--", linewidth=1, label="Source")
plt.xlabel("x (MEEP units)")
plt.ylabel("Ez (MEEP units)")
plt.title("Gaussian Pulse Propagating in 1D Vacuum")
plt.legend()
plt.grid(True, alpha=0.25)
plt.tight_layout()
plt.show()
```

## 9. Convergence check

Before trusting a field result, repeat the simulation at a higher resolution, such as 40 grid points per unit length. The field plots should agree as closely as required for your application.

A practical convergence test is to compare:

- pulse position;
- pulse amplitude;
- pulse width; and
- field at selected observation points.

If the pulse shape changes significantly as resolution increases, the original grid is not resolving the source bandwidth or spatial feature sufficiently.

## Summary

- MEEP in one dimension solves a coupled $E_z$ and $H_y$ wave propagation problem.
- The default material is vacuum.
- `dimensions=1` selects the one-dimensional solver arrangement.
- `mp.GaussianSource` supplies a broadband temporal pulse.
- PML boundaries absorb waves leaving the finite computational domain.
- `get_array` records field values that can be plotted against position.

The next step in this series will introduce dimensional structure, such as interfaces or boundaries, where transmitted and reflected pulses can be measured separately.
