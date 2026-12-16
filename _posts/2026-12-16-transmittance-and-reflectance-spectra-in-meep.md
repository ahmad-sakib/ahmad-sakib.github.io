---
layout: single
title: "Transmittance and Reflectance Spectra in MEEP"
date: 2026-12-16 12:00:00 +0600
categories: [Computational Photonics, FDTD]
tags: [meep, fdtd, transmittance, reflectance, poynting-flux, spectra]
series: meep-fdtd
series_section: introduction
series_order: 6
description: "Understand the Poynting flux, Fourier transforms, normalization, and calculation of optical transmission and reflection spectra using FDTD simulations."
mathjax: true
toc: true
toc_sticky: true
classes: wide
---

*Understanding the Poynting flux, Fourier transforms, normalization, and calculation of optical transmission and reflection spectra using FDTD simulations.*

## 1. Introduction

One of the most common applications of the Finite-Difference Time-Domain (FDTD) method is calculating the transmittance and reflectance spectra of an electromagnetic structure.

Suppose we have a dielectric nanoparticle, an optical cavity, a waveguide bend, or a metasurface. When electromagnetic radiation interacts with such a structure, several things can happen:

- Some of the incident power is transmitted through the structure.
- Some of it is reflected.
- Some may be absorbed by the material.
- Some may be scattered into other directions.

These processes depend on the frequency or wavelength of the incident electromagnetic wave.

Therefore, rather than calculating the response at only one frequency, we often want to investigate how the optical response changes over a range of frequencies.

This leads us to two important quantities:

**Transmittance:** The fraction of incident power transmitted through a structure.

**Reflectance:** The fraction of incident power reflected by a structure.

Mathematically,

$$
\boxed{T(\omega)=\frac{P_t(\omega)}{P_{\mathrm{inc}}(\omega)}}
$$

and

$$
\boxed{R(\omega)=\frac{P_r(\omega)}{P_{\mathrm{inc}}(\omega)}}
$$

where:

- $P_t(\omega)$ is the transmitted power.
- $P_r(\omega)$ is the reflected power.
- $P_{\mathrm{inc}}(\omega)$ is the incident power.
- $\omega$ is the angular frequency.

By calculating these quantities over a range of frequencies, we obtain the transmittance and reflectance spectra.

The interesting question is: **How can we calculate these spectra using a time-domain simulation?**

MEEP provides an efficient approach: excite the system with a short broadband pulse and use Fourier transforms to obtain the response at multiple frequencies from a single simulation [1].

---

## 2. From Electromagnetic Fields to Power: The Poynting Vector

Before calculating transmission or reflection, we need to understand how electromagnetic power is measured.

The electromagnetic fields carry energy, and the flow of electromagnetic energy is described by the **Poynting vector**.

In the time domain, the instantaneous Poynting vector is

$$
\boxed{\mathbf{S}(t)=\mathbf{E}(t)\times\mathbf{H}(t)}
$$

where:

- $\mathbf{E}(t)$ is the electric field.
- $\mathbf{H}(t)$ is the magnetic field.

The direction of $\mathbf{S}$ indicates the direction of electromagnetic energy propagation.

Its magnitude represents the instantaneous power flow per unit area.

For example, suppose an electromagnetic wave propagates along the positive $x$-direction.

The energy flow is also along the positive $x$-direction.

We can measure the power passing through a surface by integrating the normal component of the Poynting vector over that surface.

In the time domain,

$$
P(t)=\int_A \mathbf{S}(t)\cdot\hat{\mathbf{n}}\,dA
$$

where:

- $A$ is the surface through which power flows.
- $\hat{\mathbf{n}}$ is the unit normal vector to the surface.

For a frequency-domain calculation, MEEP uses the following expression:

$$
\boxed{
P(\omega)=\mathrm{Re}\left[\hat{\mathbf{n}}\cdot\int_A\mathbf{E}_{\omega}^{*}(\mathbf{x})\times\mathbf{H}_{\omega}(\mathbf{x})\,dA\right]
}
$$

