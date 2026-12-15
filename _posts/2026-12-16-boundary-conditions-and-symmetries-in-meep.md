---
layout: single
title: "Boundary Conditions and Symmetries in MEEP"
date: 2026-12-16 12:00:00 +0600
categories: [Computational Photonics, FDTD]
tags: [meep, fdtd, boundary-conditions, periodic-boundaries, pml, symmetry]
series: meep-fdtd
series_section: introduction
series_order: 5
description: "Understand periodic boundaries, metallic walls, perfectly matched layers, and symmetry reduction in electromagnetic FDTD simulations."
mathjax: true
toc: true
toc_sticky: true
classes: wide
---

*Understanding periodic boundaries, metallic walls, perfectly matched layers, and symmetry reduction in electromagnetic FDTD simulations.*

## Introduction

When we perform an electromagnetic simulation using the Finite-Difference Time-Domain (FDTD) method, we cannot simulate an infinite region of space. Instead, we define a finite computational domain and calculate the electromagnetic fields inside it.

But this introduces an important question:

**What happens when an electromagnetic wave reaches the boundary of our computational domain?**

In a real physical system, a wave might continue propagating indefinitely, encounter another material, or reflect from a physical surface. However, in a numerical simulation, we must explicitly specify what happens when a wave reaches the edge of the computational cell.

This is the purpose of **boundary conditions**.

MEEP supports three main types of boundary termination:

1. Periodic and Bloch-periodic boundaries.
2. Metallic boundaries.
3. Perfectly Matched Layers (PML).

In addition to boundary conditions, MEEP allows us to exploit the geometrical and electromagnetic symmetries of a system to reduce computational requirements.

Understanding these concepts is essential because an inappropriate boundary condition can change the physical problem being simulated and produce incorrect results [1].

---

## 1. Why Do We Need Boundary Conditions?

Consider a one-dimensional electromagnetic wave propagating through free space.

In reality, free space extends indefinitely. However, in MEEP, we define a finite computational cell with a specific length.

The simulation might look conceptually like this:

```text
              Computational domain
       __________________________________
      |                                  |
      |       Electromagnetic wave       |
      |       ~~~~~~~~>                  |
      |__________________________________|
         Left boundary    Right boundary
```

Suppose the wave propagates towards the right boundary.

What should happen when it reaches that boundary?

There are several possibilities:

- The wave could be reflected back into the computational domain.
- It could leave the domain and reappear at the opposite boundary.
- It could be absorbed without producing significant reflection.
- It could encounter a perfectly conducting surface.

These possibilities correspond to different physical situations.

Therefore, choosing a boundary condition is not simply a numerical decision. It is part of defining the physical system that we want to simulate.

Let's examine the available options.

---

## 2. Periodic and Bloch-Periodic Boundary Conditions

### 2.1 Ordinary periodic boundary conditions

Suppose we are studying a physical structure that repeats itself in space.

Examples include:

- Photonic crystals.
- Diffraction gratings.
- Periodic dielectric structures.
- Periodic arrays of optical meta-atoms.

Imagine an infinite array of identical structures. Simulating the entire array would require an unnecessarily large computational domain.

Instead, we can simulate a single unit cell and use periodic boundary conditions to represent the repeating structure.

Mathematically, for a field component $f(x)$, ordinary periodic boundary conditions require

$$
\boxed{f(x+L)=f(x)}
$$

where:

- $L$ is the length of the computational cell.
- $f(x)$ represents an electromagnetic field component.

This equation tells us that the field repeats itself after every distance $L$.

In physical terms, the field leaving one side of the computational cell reappears at the opposite side with the same value and phase.

Consequently, one unit cell can represent an infinite periodic structure, provided the excitation is also consistent with that periodicity.

### 2.2 Bloch-periodic boundary conditions

Ordinary periodicity is not sufficient for every problem involving periodic structures.

In many situations, the electromagnetic field in one unit cell differs from the field in the neighboring unit cell by a phase factor.

This leads to the more general concept of **Bloch-periodic boundary conditions**.

The Bloch condition is written as

$$
\boxed{f(x+L)=e^{ik_xL}f(x)}
$$

Here:

- $L$ is the periodicity length.
- $k_x$ is the Bloch wavevector component.
- $e^{ik_xL}$ represents the phase difference between adjacent unit cells.

To understand this, consider the following cases.

**Case 1: Zero Bloch wavevector**

