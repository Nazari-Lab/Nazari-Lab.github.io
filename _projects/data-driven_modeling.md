---
layout: page
title: Data-Driven Modeling & Vehicle Control
description: Learn models of nonlinear dynamics and use them for real-time control.
img: assets/img/research/gpk-concept.png
card_title: Data-driven modeling & control
card_diagram: true
category: Focus Areas
importance: 2
related_publications: true
---

How can we learn predictive models of vehicle motion from data and run them fast enough for real-time control? We develop models that capture nonlinear dynamics in forms that controllers can use, with applications in trajectory tracking and energy-efficient driving.

## Koopman models for prediction and control

Koopman methods transform measured states into additional variables whose evolution can be approximated with a linear model. We use Gaussian processes to learn these variables and represent prediction uncertainty. For vehicle trajectory tracking, we also use deep learning to build bilinear Koopman models in a coordinate frame defined by the road or reference path, then integrate them with model predictive control (MPC). {% cite majumdar2026koopman abtahi2026bilinear %}

{% include figure.liquid path="assets/img/research/gpk-concept.png" alt="Diagram comparing deterministic Koopman predictions with probabilistic predictions that represent uncertainty" class="technical-figure technical-figure-wide rounded" width="2700" height="1068" sizes="(min-width: 992px) 960px, 95vw" zoomable=true caption="A probabilistic Koopman model represents uncertainty in its predictions." %}

## Energy-efficient cruise control

We developed a method that uses a preview of the road grade to adjust the controller’s objectives during a drive. A neural network learns from offline optimization to set these objectives in real time. The controller uses them to balance fuel economy and travel speed. {% cite abtahi2023automatic %}

{% include figure.liquid path="assets/img/research/at-mpc.png" alt="Workflow showing how offline optimization informs online tuning of an ecological cruise controller" class="technical-figure technical-figure-small rounded" width="500" height="369" avoid_scaling=true zoomable=true caption="Offline optimization and online control for ecological cruise control." %}

Explore the lab’s [Quanser QCar 2]({{ '/projects/Connected_Autonomous_Vehicles/' | relative_url }}) and [Davis Autonomous Race Car]({{ '/projects/F1Tenth_Racer/' | relative_url }}) platforms.
