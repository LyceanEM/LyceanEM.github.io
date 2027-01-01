---
layout: archive
title: "LyceanEM: open-source electromagnetics for large structures"
permalink: /lyceanem/
excerpt: "LyceanEM is an open-source Python package for modelling electromagnetic radiation and scattering on structures many wavelengths across."
author_profile: true
---

LyceanEM is an open-source Python package for modelling electromagnetic radiation and scattering on structures many wavelengths across. It runs on any computer, with or without a graphics card.

What it is for
------
* Rapid virtual prototyping of antenna arrays on vehicles, satellites and other platforms
* Power beaming and interference, including space-to-ground links over thousands of kilometres
* Radar cross section

<figure style="margin:2em 0;">
  <iframe
    src="https://documentation.lyceanem.com/en/latest/_static/static_viewer.html?fileURL=../_images/auto_examples/images/sphx_glr_05_array_beamforming_002.vtksz"
    title="Interactive 3D view: a conformal array on a UAV forming one beam"
    loading="lazy" allowfullscreen
    style="display:block;width:100%;aspect-ratio:16/10;border:0;border-radius:6px;background:#fff;"></iframe>
  <figcaption style="font-size:0.9em;color:#555;margin-top:0.5em;">
    A conformal array on an uncrewed aerial vehicle forming one beam, from
    <a href="https://documentation.lyceanem.com/en/latest/auto_examples/05_array_beamforming.html#one-beam">example 5</a>.
    Drag to turn it and scroll to zoom.
  </figcaption>
</figure>

Install it
------

```bash
pip install lyceanem
python -m lyceanem
```

The second command reports the engines it finds and checks the installation against theory. LyceanEM runs on Python 3.11 to 3.15 on Windows, Linux and macOS. The [installation page](https://documentation.lyceanem.com/en/latest/getting_started/installation.html) covers the faster Dr.Jit engine and plotting.

Next steps
------
* [Quick start](https://documentation.lyceanem.com/en/latest/getting_started/quickstart.html): from a mesh to a 3D pattern in a few lines
* [Examples gallery](https://documentation.lyceanem.com/en/latest/auto_examples/index.html)
* [What is new in version 0.2](/posts/2026/12/LyceanEM-Release-0-2-0/)
* [Code and issues on GitHub](https://github.com/LyceanEM/LyceanEM-Python)
* [Contributing guide](https://documentation.lyceanem.com/en/latest/contributing.html)
* [Cite the JOSS paper](https://doi.org/10.21105/joss.05234)

Current limits
------
* Coupling between neighbouring antenna elements is not modelled.
* Transmission through materials, for radomes and lenses, is not modelled yet.
* Edge currents and creeping waves apply to perfect conductors only.

Need help applying it?
------
Lycean Solutions offers training and modelling support. See [Lycean Solutions](/LyceanSolutions/).