Here, $\mathbf{E}_{\omega}$ and $\mathbf{H}_{\omega}$ are the Fourier-transformed electric and magnetic fields, respectively.

The asterisk denotes complex conjugation.

The real part is taken because we are interested in the net time-averaged power flow associated with the frequency-domain fields.

This is the spectral Poynting flux expression used in the MEEP documentation [1].

Notice that MEEP's expression uses its Fourier-transform convention. Do not confuse its normalization with the conventional peak-amplitude phasor formula, which is often written with an additional factor of $1/2$. When calculating transmittance and reflectance as ratios using the same convention, common normalization factors cancel.

---

## 3. Why Use a Short Pulse Instead of Separate Simulations?

Suppose we want to calculate the transmission of a structure at the following frequencies:

$$
f_1,\quad f_2,\quad f_3,\quad \ldots,\quad f_N
$$

One possible approach would be to run the simulation separately at every frequency.

For example:

- Run one simulation at $f_1$.
- Run another simulation at $f_2$.
- Continue until all frequencies have been calculated.

Although this approach is possible, it becomes computationally expensive when we need a large number of frequency points.

Instead, we can use an important property of Fourier analysis.

A short electromagnetic pulse contains a range of frequency components.

For example, a Gaussian pulse can be described in terms of a central frequency and a frequency width.

In MEEP, we can define such a source using:

```python
source = mp.GaussianSource(
    frequency=fcen,
    fwidth=df
)
```

Here:

- `fcen` is the central frequency.
- `df` controls the frequency width of the pulse.

When this broadband pulse interacts with a structure, the structure responds to the different frequency components contained in the pulse.

By recording the electromagnetic fields as they evolve in time and Fourier-transforming them, we can obtain the frequency-dependent response.

Therefore, instead of running hundreds of separate simulations, we can obtain a broadband spectrum from a single time-domain calculation.

There is one important limitation: the useful frequency range is restricted by the bandwidth of the source. Frequencies far outside the pulse bandwidth have very little incident energy, making their calculated transmission and reflection ratios unreliable.

This is one of the main advantages of FDTD for broadband electromagnetic simulations [1].

---

## 4. The Important Role of Fourier Transforms

Now comes a subtle but important mathematical idea.

Suppose we have calculated the electric and magnetic fields at every time step of an FDTD simulation.

We might think that we can simply calculate the Poynting vector at each time step, integrate it over the surface, and then Fourier-transform the resulting power signal.

However, this is not correct.

To understand why, we need to look at the mathematics.

### 4.1 Fourier-transforming a field

For a time-dependent electromagnetic field $f(t)$, its Fourier transform can be written as

$$
\boxed{
\tilde{f}(\omega)=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty}f(t)e^{i\omega t}\,dt
}
$$

Since FDTD works with discrete time steps, MEEP approximates this integral using a summation:

$$
\boxed{
\tilde{f}(\omega)=\frac{1}{\sqrt{2\pi}}\sum_n e^{i\omega n\Delta t}f(n\Delta t)\Delta t
}
$$

where:

- $n$ is the time-step index.
- $\Delta t$ is the time-step duration.
- $f(n\Delta t)$ is the field value at a particular time step.

The same operation is performed for the electric and magnetic fields.

Therefore, we obtain

$$
\mathcal{F}\{\mathbf{E}(\mathbf{x},t)\}
$$

and

$$
\mathcal{F}\{\mathbf{H}(\mathbf{x},t)\}
$$

for every point $\mathbf{x}$ on the surface where we want to calculate the flux.

After obtaining these Fourier-transformed fields, we calculate the spectral Poynting flux.

### 4.2 Why can't we Fourier-transform the Poynting vector directly?

Remember that the instantaneous Poynting vector is

$$
\mathbf{S}(t)=\mathbf{E}(t)\times\mathbf{H}(t)
$$

