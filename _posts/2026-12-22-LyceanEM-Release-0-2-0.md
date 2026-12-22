---
title: 'LyceanEM Release 0.2.0'
date: 2026-11-22
permalink: /posts/2026/12/LyceanEM-Release-0-2-0/
tags:
  - LyceanEM
  - Electromagnetics
  - Antenna Arrays
  - Simulation
  - Space Based Solar Power
  - PyVista
---

# LyceanEM 0.2: rewritten from the ground up

LyceanEM 0.2 has been rewritten to run on any computer, with or without a graphics card, and needs no compiler to install. It adds materials per triangle, edge diffraction, creeping waves, multistatic radar cross section and holographic beamforming, and its documentation now has interactive 3D figures.

----------------------------

# LyceanEM 0.2: rewritten from the ground up

LyceanEM 0.2 is out. It is a ground-up rewrite of the open-source Python package for modelling electromagnetic (EM) radiation and scattering on structures many wavelengths across. Install it with `pip install lyceanem`, or from the LyceanEM conda channel.

LyceanEM is built for three kinds of problem. The first is rapid virtual prototyping of antenna arrays on vehicles, satellites and other platforms. The second is power beaming and interference, including space-to-ground links over thousands of kilometres, and the third is radar cross section (RCS).

Every model works on arbitrary triangle meshes, from aircraft and shaped reflectors to whole buildings. Version 0.2 replaces the compiled CUDA and Numba code of the 0.1 series with a pure-Python package that runs on graphics processing units (GPUs) and central processing units (CPUs). It adds materials, edge diffraction, creeping waves and holographic beamforming, and the documentation now has 3D figures you can turn and zoom in your browser.

[Interactive Figures](/files/lyceanem-0.2-embeds.html)

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_05_array_beamforming_002.vtksz"
    title="Interactive 3D view: a conformal array on a UAV forming one beam"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    Figure 1. A conformal array on an uncrewed aerial vehicle (UAV) forming one beam, with a peak
    directivity of 19.4 dBi, from
    <a href="https://documentation.lyceanem.com/en/latest/auto_examples/05_array_beamforming.html#one-beam">example 5</a>.
    Drag to turn it and scroll to zoom, or
    <a href="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_05_array_beamforming_002.vtksz" target="_blank" rel="noopener">open it full screen</a>.
  </figcaption>
</figure>

