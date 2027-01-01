---
title: "Case study: thirty CubeSat reflector designs in 16 minutes"
permalink: /case-studies/cubesat-reflector/
excerpt: "Thirty reflector antenna designs for an 8U CubeSat were simulated in 16 minutes, and the selected design was built and measured."
author_profile: true
---

**The problem.** A deployable parabolic reflector antenna had to fit an 8U CubeSat chassis. The arc length of the reflector was fixed, which left the focal distance and the position of the feed as the open design choices. The satellite body also scatters the beam, so the antenna could not be designed in isolation.

**The method.** LyceanEM was used to model the reflector on the chassis. The study varied the focal distance and the offset of the illuminator from the focal spot, and included scattering from the platform.

**The result.** Thirty design variations were simulated, with an antenna pattern predicted for each, in 16 minutes. The selected reflector was then prototyped and measured on the platform. The correlation between the predicted and measured patterns was 0.59, with a maximum total directivity of 20.6 dBi predicted and 17.6 dBi measured.

**With LyceanEM 0.2.** A replication of the example written for LyceanEM 0.2, again covering thirty designs, completes in 41 seconds on the same hardware as the original 16 minute run.

**Why it matters.** A whole family of designs can be compared in minutes, and now in under a minute, on the platform that will carry the antenna, before anything is built.

Read the paper: [Rapid Virtual Prototyping for Cubesat Scale Deployable Reflector Antennas](/publication/2025-08-01-Rapid-Virtual-Prototyping-for-Cubesat-Scale-Deployable-Reflector-Antennas), URSI EMTS 2025.

[Discuss a similar study](/LyceanSolutions/){: .btn .btn--info}