It is tempting to calculate this quantity at every time step and then Fourier-transform it.

However, the Fourier transform of a product is not equal to the product of the Fourier transforms.

Mathematically,

$$
\boxed{
\mathcal{F}\{\mathbf{E}(t)\times\mathbf{H}(t)\}
\neq
\mathbf{E}_{\omega}^{*}\times\mathbf{H}_{\omega}
}
$$

The reason is that multiplication in the time domain corresponds to convolution in the frequency domain.

What we actually want is the spectral power associated with the electric and magnetic field components at the same frequency.

Therefore, the correct procedure is:

1. Record the electric and magnetic fields during the time evolution.
2. Fourier-transform both fields independently.
3. Calculate the Poynting flux from the Fourier-transformed fields.
4. Integrate the flux over the desired surface.

This distinction is fundamental to understanding how MEEP calculates transmittance and reflectance spectra [1].

### 4.3 How does MEEP perform this calculation?

Fortunately, we do not need to calculate and store every Fourier transform manually.

MEEP provides a flux-monitor system that performs this operation automatically.

We simply specify:

- The region where we want to calculate power flow.
- The central frequency of interest.
- The frequency bandwidth.
- The number of frequency points.

For example:

```python
transmission = sim.add_flux(
    fcen,
    df,
    nfreq,
    tran_fr
)
```

Here, `tran_fr` is a `FluxRegion` describing the surface through which we want to calculate the transmitted power.

MEEP accumulates the Fourier transforms of the necessary electromagnetic field components during the simulation and calculates the spectral flux.

After the simulation, we can obtain the frequency-dependent power using:

```python
transmitted_power = mp.get_fluxes(transmission)

frequencies = mp.get_flux_freqs(transmission)
```

The first array contains the calculated flux values, while the second contains their corresponding frequencies [3].

---

## 5. Calculating the Transmittance Spectrum

Now suppose we have a physical structure placed between an incident wave and an output region.

We want to calculate how much power passes through the structure at different frequencies.

The spectral transmitted power is

$$
P_t(\omega)=\mathrm{Re}\left[\hat{\mathbf{n}}\cdot\int_A\mathbf{E}_{\omega}^{*}\times\mathbf{H}_{\omega}\,dA\right]
$$

However, transmitted power alone does not tell us the fraction of incident power that has passed through the structure.

We must normalize it by the incident power.

Therefore,

$$
\boxed{T(\omega)=\frac{P_t(\omega)}{P_{\mathrm{inc}}(\omega)}}
$$

### 5.1 Why do we need a reference simulation?

To calculate the incident power, MEEP uses a normalization simulation.

We perform two simulations.

**Simulation 1: Reference simulation**

Run the simulation with the incident source but without the scattering structure.

This gives us the incident power spectrum.

**Simulation 2: Structure simulation**

Run the simulation again with the actual scattering structure.

This gives us the transmitted power spectrum.

We then calculate

$$
\boxed{T(\omega)=\frac{P_{\mathrm{structure}}(\omega)}{P_{\mathrm{reference}}(\omega)}}
$$

The reference simulation must represent the same incident excitation under the same numerical conditions.

For example, in the official MEEP waveguide-bend tutorial, the straight waveguide is used as the reference geometry, while the bent waveguide is used as the structure under investigation [2].

This normalization removes the frequency dependence of the source amplitude.

In other words, we are measuring the response of the structure rather than simply measuring how strongly the source emits at each frequency.

---

## 6. Calculating the Reflectance Spectrum

Calculating reflectance is slightly more complicated than calculating transmittance.

The reason is that the incident and reflected waves travel through the same region of space.

Consider a wave propagating along the positive $x$-direction towards a scattering structure.

At the input side, the electric field consists of two contributions:

$$
\mathbf{E}_{\mathrm{total}}=\mathbf{E}_{\mathrm{incident}}+\mathbf{E}_{\mathrm{reflected}}
$$

Similarly,