Figure 1. A conformal array on an uncrewed aerial vehicle (UAV) forming one beam, with a peak directivity of 19.4 dBi, from [example 5](https://documentation.lyceanem.com/en/latest/auto_examples/05_array_beamforming.html#one-beam). Open the [interactive scene](https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_05_array_beamforming_002.vtksz) to turn and zoom it.

## A new engine: Dr.Jit and NumPy

The physics in 0.2 is written once and runs on two engines. [Dr.Jit](https://github.com/mitsuba-renderer/drjit), with Mitsuba 3 for ray tracing, compiles LyceanEM’s Python into fused kernels for NVIDIA GPUs (CUDA with OptiX) or for CPUs (LLVM with Embree). A NumPy engine runs anywhere and serves as the reference that the Dr.Jit engine is tested against.

The package is now pure Python, so there is no CUDA toolkit to set up and no compiler to install. `pip install lyceanem` gives the NumPy engine on any machine, and `pip install "lyceanem[gpu]"` adds Dr.Jit and Mitsuba. With `engine="auto"`, LyceanEM picks the fastest engine it finds.

Larger problems no longer run out of memory. Every model splits its work to fit a memory budget, which by default is half the available memory, within any cgroup or Slurm limit on a cluster. If a launch still runs out of memory, LyceanEM halves it and tries again. Ray visibility is stored as one bit per pair and reused across frequencies and bounces, so a frequency sweep traces its rays only once. The [engines and performance guide](https://documentation.lyceanem.com/en/latest/user_guide/engines.html) has the details.

## New physics, checked against independent references

The default is unchanged and stays the fastest path: physical optics, with every mesh a perfect electric conductor (PEC) unless you give it a material. Everything else is switched on when you need it, and each new mechanism is checked in the test suite against a reference that shares no code with LyceanEM.

- **Materials per triangle.** A surface can carry an isotropic impedance, an anisotropic (tensor) impedance or a stack of layers on a backing, and each can change from triangle to triangle. Materials can be read straight from a meshio mesh’s cell data.
- **More bounces.** Iterative physical optics follows the field through up to three bounces. A two-bounce dihedral matches an independent physical-optics code to 0.01 dB.
- **Edge diffraction.** `Physics(edges=True)` adds Michaeli equivalent edge currents at open boundaries and sharp edges. The monostatic RCS of a 3 by 10 wavelength plate then stays within 0.20 dB of a moment-method solution from 0° to 86°.
- **Creeping waves.** `Physics(creeping=True)` adds Fock currents on the smooth convex parts of any mesh. For spheres from ka = 8 to 20, the error against the Mie series falls from 1.08 dB with physical optics alone to 0.27 dB.
- **Multistatic RCS.** `multistatic_rcs` returns the bistatic scattering matrix for every pair of transmit and receive directions, and `monostatic_rcs` now accepts targets with mixed materials.
- **Long paths.** Every mesh and point set has its own float64 origin, so the path between them is exact even for space-based solar power links. At 3,600 km and 5.8 GHz, plain float32 coordinates would give a 104° root-mean-square (RMS) phase error. In the [space-to-ground example](https://documentation.lyceanem.com/en/latest/auto_examples/10_space_to_ground_link.html), the modelled power density at nadir matches the link budget to five significant figures.

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_12_surface_materials_006.vtksz"
    title="Interactive 3D view: a plate with a different material in each quarter"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    Figure 2. One 8 by 8 wavelength plate with a different material in each quarter: a perfect
    conductor, a 200 &Omega; resistive sheet, a fibre-skin tensor impedance and a magnetic absorber
    stack, from
    <a href="https://documentation.lyceanem.com/en/latest/auto_examples/12_surface_materials.html#all-four-on-one-mesh">example 12</a>.
    Drag to turn it and scroll to zoom, or
    <a href="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_12_surface_materials_006.vtksz" target="_blank" rel="noopener">open it full screen</a>.
  </figcaption>
</figure>

Figure 2. One 8 by 8 wavelength plate with a different material in each quarter: a perfect conductor, a 200 Ω resistive sheet, a fibre-skin tensor impedance and a magnetic absorber stack, from [example 12](https://documentation.lyceanem.com/en/latest/auto_examples/12_surface_materials.html#all-four-on-one-mesh). Open the [interactive scene](https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_12_surface_materials_006.vtksz) to turn and zoom it.

The [theory pages](https://documentation.lyceanem.com/en/latest/theory/index.html) give the derivations and references for each mechanism, including [edge currents](https://documentation.lyceanem.com/en/latest/theory/edges.html) and [creeping waves](https://documentation.lyceanem.com/en/latest/theory/creeping.html). [Example 11](https://documentation.lyceanem.com/en/latest/auto_examples/11_edges_creeping_and_cell_materials.html) uses edge currents, creeping waves and materials per triangle together. Edge currents and creeping waves are for perfect conductors only in this release. Transmission through materials, for radomes and lenses, is not modelled yet and is planned for a future release.

## Holographic beamforming on surfaces

LyceanEM 0.2 can now design surfaces as well as analyse them. `holographic_beamforming` works out the amplitude and phase each triangle of a surface needs to turn an incoming plane wave, or the field of any antenna, into beams, foci and nulls. `select_metatoms` then places the closest unit cell from a library on each triangle, and the realised design can be fed back into every scattering model.

In [example 13](https://documentation.lyceanem.com/en/latest/auto_examples/13_holographic_metasurface.html), a metasurface sends a flat plate’s specular radar return somewhere harmless. With 2-bit phase states, the face-on return drops 21.6 dB below that of the bare metal plate.

The design can also be optimised directly. The scattering operator is differentiable with Dr.Jit, so [example 14](https://documentation.lyceanem.com/en/latest/auto_examples/14_optimise_metasurface.html) uses gradient descent to keep the radar cross section low over a span of radar looks. For surfaces with only a few phase or amplitude states, `optimise_quantised_weights` chooses the states of all the cells together, which keeps nulls that cell-by-cell rounding fills in ([example 15](https://documentation.lyceanem.com/en/latest/auto_examples/15_quantised_weights.html)). The [holography guide](https://documentation.lyceanem.com/en/latest/user_guide/holography.html) covers the whole workflow.

## Interactive 3D plots

Plotting now uses [PyVista](https://docs.pyvista.org) in place of matplotlib. You can draw scenes and meshes with their normals, 3D patterns over the platform that carries them, azimuth-elevation maps and line graphs. Every result also converts to PyVista datasets with `to_pyvista()`, for your own plots.

The documentation’s 3D figures now have an Interactive Scene tab, like PyVista’s own documentation. Open the tab, drag to turn the model and scroll to zoom. Every figure in this post links to its interactive scene, and here are three more.

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/_figures/quickstart_horn_pattern.vtksz"
    title="Interactive 3D view: a horn and its beam"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    Figure 3. A horn and its beam, drawn as a 3D surface with a peak directivity of 20.3 dBi, from
    <a href="https://documentation.lyceanem.com/en/latest/getting_started/quickstart.html#the-result">the quick start</a>.
    Drag to turn it and scroll to zoom, or
    <a href="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/_figures/quickstart_horn_pattern.vtksz" target="_blank" rel="noopener">open it full screen</a>.
  </figcaption>
</figure>

Figure 3. A horn and its beam, drawn as a 3D surface with a peak directivity of 20.3 dBi, from [the quick start](https://documentation.lyceanem.com/en/latest/getting_started/quickstart.html#the-result). Open the [interactive scene](https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/_figures/quickstart_horn_pattern.vtksz) to turn and zoom it.

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_02_coherently_polarised_array_003.vtksz"
    title="Interactive 3D view: the far-field pattern of a UAV's conformal aperture"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    Figure 4. The far-field pattern of the UAV's conformal aperture with every element excited in
    phase, drawn over the UAV body that blocks part of it, from
    <a href="https://documentation.lyceanem.com/en/latest/auto_examples/02_coherently_polarised_array.html#plots">example 2</a>.
    Drag to turn it and scroll to zoom, or
    <a href="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_02_coherently_polarised_array_003.vtksz" target="_blank" rel="noopener">open it full screen</a>.
  </figcaption>
</figure>

Figure 4. The far-field pattern of the UAV's conformal aperture with every element excited in phase, drawn over the UAV body that blocks part of it, from [example 2](https://documentation.lyceanem.com/en/latest/auto_examples/02_coherently_polarised_array.html#plots). Open the [interactive scene](https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_02_coherently_polarised_array_003.vtksz) to turn and zoom it.

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_09_monostatic_rcs_002.vtksz"
    title="Interactive 3D view: a dihedral corner reflector"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    Figure 5. A dihedral corner reflector of two 4 by 4 wavelength plates, the target in the
    <a href="https://documentation.lyceanem.com/en/latest/auto_examples/09_monostatic_rcs.html#dihedral">monostatic RCS example</a>.
    Drag to turn it and scroll to zoom, or
    <a href="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_09_monostatic_rcs_002.vtksz" target="_blank" rel="noopener">open it full screen</a>.
  </figcaption>
</figure>

Figure 5. A dihedral corner reflector of two 4 by 4 wavelength plates, the target in the [monostatic RCS example](https://documentation.lyceanem.com/en/latest/auto_examples/09_monostatic_rcs.html#dihedral). Open the [interactive scene](https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_09_monostatic_rcs_002.vtksz) to turn and zoom it.

The [plotting guide](https://documentation.lyceanem.com/en/latest/user_guide/plotting.html) also shows how to export your own scenes as interactive files for a web page. The full [examples gallery](https://documentation.lyceanem.com/en/latest/auto_examples/index.html) has 15 worked examples.

## Moving from 0.1

Scripts written for LyceanEM 0.1 keep running. The 0.1 functions and classes stay through the 0.2 series as wrappers over the new API, under their old import paths, and they take and return meshio meshes as before. Install them with `pip install "lyceanem[legacy]"`.

The wrappers raise a deprecation warning and will be removed in 0.3, so it is worth moving scripts across a piece at a time. The [migration guide](https://documentation.lyceanem.com/en/latest/migration.html) maps old names to new ones and lists the results that change. The [legacy API page](https://documentation.lyceanem.com/en/latest/legacy.html) explains what the wrappers keep. The 0.1 ray tracer and kernels have no wrappers, and if you need them, `pip install "lyceanem<0.2"` keeps the last 0.1 release, 0.1.131.

## Getting started

LyceanEM 0.2 runs on Python 3.11 to 3.15 on Windows, Linux and macOS. Install it from PyPI or the LyceanEM conda channel:

```bash
pip install lyceanem                 # NumPy engine, runs anywhere
pip install "lyceanem[gpu]"          # adds Dr.Jit and Mitsuba (GPU and fast CPU)
pip install "lyceanem[viz]"          # adds PyVista and meshio for plots and files
pip install "lyceanem[all]"          # everything, including gmsh
conda install -c lyceanem -c conda-forge lyceanem
```

Then run `python -m lyceanem`. It reports the versions and engines it finds and checks the installation against theory. The [installation page](https://documentation.lyceanem.com/en/latest/getting_started/installation.html) covers engines and plotting on machines without a display, and the [quick start](https://documentation.lyceanem.com/en/latest/getting_started/quickstart.html) takes you from a mesh to a 3D pattern in a few lines.

Every change to the main branch is now released automatically as the next 0.2.x, on PyPI and on conda, so fixes reach you quickly. If something does not work, or you model something interesting with LyceanEM, please open an issue or a discussion on GitHub.

- Documentation: [documentation.lyceanem.com](https://documentation.lyceanem.com/en/latest/)
- Code and issues: [github.com/LyceanEM/LyceanEM-Python](https://github.com/LyceanEM/LyceanEM-Python)
- Changelog: [the full list of changes in 0.2](https://documentation.lyceanem.com/en/latest/changelog.html)
- Citing LyceanEM: [the JOSS paper](https://doi.org/10.21105/joss.05234)

<script src="https://utteranc.es/client.js"
        repo="LyceanEM/LyceanEM.github.io"
        issue-term="LyceanEM-Release-0-2-0"
        theme="github-light"
        crossorigin="anonymous"
        async>
</script>
