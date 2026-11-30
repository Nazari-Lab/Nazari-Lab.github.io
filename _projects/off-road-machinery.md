---
layout: page
title: Off-Road Machinery Automation & Electrification
description: Excavation, motion planning, and battery-aware control for heavy equipment.
img: assets/img/research/offroad FlowDiagram.png
card_title: Off-road automation
card_img: assets/img/research/wheel-loader-1-14.jpg
category: Focus Areas
importance: 1
related_publications: true
---

Wheel loaders work on uneven ground, interact with changing materials, and repeat high-power digging and loading cycles. We study how to automate these operations and design electrified powertrains around the demands of the work.

## Excavation and motion planning

We estimate how the bucket interacts with soil using data from excavation cycles. These estimates help predict excavation forces and plan bucket motions as conditions change. We also study the repeated forward and reverse maneuvers of a wheel-loader loading cycle using learned vehicle models and model predictive control. The V-cycle work evaluates the approach in high-fidelity simulation. {% cite abdolmohammadi2025excavation abdolmohammadi2026vcycle %}

## Battery-aware powertrain design and control

For hybrid electric–hydraulic wheel loaders, the size of the powertrain components and the way the controller uses them affect energy use and battery life. We study how to size the powertrain and allocate power between the electric and hydraulic systems while accounting for battery aging. {% cite haas2026loadercodesign haas2026batteryhealth %}

{% include figure.liquid path="assets/img/research/offroad FlowDiagram.png" alt="Concept diagram of a hybrid powertrain for off-road construction equipment" class="img-fluid rounded" caption="Hybrid powertrain concept for off-road construction equipment." %}

Explore our [scaled wheel-loader platforms]({{ '/projects/Electric_Wheelloader/' | relative_url }}) and the [data-driven modeling methods]({{ '/projects/data-driven_modeling/' | relative_url }}) behind this work.