If $k_x=0$, then

$$
e^{ik_xL}=1
$$

and the Bloch condition becomes

$$
f(x+L)=f(x)
$$

This is simply ordinary periodicity.

**Case 2: Non-zero Bloch wavevector**

Suppose

$$
k_xL=\frac{\pi}{2}
$$

Then

$$
e^{ik_xL}=e^{i\pi/2}=i
$$

Therefore,

$$
f(x+L)=if(x)
$$

The field in the neighboring unit cell has a phase difference of $90^\circ$.

This phase relationship is important when studying electromagnetic waves propagating through periodic structures.

Bloch-periodic boundaries are particularly useful for calculating:

- Photonic band structures.
- Guided modes in periodic waveguides.
- Diffraction from periodic gratings.
- Electromagnetic modes of periodic structures.

The mathematical foundation comes from Bloch's theorem, which is widely used in solid-state physics and photonic crystal theory [5].

### 2.3 Implementing Bloch periodicity in MEEP

In MEEP, Bloch-periodic boundaries can be specified using the `k_point` parameter.

For example:

```python
import meep as mp

sim = mp.Simulation(
    cell_size=mp.Vector3(10, 0, 0),
    geometry=geometry,
    sources=sources,
    resolution=32,
    k_point=mp.Vector3(kx, 0, 0)
)
```

Here, `kx` specifies the Bloch wavevector along the x-direction.

If the Bloch wavevector is zero, the phase relationship reduces to ordinary periodicity.

**Important:** Specifying a `k_point` changes the boundary treatment to Bloch-periodic. You should choose the Bloch wavevector according to the physical excitation and the periodicity of the structure [1, 2].

---

## 3. Metallic Walls

Another way to terminate a computational domain is to use a metallic boundary.

Imagine a computational cell completely surrounded by a perfect electric conductor (PEC).

A PEC is an idealized material with infinite electrical conductivity and zero skin depth.

When an electromagnetic wave encounters an ideal conducting surface, it is reflected.

This is fundamentally different from an open boundary, where we want outgoing waves to leave the simulation.

### 3.1 Mathematical interpretation

For a perfect electric conductor, the tangential component of the electric field at the surface must vanish.

Mathematically,

$$
\boxed{\mathbf{E}_{\parallel}=0}
$$

The corresponding magnetic boundary condition is

$$
\boxed{\mathbf{B}_{\perp}=0}
$$

where:

- $\parallel$ denotes the component parallel to the conducting surface.
- $\perp$ denotes the component perpendicular to the surface.

An important clarification: this does not mean that every component of both the electric and magnetic fields must be zero. The appropriate boundary conditions apply to the tangential electric field and normal magnetic flux density.

### 3.2 What happens to an incident electromagnetic wave?

Consider a plane wave normally incident on a perfect electric conductor.

The incident and reflected electric fields must cancel at the conducting surface.

Therefore,

$$
E_i+E_r=0
$$

or

$$
E_r=-E_i
$$

The electric-field reflection coefficient is

$$
r=\frac{E_r}{E_i}=-1
$$

Consequently, the reflectance is

$$
R=|r|^2=1
$$

All incident power is reflected in this ideal case.

There is no transmitted power into the PEC.

### 3.3 Metallic boundaries in MEEP

MEEP supports metallic boundaries, which represent perfect electric conductor boundary conditions.

An important detail is that MEEP's default boundary condition is metallic unless a Bloch wavevector has been specified.

Therefore, if you define a simulation without PML or periodic boundaries, you should not automatically assume that the computational cell represents open space.

You may unintentionally be simulating a system surrounded by perfect conducting walls [2].

### When should we use metallic boundaries?

Metallic boundaries are useful when modelling:

- Ideal metallic cavities.
- Perfectly conducting waveguides.
- Electromagnetic resonators with conducting walls.
- Structures where reflection from a perfect conductor is physically intended.

They are generally inappropriate when we want electromagnetic waves to propagate out of the simulation without reflection.

---

## 4. Perfectly Matched Layers (PML)

So far, we have discussed two boundary treatments.

Periodic boundaries allow fields to repeat across the computational cell, while metallic boundaries reflect electromagnetic waves.

But what if we want to simulate an electromagnetic wave propagating through open space?

For example, suppose we want to simulate scattering from a dielectric nanoparticle.

In reality, the scattered electromagnetic waves propagate away from the nanoparticle in all directions.

