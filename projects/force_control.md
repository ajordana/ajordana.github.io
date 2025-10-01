---
title: "Force control"
layout: archive
author_profile: true
permalink: /projects/force_control/
---

Force control is essential to precisely perform tasks involving contact, which are ubiquitous in robotics.
Yet, current Model Predictive Control (MPC) approaches fail to handle this complex sensory input. The main reason for this is that most state-based formulations consider the robot's joint position and velocity as states and forces as control inputs, thus preventing effective use of the force sensor.

During my PhD, I collaborated with [Sébastien Kleff]({{"https://scholar.google.com/citations?user=yBs28hUAAAAJ&hl=en"}}){:target="_blank" rel="noopener"} to propose solutions to this challenging problem. We explored two different approaches:

- The first was naive and consisted of using an estimation module to estimate and compensate the model’s inaccuracies. Despite its simplicity, this approach led to surprisingly good results in force tracking tasks [1].

- The second one investigated the use of a visco-elastic model of the contact force and achieved state-of-the-art results [2].


## Selected publications

[1] {% include bibliography/force-observer.html %}

[2] {% include bibliography/force-feedback.html %}