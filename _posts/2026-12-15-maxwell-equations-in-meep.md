---
layout: single
title: "Maxwell's Equations in Meep: Why Do They Look So Different?"
date: 2026-12-15 12:00:00 +0600
categories: [Computational Photonics, FDTD]
tags: [meep, fdtd, maxwell-equations, electromagnetics]
series: meep-fdtd
series_section: introduction
series_order: 3
description: "Introduce Maxwell's equations and explain why Meep writes them differently."
mathjax: true
toc: true
toc_sticky: true
classes: wide
---

If you have ever opened the documentation for **Meep** (MIT Electromagnetic Equation Propagation)—one of the most popular open-source software packages for simulating light and electromagnetic waves—you might have done a double-take.

Where did the speed of light ($c$) go? Why are there magnetic currents when physics textbooks say magnetic monopoles do not exist? And what are those extra damping terms tacked onto the end?

If you are a student or beginner transitioning from textbook electromagnetism to Finite-Difference Time-Domain (FDTD) simulations, this shift can feel confusing. Let's break down what Maxwell's equations look like in Meep and **why** computational physicists write them this way.

---

## 1. The Textbook vs. The Simulation

In a standard physics class, you learn Maxwell's two curl equations in SI units:

$$\nabla \times \mathbf{E}=-\frac{\partial \mathbf{B}}{\partial t}$$

$$\nabla \times \mathbf{H}=\mathbf{J}+\frac{\partial \mathbf{D}}{\partial t}$$

In Meep, however, the time-evolution equations are written like this:

$$\frac{\partial \mathbf{B}}{\partial t}=-\nabla \times \mathbf{E}-\mathbf{J}_{B}-\sigma _{B}\mathbf{B}$$

$$\frac{\partial \mathbf{D}}{\partial t}=\nabla \times \mathbf{H}-\mathbf{J}-\sigma _{D}\mathbf{D}$$

At first glance, they look noticeably different. Every single change, however, exists to make computer simulations faster, cleaner, and mathematically stable.

---

## 2. Four Reasons Behind the Differences

### A. Setting $c = \varepsilon_0 = \mu_0 = 1$ (Dimensionless Units)

In SI units, Maxwell's equations rely on constants with extreme numerical values:

- Vacuum permittivity: $\varepsilon_0 \approx 8.854 \times 10^{-12}\text{ F/m}$
- Vacuum permeability: $\mu_0 \approx 1.257 \times 10^{-6}\text{ H/m}$
- Speed of light: $c \approx 3 \times 10^8\text{ m/s}$

Multiplying numbers separated by 20 orders of magnitude in computer memory invites floating-point rounding errors. Furthermore, **Maxwell's equations are scale-invariant**—if you double the size of an optical waveguide, it behaves identically for light of double the wavelength.

Meep takes advantage of this by letting you choose your own characteristic length scale $a$ (for example, $a = 1\text{ }\mu\text{m}$) and setting $c = \varepsilon_0 = \mu_0 = 1$. As a result, all field vectors ($\mathbf{E}, \mathbf{D}, \mathbf{H}, \mathbf{B}$) stay on the same numerical scale, and one simulation can represent optical fibers, microwaves, or X-rays simply by rescaling $a$.

### B. Extra Damping Terms ($\sigma_D \mathbf{D}$ and $\sigma_B \mathbf{B}$)

In the real world, light waves travel outward forever. Inside a computer, your simulation grid has finite walls. Without intervention, waves hit the edges of the grid and bounce back like a mirror, ruining your data.

To solve this, Meep surrounds the simulation box with **Perfectly Matched Layers (PML)**. These artificial absorbing boundaries use fictitious electric conductivity ($\sigma _{D}$) and magnetic conductivity ($\sigma _{B}$) to smoothly drain energy from outgoing waves so they disappear without reflection.

### C. Fictitious Magnetic Currents ($\mathbf{J}_{B}$)

Standard physics tells us that isolated magnetic charges (monopoles) do not exist, meaning there is no real magnetic current $\mathbf{J}_{B}$ in Faraday's law.

In a simulation, however, $\mathbf{J}_{B}$ is a convenient mathematical shortcut. Including a magnetic current source allows you to easily generate pure magnetic dipoles or create one-way directional wave sources (using the equivalence principle) without having to construct complicated loops of electric current on a discrete grid.

### D. Updating $\mathbf{D}$ and $\mathbf{B}$ First

Introductory problems often substitute $\mathbf{D} = \varepsilon \mathbf{E}$ directly into the curl equations so that $\mathbf{E}$ is updated directly.

In realistic photonic devices—such as silicon waveguides, metals, or nonlinear crystals—permittivity ($\varepsilon$) depends on frequency or field intensity. By stepping $\mathbf{D}$ and $\mathbf{B}$ forward in time using the spatial curl operations first, Meep cleanly separates **wave propagation across space** from **how a specific material responds locally** at each grid point.

---

## Summary Table

| Feature | Textbook Form (SI) | Meep Form (Dimensionless) | Purpose in Simulation |
|---|---|---|---|
| **Constants** | $\varepsilon_0, \mu_0, c$ explicit | $c = \varepsilon_0 = \mu_0 = 1$ | Prevents floating-point errors; enables scale invariance |
| **Conductivity** | Electric only ($\sigma \mathbf{E}$) | Electric ($\sigma_D \mathbf{D}$) & Magnetic ($\sigma_B \mathbf{B}$) | Powers reflectionless PML absorbing boundaries |
| **Currents** | Electric ($\mathbf{J}$) only | Electric ($\mathbf{J}$) & Magnetic ($\mathbf{J}_{B}$) | Simplifies dipole and directional wave excitation |
| **Primary Fields** | Often solved directly for $\mathbf{E}, \mathbf{H}$ | Stepped via $\mathbf{D}$ and $\mathbf{B}$ | Decouples spatial curls from complex material dispersion |

---

## References & Further Reading

1. **Oskooi, A. F., Roundy, D., Ibanescu, M., Bermel, P., Joannopoulos, J. D., & Johnson, S. G. (2010).** *Meep: A flexible free-software package for electromagnetic simulations by the FDTD method.* Computer Physics Communications, 181(3), 687–702. (The primary peer-reviewed paper introducing Meep's mathematical formulation).

2. **Meep Official Documentation — Introduction & Units:** Available via the ReadTheDocs portal under *Meep Documentation: Introduction* and *Units* (covers dimensionless scaling and the characteristic length parameter $a$).

3. **Taflove, A., & Hagness, S. C. (2005).** *Computational Electrodynamics: The Finite-Difference Time-Domain Method* (3rd ed.). Artech House. (The foundational textbook on Yee grids, FDTD time-stepping, and Perfectly Matched Layers).

4. **Joannopoulos, J. D., Johnson, S. G., Winn, J. N., & Meade, R. D. (2008).** *Photonic Crystals: Molding the Flow of Light* (2nd ed.). Princeton University Press. (Chapter 2 provides an accessible explanation of scale invariance in Maxwell's equations).