We do not want these outgoing waves to reflect from the artificial boundaries of our simulation.

To solve this problem, we use **Perfectly Matched Layers (PML)**.

PML is one of the most important concepts in practical FDTD simulations.

### 4.1 Basic physical idea

PML introduces an artificial absorbing region around the physical part of the computational domain.

When an electromagnetic wave enters this region, its amplitude gradually decreases.

The purpose is to absorb outgoing electromagnetic waves before they reach the outer edge of the computational cell.

A simplified representation is:

```text
       PML             Physical region             PML
   ______________________________________________________
  |                |                        |             |
  |   Absorbing    |   Structure and        |  Absorbing  |
  |     layer      |   electromagnetic      |    layer    |
  |                |   fields               |             |
  |________________|________________________|_____________|

         Outgoing waves are absorbed in the PML regions
```

Ideally, an electromagnetic wave should enter the PML without reflection and then gradually lose its amplitude.

### 4.2 Why is it called Perfectly Matched?

The key idea behind PML is impedance matching.

At the interface between the physical region and the PML, the electromagnetic wave should experience no impedance mismatch.

Consequently, there should be no reflection from this interface.

In the continuous mathematical formulation, an ideal PML can absorb electromagnetic waves without reflection over a broad range of frequencies and angles of incidence.

The original PML formulation was introduced by Jean-Pierre Bérenger in 1994 as an absorbing boundary technique for FDTD simulations [3].

Later formulations, including the uniaxial PML, provided alternative mathematical implementations.

A useful interpretation of PML is through complex coordinate stretching, which is discussed in detail in Steven G. Johnson's notes on perfectly matched layers [4].

### 4.3 Is PML actually a boundary condition?

There is an important distinction here.

Strictly speaking, PML is not a boundary condition in the same sense as a periodic or metallic boundary.

Instead, it is an artificial absorbing material placed adjacent to the boundaries of the computational domain.

The wave is absorbed inside this region before reaching the outer edge of the simulation.

This is why PML is often described as an absorbing layer rather than a conventional boundary condition.

### 4.4 Why can PML still produce reflections?

The name *Perfectly Matched Layer* might suggest that PML always produces exactly zero reflection.

However, this is true only in the ideal continuous mathematical formulation.

In an actual FDTD simulation, space and time are discretized.

This numerical discretization introduces small imperfections, which can produce weak reflections.

For this reason, PML must have a finite thickness over which the absorption gradually increases.

The thickness should be sufficient to attenuate outgoing waves before they reach the outer boundary.

There are several practical considerations:

1. **PML thickness:** A useful initial estimate is a thickness comparable to half the largest wavelength in the simulation.
2. **Convergence:** Increase the PML thickness and check whether the simulation results remain stable.
3. **Evanescent fields:** Keep the PML sufficiently far from resonant structures and waveguide modes so that it does not artificially absorb fields that should remain in the physical region.
4. **Inhomogeneous media:** Some structures, such as certain periodic or strongly inhomogeneous media, can cause standard PML formulations to perform poorly.

These considerations are discussed in the official MEEP PML documentation [6].

### 4.5 Implementing PML in MEEP

In MEEP, PML is specified using the `mp.PML()` object.

For example:

```python
pml_layers = [
    mp.PML(thickness=1.0)
]
```

This defines a PML layer with a thickness of 1.0 MEEP length units.

We then include it in the simulation:

```python
sim = mp.Simulation(
    cell_size=cell,
    geometry=geometry,
    sources=sources,
    boundary_layers=pml_layers,
    resolution=32
)
```

The PML region is part of the computational cell.

The value of `thickness` is not necessarily measured in micrometres. It is expressed in the length units chosen for the simulation.

For example, if our characteristic length is $1\,\mu\mathrm{m}$, a PML thickness of 1.0 corresponds to $1\,\mu\mathrm{m}$.

**A practical recommendation:** Do not assume that a particular PML thickness is sufficient for every simulation. Start with a reasonable value, then increase it and compare the results. This is especially important when calculating resonant frequencies, transmission, reflection, or scattering spectra.

### 4.6 When should we use PML?

PML is useful for simulations involving open electromagnetic domains, including:

- Plane-wave propagation through open space.
- Scattering from nanoparticles.
- Radiation from antennas.
- Electromagnetic waveguide modes with open terminations.
- Nanophotonic and metasurface structures.
- Finite metalens simulations.