$$
\mathbf{H}_{\mathrm{total}}=\mathbf{H}_{\mathrm{incident}}+\mathbf{H}_{\mathrm{reflected}}
$$

Suppose we place a flux monitor between the source and the structure.

The monitor records both the incident and reflected fields.

We might think that we can simply measure the flux in the backward direction to obtain the reflected power.

But this would be incorrect.

### 6.1 Why is backward flux not enough?

The Poynting vector is calculated from the cross product of the electric and magnetic fields.

Therefore, when both incident and reflected fields exist at the same location, the total flux contains interference terms.

For example,

$$
\begin{aligned}
\mathbf{E}_{\mathrm{total}}^{*}\times \mathbf{H}_{\mathrm{total}}
={}&\mathbf{E}_i^{*}\times\mathbf{H}_i
+\mathbf{E}_i^{*}\times\mathbf{H}_r
+\mathbf{E}_r^{*}\times\mathbf{H}_i
+\mathbf{E}_r^{*}\times\mathbf{H}_r
\end{aligned}
$$

The first term corresponds to incident power.

The last term corresponds to reflected power.

The middle two terms represent interference between the incident and reflected fields.

Consequently, simply measuring backward flux does not isolate the reflected power.

Likewise, subtracting incident power from the total backward flux does not generally remove the interference terms.

We need a different approach.

### 6.2 Subtract the incident fields first

The solution is to subtract the Fourier-transformed incident fields from the total fields.

Let $\mathbf{E}_{\omega}^{(0)}$ and $\mathbf{H}_{\omega}^{(0)}$ represent the electric and magnetic fields obtained from the reference simulation without the scattering structure.

The fields associated with reflection or scattering can then be obtained as

$$
\mathbf{E}_{\omega}^{(r)}=\mathbf{E}_{\omega}-\mathbf{E}_{\omega}^{(0)}
$$

and

$$
\mathbf{H}_{\omega}^{(r)}=\mathbf{H}_{\omega}-\mathbf{H}_{\omega}^{(0)}
$$

We can now calculate the reflected power:

$$
P_r(\omega)=\mathrm{Re}\left[\hat{\mathbf n}\cdot\int_A
(\mathbf E_{\omega}^{(r)})^{*}\times
\mathbf H_{\omega}^{(r)}\,dA\right]
$$

This expression gives us the flux associated with the reflected or scattered fields at the input-side monitor.

Finally, the reflectance is

$$
\boxed{R(\omega)=\frac{P_r(\omega)}{P_{\mathrm{inc}}(\omega)}}
$$

Be careful with the sign.

For a wave incident along the positive $x$-direction, the reflected wave propagates along the negative $x$-direction. Since MEEP normally calculates flux in the positive coordinate direction, the reflected flux will have a negative sign.

Therefore, in that configuration, we use

$$
R(\omega)=-rac{P_{\mathrm{reflected}}(\omega)}{P_{\mathrm{incident}}(\omega)}
$$

The sign depends on the monitor orientation and the direction of propagation [2, 3].

---

## 7. How to Subtract Incident Fields in MEEP

The theoretical procedure is clear, but how do we actually perform this subtraction in MEEP?

MEEP provides two particularly useful functions:

```python
sim.get_flux_data(flux)
```

and

```python
sim.load_minus_flux_data(flux, data)
```

The first function stores the Fourier-transformed fields associated with a flux monitor.

The second function loads those fields with a negative sign, so that they are subtracted from the fields accumulated during a subsequent simulation.

Let's understand the workflow.

### Step 1: Perform the reference simulation

First, set up the reference structure without the scattering object.

Define the reflection and transmission monitors.

For example:

```python
refl = sim.add_flux(
    fcen, df, nfreq, refl_fr
)

tran = sim.add_flux(
    fcen, df, nfreq, tran_fr
)
```

Run the simulation until the fields have sufficiently decayed:

```python
sim.run(
    until_after_sources=
    mp.stop_when_fields_decayed(
        50,
        mp.Ez,
        decay_point,
        1e-3
    )
)
```

