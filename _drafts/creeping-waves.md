---
title: 'Creeping Waves on a Sphere'
permalink: /posts/2027/01/Creeping-Waves-on-a-Sphere/
tags:
  - Tutorial
  - LyceanEM
  - Electromagnetics
  - Radar Cross Section
---

The radar cross section of a metal sphere ripples as the frequency changes. The ripple comes from a wave that travels around the back of the sphere, and physical optics cannot see it.

---

DRAFT FOR REVIEW. Drafted from the LyceanEM documentation; please check the physics and wording before publishing.
{: .notice--warning}

The sphere as a test case
-------------------------
A perfectly conducting sphere is one of the few shapes with an exact solution, the Mie series. For a sphere of radius $a$ much larger than the wavelength, the radar cross section settles towards its geometric area, $\pi a^{2}$. On the way there it oscillates around that value.

Where the ripple comes from
---------------------------
Physical optics sets the surface current to zero in the shadow, with a sharp step at the shadow boundary. On a real sphere the current changes smoothly across that boundary and continues into the shadow as a creeping wave. The wave follows the surface around the back, shedding energy as it goes, and some of it returns towards the radar. It arrives later than the front-face reflection, so the two move in and out of phase as the frequency changes.

Adding it to the model
----------------------
`Physics(creeping=True)` replaces the physical optics current on the smooth, convex, conducting parts of a mesh with a Fock current, which includes the smooth transition and the creeping wave. The [theory page](https://documentation.lyceanem.com/en/latest/theory/creeping.html) gives the derivation.

How much it matters
-------------------
Against the Mie series, for spheres with $ka$ from 8 to 20:

| Model | Largest error |
|---|---|
| Physical optics alone | 1.08 dB |
| Physical optics with creeping waves | 0.27 dB |

The effect is larger away from backscatter. For the bistatic cross section at $ka = 10$ from 0° to 120°, the largest error falls from 6.1 dB to 0.59 dB.

Limits
------
The method is accurate from about $ka = 8$ upwards, and applies to perfect conductors only.

**Try it yourself:** run the [edges, creeping waves and materials example](https://documentation.lyceanem.com/en/latest/auto_examples/11_edges_creeping_and_cell_materials.html).