For example, when simulating a periodic array of dielectric nanopillars, we might use periodic boundaries in the lateral directions and PML along the propagation direction.

The choice depends on the physical system being modelled.

---

## 5. Exploiting Symmetry

Boundary conditions determine how electromagnetic fields behave at the edges of our computational domain.

However, there is another way to reduce computational requirements: **exploit the symmetry of the physical system**.

Consider a structure that is symmetric about a particular plane.

Instead of simulating the entire structure, we may be able to simulate only one half and reconstruct the other half using the symmetry.

This can significantly reduce the computational domain and simulation time.

### 5.1 Mirror symmetry

Suppose our structure is symmetric about the plane $x=0$.

Its geometrical distribution satisfies

$$
G(x,y,z)=G(-x,y,z)
$$

In this situation, the geometry on one side of the plane is a mirror image of the geometry on the other side.

If the electromagnetic excitation also has the appropriate symmetry, we can simulate only one half of the structure.

The remaining half is represented through the mirror symmetry condition.

For example, if the original computational domain requires $N$ grid points, exploiting an appropriate mirror symmetry can reduce the required number of grid points to approximately $N/2$.

This can reduce both memory requirements and computational time.

### 5.2 Even and odd symmetry

To understand mirror symmetry mathematically, consider a scalar function $f(x)$.

An even function satisfies

$$
\boxed{f(-x)=f(x)}
$$

An odd function satisfies

$$
\boxed{f(-x)=-f(x)}
$$

These are two different symmetry conditions.

For electromagnetic fields, the situation requires additional care because the electric and magnetic fields are vectors.

For example, consider reflection across the plane $x=0$.

The electric field is a vector, whereas the magnetic field is a pseudovector.

For an even mirror symmetry operation, the electric-field components transform as

$$
E_x(-x)=-E_x(x)
$$

$$
E_y(-x)=E_y(x)
$$

$$
E_z(-x)=E_z(x)
$$

The magnetic-field components transform differently:

$$
H_x(-x)=H_x(x)
$$

$$
H_y(-x)=-H_y(x)
$$

$$
H_z(-x)=-H_z(x)
$$

The important point is that the field components do not all have the same parity.

This is why we must consider the vector nature of electromagnetic fields when specifying symmetry.

### 5.3 Symmetry of the sources is equally important

There is a condition that is particularly important when using symmetry in MEEP.

**The geometry alone is not enough. The electromagnetic sources must also obey the specified symmetry.**

For example, even if a nanoparticle is geometrically symmetric, an off-centre source may destroy the symmetry of the complete electromagnetic problem.

MEEP supports phase factors for symmetry operations:

- Phase $+1$: even symmetry.
- Phase $-1$: odd symmetry.

The appropriate phase depends on how the electromagnetic source and fields transform under the symmetry operation.

MEEP does not automatically verify that the symmetry you specify is valid. Specifying an incorrect symmetry can therefore produce invalid simulation results [7].

### 5.4 Rotational symmetry

Symmetry is not restricted to mirror reflection.

Some structures possess rotational symmetry.

For example, a cylindrical structure is geometrically unchanged when rotated around its central axis.

Rotational symmetry can be useful when studying:

- Cylindrical resonators.
- Circular waveguides.
- Nanopillars.
- Optical cavities.
- Other rotationally symmetric structures.

MEEP supports several symmetry operations, including mirror reflection, 180-degree rotation, and 90-degree rotation.

Depending on the symmetry, the computational domain can be reduced by a factor of two or four for individual operations [7].

### 5.5 Implementing symmetry in MEEP

For example, mirror symmetry can be specified using:

```python
symmetries = [
    mp.Mirror(mp.X, phase=+1)
]
```

Then we include it in the simulation:

```python
sim = mp.Simulation(
    cell_size=cell,
    geometry=geometry,
    sources=sources,
    symmetries=symmetries,
    resolution=32
)
```

Here, `mp.Mirror(mp.X)` specifies a mirror plane perpendicular to the x-direction and passing through the origin.

The phase must be selected according to the symmetry of the electromagnetic sources and fields.

In particular, an odd excitation may require `phase=-1` rather than `phase=+1`.

The correct symmetry should always be established from the physical problem before implementing it in MEEP.

---

## 6. How Should We Choose Boundary Conditions?

Now that we understand the individual concepts, let's connect them to practical electromagnetic simulations.

