---
title: 'Steering a Reflection with a Holographic Metasurface'
permalink: /posts/2027/01/Steering-a-Reflection-with-a-Holographic-Metasurface/
tags:
  - Tutorial
  - LyceanEM
  - Electromagnetics
  - Metasurfaces
---

A flat metal plate reflects a radar signal like a mirror. If each small patch of the surface adds its own phase shift, the same plate can send the reflection somewhere else.

---

DRAFT FOR REVIEW. Drafted from the LyceanEM documentation; please check the physics and wording before publishing.
{: .notice--warning}

The idea
--------
A mirror reflects at the angle of incidence because every point on it reflects with the same phase. A metasurface is covered in small cells, each of which reflects with a chosen phase. A steady change of phase across the surface tilts the reflected beam, in the same way that a phased array steers a transmitted one.

Designing the surface
---------------------
In LyceanEM, `holographic_beamforming` works out the amplitude and phase that each triangle of a surface needs to turn an incoming wave into a chosen set of beams. The [holographic metasurface example](https://documentation.lyceanem.com/en/latest/auto_examples/13_holographic_metasurface.html) designs a plate that sends its reflection 40° away from broadside at 10 GHz.

A few phase states are enough
-----------------------------
Real cells offer only a few phase states. The example measures how closely each quantised design matches the ideal one:

| Phase states | Fidelity |
|---|---|
| 1 bit (2 states) | 0.373 |
| 2 bits (4 states) | 0.732 |
| 3 bits (8 states) | 0.838 |

A 1-bit surface cannot tell left from right, so it splits the power between +40° and −40°. With 2 or 3 bits the mirror-image beam is suppressed.

The result
----------
Seen face on, the bare metal plate returns 16.7 dBsm. With a 2-bit surface the face-on return falls by 21.6 dB.

**Try it yourself:** run the [holographic metasurface example](https://documentation.lyceanem.com/en/latest/auto_examples/13_holographic_metasurface.html), then the [optimisation example](https://documentation.lyceanem.com/en/latest/auto_examples/14_optimise_metasurface.html).