We need to continue running after the source has stopped because the electromagnetic pulse still needs time to propagate through the computational domain.

This is particularly important when the structure supports resonant modes that retain energy for a relatively long time.

### Step 2: Store the reference fields

Now save the Fourier-transformed fields at the reflection plane:

```python
incident_refl_data = sim.get_flux_data(refl)
```

We also store the incident power at the reference transmission plane:

```python
incident_power = mp.get_fluxes(tran)
```

### Step 3: Reset the simulation and add the structure

Now reset MEEP and set up the second simulation with the actual scattering structure.

We must use the same numerical discretization and source time profile.

In particular, the reference and structure simulations should have matching:

- Computational cell dimensions.
- Grid resolution.
- Courant factor.
- Boundary conditions and PML configuration.
- Source position and time profile.
- Reflection monitor position and geometry.

The reflection monitor must also be at the same position relative to the source so that the Fourier-transformed incident fields have matching phases.

### Step 4: Subtract the incident fields

After creating the reflection monitor in the second simulation, load the previously stored reference fields with a negative sign:

```python
sim.load_minus_flux_data(
    refl,
    incident_refl_data
)
```

This instructs MEEP to subtract the incident Fourier-transformed fields from the fields accumulated in the new simulation.

### Step 5: Run the structure simulation

Now run the simulation:

```python
sim.run(
    until_after_sources=
    mp.stop_when_fields_decayed(
        50,
        mp.Ez,
        decay_point,
        1e-3
    )
)
```

Finally, obtain the reflected and transmitted fluxes:

```python
reflected_power = mp.get_fluxes(refl)

transmitted_power = mp.get_fluxes(tran)

frequencies = mp.get_flux_freqs(refl)
```

We can then normalize these quantities using the incident power.

This is the basic procedure demonstrated in the official MEEP waveguide-bend tutorial [2].

**Important:** `get_flux_data` returns an opaque data object representing Fourier-transformed fields, not simply a list of incident power values. The subtraction operates on the field Fourier transforms before MEEP calculates the reflected flux.

---

## 8. An Important Distinction: Why Don't We Subtract Incident Fields for Transmission?

At this point, you might have another question.

If we subtract incident fields to calculate reflection, why don't we do the same thing when calculating transmission?

The reason is the location of the monitors.

On the input side of the structure, both incident and reflected waves are present.

On the output side, in the usual transmission setup, we measure only the outgoing transmitted fields.

Therefore, there is no need to subtract the incident fields at the transmission monitor.

This gives us an important practical rule:

- **Reflection monitor:** Subtract the reference incident fields.
- **Transmission monitor:** Directly calculate the transmitted flux.

This distinction is particularly important when designing your MEEP simulation.

---

## 9. An Alternative: Padé Approximation

The Fourier-transform approach discussed above is the standard method for calculating broadband spectra in MEEP.

However, there are other possible approaches to time-series analysis.

One interesting technique is the **Padé approximation**.

The basic idea is to approximate a function using a ratio of two polynomials:

$$
F(z)\approx\frac{a_0+a_1z+\cdots+a_Mz^M}{1+b_1z+\cdots+b_Nz^N}
$$

By constructing an appropriate rational approximation to a field time series, we can obtain an estimate of its frequency response.

This can be particularly useful when the spectrum contains very sharp resonant peaks.

Why?

A direct Fourier transform generally requires a sufficiently long time record to resolve narrow spectral features.

A Padé approximation can sometimes extract these resonant features from a much shorter time record.

For example, Guo, Li, and Huang demonstrated the use of FDTD combined with Padé approximation to calculate resonant frequencies and quality factors of cavities [4].

However, there is an important practical limitation:

**MEEP does not provide a built-in Padé calculation for this purpose.**

You can output the field time series at a point and perform the Padé approximation separately using an appropriate numerical implementation.