The appropriate boundary treatment depends on what we are trying to model.

### Example 1: One-dimensional normal-incidence reflection and transmission

Suppose we want to simulate a plane wave incident on a dielectric interface.

We want the incident wave to propagate through the computational domain, reflect from the interface, and transmit into the second medium.

In this case, PML is generally appropriate at the outer boundaries.

We do not want waves to reflect artificially from the edges of the computational cell.

### Example 2: Infinite periodic nanopillar array

Suppose we want to calculate the optical response of an infinite periodic array of dielectric nanopillars.

We can simulate one unit cell instead of the entire array.

A reasonable boundary configuration is:

- Periodic or Bloch-periodic boundaries along the lateral directions.
- PML along the propagation direction.

This allows us to model an infinitely repeating array while absorbing outgoing waves.

### Example 3: Isolated dielectric nanoparticle

Suppose we want to study light scattering from a single dielectric nanoparticle.

Since the particle is isolated, periodic boundaries would represent an infinite array of particles rather than a single particle.

Therefore, PML is generally appropriate around the open computational domain.

### Example 4: Metallic cavity

Suppose we want to calculate the resonant modes of an ideal metallic cavity.

In this situation, PEC boundaries are physically appropriate because the actual system is intended to have perfectly conducting walls.

---

## 7. Summary

The following table summarizes the main concepts discussed in this tutorial.

| Method | Physical interpretation | Typical application |
|---|---|---|
| Periodic boundary | Fields repeat across the computational cell | Periodic structures |
| Bloch-periodic boundary | Fields repeat with a phase difference | Photonic crystals and gratings |
| Metallic boundary (PEC) | Tangential electric field vanishes at the conducting surface | Ideal metallic cavities |
| PML | Artificial absorbing region for outgoing waves | Open-space simulations |
| Symmetry | Simulate only part of a symmetric physical system | Symmetric nanostructures |

One important distinction is worth remembering:

**Periodic boundaries, metallic boundaries, and PML determine how the computational domain is terminated. Symmetry, on the other hand, is a computational optimization that exploits the physical properties of the system.**

Choosing the correct boundary conditions is essential for obtaining physically meaningful FDTD results.

In particular, when working with nanophotonic structures, metalenses, and dielectric meta-atoms, an incorrect boundary condition can introduce artificial reflections, change the resonant behaviour, or make the simulated structure represent a different physical system altogether.

Understanding these concepts will make it much easier to design reliable MEEP simulations.

---

## Practice Questions

Try answering the following questions before moving on to the next topic.

### Conceptual Questions

**1.** Why are boundary conditions necessary in FDTD simulations?

**2.** What is the difference between ordinary periodic and Bloch-periodic boundary conditions?

**3.** What is the physical meaning of the Bloch wavevector?

**4.** Why does a normally incident electromagnetic wave undergo complete reflection at an ideal PEC surface?

**5.** What is the mathematical boundary condition for the tangential component of the electric field at a PEC surface?

**6.** Why is PML considered an artificial absorbing material rather than a conventional boundary condition?

**7.** Why can PML produce small reflections in an actual FDTD simulation, even though it is theoretically reflectionless?

**8.** Why should we increase the PML thickness and check whether the simulation results converge?

**9.** What is the difference between even and odd symmetry?

**10.** Why is the symmetry of the electromagnetic sources important when exploiting geometrical symmetry?

### Application-Based Questions

**11.** You want to simulate the optical response of an infinite periodic array of dielectric nanopillars. Which boundary conditions would you choose along the lateral and propagation directions? Explain your choice.

**12.** You want to calculate the scattering cross-section of an isolated dielectric nanoparticle. Why would ordinary periodic boundaries be inappropriate?

**13.** You are simulating an ideal metallic cavity. Which boundary condition would represent its walls?

**14.** Suppose the geometrical structure is symmetric, but the electromagnetic source is placed away from the symmetry plane. Can you still use that mirror symmetry to reduce the computational domain? Explain.

**15.** You are simulating a finite metalens. Would you automatically use periodic boundaries in the lateral directions? Explain the difference between modelling a finite metalens and an infinite periodic metasurface.

### Numerical and Mathematical Questions

**16.** A computational cell has a periodicity length $L$. If the Bloch wavevector satisfies $k_xL=\pi$, calculate the phase factor between adjacent unit cells.

