---
layout: page
title: Multi-Agent Planning & Game Theory
description: Plan and make decisions when other autonomous agents can react.
img: assets/img/research/f1tenth hands-on1.jpg
card_title: Multi-agent planning
card_img: assets/img/lab/erik-james.jpg
category: Focus Areas
importance: 3
related_publications: true
---

In settings such as autonomous racing, each vehicle’s best move depends on what other vehicles are likely to do. We use dynamic game theory to study how autonomous agents can anticipate those reactions and adapt when behavior differs from their predictions.

## Feedback under imperfect control

In a dynamic game, each agent’s decisions change the state that all agents use to plan. We study how feedback strategies can compensate when agents cannot execute their intended control inputs exactly. {% cite rabbani2026feedback %}

## Learning how other agents respond

A best-response map describes how one agent adjusts its strategy in response to another agent’s choices. We study when agents can use these maps to reach an equilibrium and how errors in a learned response model affect the solution. {% cite rabbani2026nash %}

Learn about the lab’s [Davis Autonomous Race Car]({{ '/projects/F1Tenth_Racer/' | relative_url }}), a physical platform for autonomy research.