For ordinary transmittance and reflectance calculations, MEEP's built-in Fourier-transform-based flux monitors are generally the appropriate starting point [1].

---

## 10. Energy Conservation: Connecting Transmission, Reflection, and Absorption

There is another useful physical relationship between transmittance and reflectance.

For a lossless system where all outgoing power channels are accounted for,

$$
\boxed{R+T=1}
$$

This means that the total incident power is distributed between reflected and transmitted power.

For a system with absorption, the relationship becomes

$$
\boxed{R+T+A=1}
$$

where $A$ is the absorbed fraction of incident power.

Therefore,

$$
A=1-R-T
$$

However, we need to be careful when interpreting this expression.

In a waveguide bend, for example, some power may be scattered out of the guided mode and radiated into the surrounding space.

If our monitors measure only the reflected and transmitted guided modes, then $1-R-T$ represents the power lost from those guided channels. It may include radiation and scattering losses, not just material absorption.

Similarly, for a metasurface with multiple diffraction orders, we must account for all relevant transmitted and reflected diffraction channels before applying a complete power-conservation relation.

This is especially important when studying optical metasurfaces and periodic nanostructures.

---

## 11. Practical Considerations for Reliable Spectra

Before trusting a calculated transmittance or reflectance spectrum, there are several numerical considerations worth checking.

### 11.1 Source bandwidth

Only calculate reliable spectra within the frequency range where the source has sufficient spectral amplitude.

If the incident power is nearly zero at a particular frequency, dividing transmitted or reflected power by that small value can produce meaningless results.

### 11.2 Simulation duration

A broadband pulse does not mean that the simulation can be stopped immediately after the source turns off.

The electromagnetic fields may continue propagating or remain trapped in resonant structures.

The simulation must run long enough for the relevant fields to decay.

This becomes especially important for high-$Q$ resonators.

### 11.3 Flux-monitor placement

Place the flux monitors outside the PML region.

For reflection calculations, the monitor must be positioned on the input side of the structure.

For transmission calculations, it must be positioned on the output side.

The reference and structure simulations must use matching reflection-monitor positions.

### 11.4 Numerical convergence

A spectrum may look smooth without being numerically accurate.

It is useful to repeat the calculation with:

- Higher spatial resolution.
- Different PML thicknesses.
- Larger computational domains.
- Longer simulation times.
- More frequency points.

Then compare the resulting spectra.

This is particularly important for narrow resonances, where even a small numerical error can shift the resonant frequency or change the apparent linewidth.

### 11.5 Frequency and wavelength

MEEP normally specifies frequency as

$$
f=\frac{1}{\lambda}
$$

when the chosen length unit is the reference length and $c=1$.

Angular frequency is

$$
\omega=2\pi f
$$

Therefore, if we calculate a spectrum against frequency but want to plot it against wavelength, we must convert:

$$
\boxed{\lambda=\frac{1}{f}}
$$

Remember that a uniformly spaced frequency array will not produce a uniformly spaced wavelength array.

---

## 12. Summary

We have discussed how MEEP calculates transmittance and reflectance spectra using the Fourier transforms of electromagnetic fields.

The main ideas are:

1. The Poynting vector describes electromagnetic power flow.
2. A short broadband pulse can be used to obtain responses over a range of frequencies in one simulation.
3. We must Fourier-transform the electric and magnetic fields separately before calculating spectral Poynting flux.
4. Transmittance is calculated by normalizing transmitted power against incident power.
5. Reflectance requires subtraction of the incident Fourier-transformed fields because incident and reflected waves coexist on the input side.
6. MEEP provides `add_flux`, `get_flux_data`, and `load_minus_flux_data` to perform these calculations efficiently.
7. Simulation duration, source bandwidth, monitor placement, and numerical convergence all influence the accuracy of the spectra.

Understanding this workflow is essential for studying the optical response of nanophotonic structures.

For example, when investigating dielectric meta-atoms, you will often need to calculate their transmittance and reflectance spectra to identify resonances and understand their frequency-dependent behaviour.