**17.** For a normally incident wave on an ideal PEC surface, the incident electric-field amplitude is $E_i=1$. Calculate the reflected electric-field amplitude and the reflectance.

**18.** A computational domain has a mirror plane at $x=0$. Write the mathematical expressions for even and odd symmetry of a scalar field.

**19.** If a mirror symmetry is specified in MEEP with a phase factor of $-1$, what does this indicate about the symmetry of the source and fields?

**20.** Why is it important to ensure that the PML does not overlap significantly with the evanescent field of a resonant mode?

### Answer Key

<details>
<summary>Click to reveal the answers</summary>

1. They specify how electromagnetic fields behave at the finite edges of the computational domain.
2. Ordinary periodic boundaries have no phase difference between adjacent cells, whereas Bloch-periodic boundaries introduce a phase factor.
3. It describes the phase variation of a Bloch wave between neighbouring unit cells.
4. The reflected electric field cancels the tangential incident electric field at the PEC surface.
5. $\mathbf{E}_{\parallel}=0$.
6. PML is an artificial absorbing region placed adjacent to the computational boundary.
7. Numerical discretization and finite PML thickness introduce small imperfections.
8. To verify that artificial reflections and boundary effects are sufficiently small.
9. Even symmetry satisfies $f(-x)=f(x)$, while odd symmetry satisfies $f(-x)=-f(x)$.
10. The complete electromagnetic problem, including the source, must obey the symmetry being exploited.
11. Periodic or Bloch-periodic boundaries in the lateral directions and PML along the propagation direction.
12. Periodic boundaries would represent an infinite repeating array rather than an isolated particle.
13. Perfect electric conductor (PEC) boundaries.
14. No. The geometry and sources must both obey the symmetry.
15. No. A finite metalens has a finite aperture, whereas periodic lateral boundaries represent an infinitely repeating structure.
16. $e^{i\pi}=-1$. The neighbouring cells differ by a phase of $180^\circ$.
17. $E_r=-1$ and $R=|r|^2=1$.
18. Even: $f(-x)=f(x)$. Odd: $f(-x)=-f(x)$.
19. The source and fields transform with a sign reversal under the specified symmetry operation.
20. Because the PML could absorb part of the physical resonant field and introduce artificial losses.

</details>

---

## References

[1] NanoComp. *MEEP Documentation: Introduction — Boundary Conditions and Symmetries.*
[https://meep.readthedocs.io/en/latest/Introduction/](https://meep.readthedocs.io/en/latest/Introduction/)

[2] NanoComp. *MEEP Documentation: Python User Interface.*
[https://meep.readthedocs.io/en/latest/Python_User_Interface/](https://meep.readthedocs.io/en/latest/Python_User_Interface/)

[3] J.-P. Bérenger, "A perfectly matched layer for the absorption of electromagnetic waves," *Journal of Computational Physics*, vol. 114, no. 2, pp. 185–200, 1994.
[https://doi.org/10.1006/jcph.1994.1159](https://doi.org/10.1006/jcph.1994.1159)

[4] S. G. Johnson, "Notes on Perfectly Matched Layers (PMLs)," 2021.
[https://arxiv.org/abs/2108.05348](https://arxiv.org/abs/2108.05348)

[5] J. D. Joannopoulos, S. G. Johnson, J. N. Winn, and R. D. Meade, *Photonic Crystals: Molding the Flow of Light*, 2nd ed. Princeton University Press, 2008.
[https://doi.org/10.1515/9781400828241](https://doi.org/10.1515/9781400828241)

[6] NanoComp. *MEEP Documentation: Perfectly Matched Layer.*
[https://meep.readthedocs.io/en/latest/Perfectly_Matched_Layer/](https://meep.readthedocs.io/en/latest/Perfectly_Matched_Layer/)

[7] NanoComp. *MEEP Documentation: Exploiting Symmetry.*
[https://meep.readthedocs.io/en/latest/Exploiting_Symmetry/](https://meep.readthedocs.io/en/latest/Exploiting_Symmetry/)

[8] A. F. Oskooi, D. Roundy, M. Ibanescu, P. Bermel, J. D. Joannopoulos, and S. G. Johnson, "Meep: A flexible free-software package for electromagnetic simulations by the FDTD method," *Computer Physics Communications*, vol. 181, no. 3, pp. 687–702, 2010.
[https://doi.org/10.1016/j.cpc.2009.11.008](https://doi.org/10.1016/j.cpc.2009.11.008)
