---
layout: page
title: Vehicle Electrification & Energy Management
description: Design powertrains and control how on-road vehicles use and recover energy.
img: assets/img/publication_preview/nazari2024powertrain_preview.png
card_title: Vehicle electrification
card_img: assets/img/advising/ecocar-lyriq-moving.jpg
category: Focus Areas
importance: 4
related_publications: true
---

We study how the design and control of electrified powertrains work together to determine vehicle efficiency. Our on-road work includes sizing electric motors in hybrid cars and controlling regenerative braking in electric vehicles.

The regenerative braking and predictive thermal derating studies below are associated with Dr. Nazari's former role as one of the faculty advisors to UC Davis EcoCAR. Learn more about her [EcoCAR advising and the student team]({{ '/teaching/#uc-davis-ecocar' | relative_url }}).

## Hybrid powertrains for autonomous vehicles

An autonomous vehicle can smooth its speed to reduce energy losses, which can change how much it benefits from a larger electric motor. We compared motor sizes using urban driving profiles for human-driven and autonomous vehicles in mixed traffic. In the scenarios studied, autonomous vehicles achieved similar fuel-economy gains with a smaller motor. {% cite nazari2024powertrain %}

{% include figure.liquid path="assets/img/research/nazari2024powertrain results1.jpg" alt="Plots comparing fuel consumption across hybrid motor sizes for human-driven and autonomous vehicles" class="img-fluid rounded" caption="Fuel consumption across motor sizes and driving scenarios." %}

## Regenerative braking and wheel slip

Regenerative braking recovers energy while a vehicle slows down. We developed a controller for a dual-motor, all-wheel-drive electric vehicle that regulates wheel slip at each axle and allocates braking torque between the motors and friction brakes. We evaluated the controller in simulated emergency braking and on an aggressive segment of a standard driving cycle. {% cite majumdar2024sliding %}

{% include figure.liquid path="assets/img/research/majumdar2024sliding schematic.png" alt="Dual-motor electric vehicle schematic showing front and rear braking components" class="img-fluid rounded" caption="Dual-motor, all-wheel-drive electric vehicle used in the braking study." %}

## Predictive thermal derating

Electric drive units limit motor torque when components get too hot. We developed a model predictive controller that forecasts motor temperature and adjusts the torque limit as conditions change. We used our [Speedgoat hardware-in-the-loop platform]({{ '/projects/speedgoat-hil/' | relative_url }}) for this work. {% cite podowski2026derating %}

See also [off-road machinery automation and electrification]({{ '/projects/off-road-machinery/' | relative_url }}).
