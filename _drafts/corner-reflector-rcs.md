---
title: 'Radar Cross Section of a Corner Reflector'
permalink: /posts/2027/01/Radar-Cross-Section-of-a-Corner-Reflector/
tags:
  - Tutorial
  - LyceanEM
  - Electromagnetics
  - Radar Cross Section
---

Two metal plates joined at a right angle send a radar signal straight back to its source over a wide range of angles. Modelling one shows why a single reflection is not enough.

---

DRAFT FOR REVIEW. Drafted from the LyceanEM documentation; please check the physics and wording before publishing.
{: .notice--warning}

Start with one plate
--------------------
A flat plate of area $A$ seen face on has a radar cross section of

$$\sigma=\dfrac{4\pi A^{2}}{\lambda^{2}}$$

The return is strong but narrow. Turn the plate a few degrees and it falls away quickly.

Add a second plate
------------------
A dihedral corner reflector is two plates at a right angle. A ray that strikes one plate reflects onto the other and leaves parallel to the direction it arrived from. For two plates of width $a$ and height $b$, geometrical optics gives the peak return, along the bisector of the corner, as

$$\sigma=\dfrac{8\pi a^{2}b^{2}}{\lambda^{2}}$$

Why the second bounce matters
-----------------------------
The return that makes a corner reflector useful is the double bounce. A model that stops after one reflection misses it. The [monostatic RCS example](https://documentation.lyceanem.com/en/latest/auto_examples/09_monostatic_rcs.html#dihedral) compares one-bounce and two-bounce results for a dihedral of two 4 by 4 wavelength plates at 10 GHz.

The result
----------
On the bisector the geometrical optics formula gives 7.6 dBsm. LyceanEM with two bounces gives 5.8 dBsm. Physical optics sits a little below geometrical optics at this size because the plate edges cut short the field of the first bounce.

**Try it yourself:** run the [monostatic RCS example](https://documentation.lyceanem.com/en/latest/auto_examples/09_monostatic_rcs.html).