Eventually, these calculations will become important when constructing a meta-atom library for metalens design.

---

# Practice Questions

Try answering these questions without looking at the explanations above.

## Part A: Conceptual Questions

**1.** What is the physical meaning of transmittance and reflectance?

**2.** What does the Poynting vector represent?

**3.** Why do we integrate the normal component of the Poynting vector over a surface to calculate transmitted power?

**4.** Why is a short broadband pulse more efficient than running separate simulations at many individual frequencies?

**5.** What determines the useful frequency range of a broadband FDTD simulation?

**6.** Why can't we directly Fourier-transform the time-dependent Poynting vector to obtain the spectral power?

**7.** Why do we need to calculate the Fourier transforms of the electric and magnetic fields separately?

## Part B: Mathematical Questions

**8.** Write the mathematical expression for the frequency-domain Poynting flux used in MEEP. Explain the role of complex conjugation.

**9.** Write the discrete Fourier-transform expression for a time-dependent field sampled at intervals of $\Delta t$.

**10.** Derive the expression for transmittance in terms of transmitted and incident power.

**11.** Why does the total Poynting flux contain interference terms when incident and reflected waves are present simultaneously?

**12.** Derive the expression for the reflected power after subtracting the incident Fourier-transformed fields.

**13.** A normally incident wave propagates along the positive $x$-direction. A reflected wave propagates along the negative $x$-direction. What sign should its flux have if the monitor measures positive-$x$ flux?

## Part C: MEEP Implementation Questions

**14.** What is the purpose of `sim.add_flux()`?

**15.** What information is returned by `mp.get_fluxes()` and `mp.get_flux_freqs()`?

**16.** What is the difference between `sim.get_flux_data()` and `mp.get_fluxes()`?

**17.** What does `sim.load_minus_flux_data()` do?

**18.** Why must the reference and structure simulations use the same spatial discretization, Courant factor, and source time profile?

**19.** Why must the reflection monitor have the same position relative to the source in both simulations?

**20.** Why do we need to continue a simulation after the source has turned off?

## Part D: Application Questions

**21.** You want to calculate the transmission spectrum of a dielectric nanopillar. Describe the two simulations required and explain how you would normalize the transmitted power.

**22.** You want to calculate the reflectance spectrum of a dielectric interface. Why is measuring backward flux alone insufficient?

**23.** Suppose the incident power at a particular frequency is almost zero. What problem can this introduce when calculating transmittance?

**24.** For a lossless structure with all outgoing channels accounted for, what relationship should hold between reflectance and transmittance?

**25.** Suppose you calculate $R=0.25$ and $T=0.60$. Assuming all other incident power is absorbed and there are no unaccounted outgoing channels, calculate the absorptance.

**26.** What is the purpose of a Padé approximation, and why might it be useful when studying high-$Q$ optical resonators?

---

## Answer Key

<details>
<summary>Click to reveal the answers</summary>

### Part A

1. Transmittance is the fraction of incident power transmitted through a structure. Reflectance is the fraction reflected by it.
2. It describes the direction and magnitude of electromagnetic energy flow per unit area.
3. Only the component normal to the surface contributes to power crossing that surface.
4. A broadband pulse contains multiple frequency components, allowing the response over its bandwidth to be calculated in one simulation.
5. The source bandwidth and the numerical accuracy of the calculated response.
6. Because the Poynting vector is a product of two time-dependent fields. The Fourier transform of a product is not the pointwise product of the individual Fourier transforms.
7. To obtain the frequency-domain fields needed to construct the spectral Poynting flux.

### Part B

8.

$$
P(\omega)=\mathrm{Re}\left[\hat{\mathbf n}\cdot\int_A\mathbf E_\omega^*\times\mathbf H_\omega\,dA\right]
$$

Complex conjugation is part of the frequency-domain Poynting-flux expression and is used to calculate real power flow.

9.

