---
layout: page
title: Speedgoat Hardware-in-the-Loop
description: A real-time test bench for electric powertrain controls.
img: assets/img/research/speedgoat-hil.jpg
card_title: Hardware-in-the-loop
category: Experimental Platforms
importance: 4
related_publications: true
---

We use a Speedgoat hardware-in-the-loop (HIL) system to test powertrain controls on physical hardware while simulating the system being controlled in real time. The Speedgoat Performance unit runs the plant models, and emulated sensors, while the Speedgoat smaller Baseline unit runs the controller being tested. They are connected via CAN, Ethernet, Analog and Digital communication interfaces.

{% include figure.liquid path="assets/img/research/speedgoat-hil.jpg" alt="Two Speedgoat real-time target machines connected by cables on a lab bench" class="img-fluid rounded" caption="Our Speedgoat hardware-in-the-loop setup." %}

## Predictive thermal derating

This setup was used to study the predictive thermal derating of electric drive units. The controller predicts motor temperature and adjusts the maximum allowable torque to protect the drive unit from overheating. {% cite podowski2026derating %}

Explore our [Vehicle Electrification & Energy Management research]({{ '/projects/vehicle_electrification/' | relative_url }}).
