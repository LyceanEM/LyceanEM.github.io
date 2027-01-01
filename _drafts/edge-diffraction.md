---
title: 'What Physical Optics Misses at an Edge'
permalink: /posts/2027/01/What-Physical-Optics-Misses-at-an-Edge/
tags:
  - Tutorial
  - LyceanEM
  - Electromagnetics
  - Radar Cross Section
---

Physical optics is fast and works well near the main reflection from a large object, but it gets the pattern wrong between the sidelobes. The missing piece is the current that flows near the edges.

---

DRAFT FOR REVIEW. Drafted from the LyceanEM documentation; please check the physics and wording before publishing.
{: .notice--warning}

The physical optics assumption
------------------------------
Physical optics assumes that the current on a lit surface is the current an infinite flat conductor would carry at that point, and that the current in shadow is zero. The scattered field is then an integral of that current over the surface.

This works in the middle of a large plate. It fails close to an edge, where the true current is disturbed by the edge itself. That extra "fringe" current is small, but it radiates in directions where the physical optics contributions cancel.

What goes wrong
---------------
The [LyceanEM theory page on edges](https://documentation.lyceanem.com/en/latest/theory/edges.html) sums up the result of leaving the fringe current out: nulls that are too deep, sidelobes off by several dB, and nothing in the shadow of an edge.

Adding the edges back
---------------------
LyceanEM adds the fringe contribution as equivalent currents that run along each edge, following Michaeli and Ufimtsev's physical theory of diffraction. The fringe current is the exact current of the local wedge minus its physical optics part, so nothing is counted twice. It is switched on with `Physics(edges=True)`.

How much it matters
-------------------
For the monostatic radar cross section of a plate 3 by 10 wavelengths across, compared with a moment-method solution from 0° to 86°:

| Model | Result |
|---|---|
| Physical optics alone | Nulls more than 20 dB too deep |
| Physical optics with edge currents | Within 0.20 dB |

Limits
------
The edge term is first order, so diffraction from one edge to another is not included. It applies to perfectly conducting edges only.

**Try it yourself:** run the [edges, creeping waves and materials example](https://documentation.lyceanem.com/en/latest/auto_examples/11_edges_creeping_and_cell_materials.html).