$$
\tilde f(\omega)=\frac{1}{\sqrt{2\pi}}\sum_n e^{i\omega n\Delta t}f(n\Delta t)\Delta t
$$

10.

$$
T(\omega)=\frac{P_t(\omega)}{P_{\mathrm{inc}}(\omega)}
$$

11. Because expanding the cross product produces incident-reflected cross terms in addition to the individual incident and reflected power terms.

12.

$$
P_r(\omega)=\mathrm{Re}\left[\hat{\mathbf n}\cdot\int_A
(\mathbf E_{\omega}-\mathbf E_{\omega}^{(0)})^*
\times
(\mathbf H_{\omega}-\mathbf H_{\omega}^{(0)})\,dA\right]
$$

13. Negative flux.

### Part C

14. It creates a flux monitor that accumulates Fourier-transformed field components over specified frequencies and calculates spectral flux.
15. `get_fluxes()` returns flux values, while `get_flux_freqs()` returns their corresponding frequencies.
16. `get_flux_data()` returns the Fourier-transformed field data required for subtraction or reuse. `get_fluxes()` returns the calculated spectral flux.
17. It loads previously saved Fourier-transformed fields with a negative sign, subtracting them from subsequently accumulated fields.
18. To ensure that the reference and structure simulations have matching numerical conditions and field representations.
19. To ensure that the incident fields have matching phases and can be correctly subtracted.
20. Because electromagnetic waves may still be propagating or resonating after the source has stopped.

### Part D

21. First, perform a reference simulation to determine the incident power spectrum. Then simulate the nanopillar and calculate transmitted power. Divide the transmitted spectrum by the incident spectrum.
22. Because backward flux contains interference between the incident and reflected fields. The incident Fourier-transformed fields must first be subtracted.
23. Division by nearly zero incident power can amplify numerical errors and produce unreliable spectral ratios.
24.

$$
R+T=1
$$

25.

$$
A=1-R-T
$$

$$
A=1-0.25-0.60=0.15
$$

Therefore, absorptance is 15%.

26. Padé approximation uses a rational-function approximation of a time series to estimate its frequency response. It can help identify sharp resonances from relatively short time records.

</details>

---

## References

**[1] MEEP Documentation — Introduction: Transmittance/Reflectance Spectra.**

The primary reference for the mathematical derivation, Fourier-transform procedure, transmission normalization, and incident-field subtraction.

[https://meep.readthedocs.io/en/latest/Introduction/](https://meep.readthedocs.io/en/latest/Introduction/)

**[2] MEEP Documentation — Python Tutorial: Transmittance Spectrum of a Waveguide Bend.**

A practical example demonstrating two simulations, flux monitors, reference-field subtraction, and plotting of transmission, reflection, and loss spectra.

[https://meep.readthedocs.io/en/latest/Python_Tutorials/Basics/](https://meep.readthedocs.io/en/latest/Python_Tutorials/Basics/)

**[3] MEEP Documentation — Python User Interface: Flux Spectra.**

Technical documentation for `add_flux`, `get_fluxes`, `get_flux_freqs`, `get_flux_data`, and `load_minus_flux_data`.

[https://meep.readthedocs.io/en/latest/Python_User_Interface/](https://meep.readthedocs.io/en/latest/Python_User_Interface/)

**[4] W.-H. Guo, W.-J. Li, and Y.-Z. Huang, "Computation of resonant frequencies and quality factors of cavities by FDTD technique and Padé approximation," IEEE Microwave and Wireless Components Letters, 11(5), 223–225 (2001).**

[https://doi.org/10.1109/7260.923035](https://doi.org/10.1109/7260.923035)

**[5] A. F. Oskooi et al., "Meep: A flexible free-software package for electromagnetic simulations by the FDTD method," Computer Physics Communications, 181(3), 687–702 (2010).**

[https://doi.org/10.1016/j.cpc.2009.11.008](https://doi.org/10.1016/j.cpc.2009.11.008)
