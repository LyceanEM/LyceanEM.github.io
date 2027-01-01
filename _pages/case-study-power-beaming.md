---
title: "Case study: power beaming over 5.9 km"
permalink: /case-studies/power-beaming/
excerpt: "A microwave power link from a 250,000-element transmitter to a one-million-element receiver is simulated in 45 minutes with LyceanEM 0.2."
author_profile: true
---

**The problem.** Space-based solar power needs transmitting arrays with far more elements than conventional electromagnetics software can handle. Designers need to know how much of the beam lands on the receiver and how much falls on the ground around it.

**The method.** A scale model of a power beaming link was built in LyceanEM under the SCOPES project, a collaboration between the University of Bristol and Virtus Solis funded by the Net Zero Innovation Portfolio. A circular transmitting array 34.4 m across, with 250,000 elements, illuminated a receiving array of one million elements over 5.9 km. The terrain came from the National Lidar Programme, and propagation through the lower atmosphere was included.

**The result.** The link was simulated for three beamforming schemes, covering 2.5 × 10<sup>11</sup> independent paths. Retrodirective beamforming gave a power transfer efficiency of 85%, against 82% for wavefront beamforming, and a total received power of 191.7 kW. With LyceanEM 0.1 the script took just under six hours to run. With LyceanEM 0.2 the same script runs in 45 minutes on the same hardware.

**Why it matters.** The same model gives both the delivered power and the power density on the surrounding terrain, which is the starting point for a safety case.

Read more: [LyceanEM Release 0.1.0](/posts/2025/6/LyceanEM-Release-0-1-0/), which includes the interactive 3D results.

[Discuss a similar study](/LyceanSolutions/){: .btn .btn--info}
