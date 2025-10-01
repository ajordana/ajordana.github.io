---
title: "Model Predictive Control"
layout: archive
author_profile: true
permalink: /projects/mpc/
---


Model Predictive Control (MPC) is a powerful tool to generate complex motions for robots. Its great strength is that it plans online, therefore it can handle any novel situation. However, this comes at the cost of solving complex nonlinear optimization problems at high frequency. To meet this strict time requirement, MPC formulations and computational methods are often simplified to obtain real-time capable controllers, which in turn limits robustness and theoretical guarantees.

To enforce safety, the ability to enforce hard constraints is crucial. With [Sébastien Kleff]({{"https://scholar.google.com/citations?user=yBs28hUAAAAJ&hl=en"}}){:target="_blank" rel="noopener"} and [Avadesh Meduri]({{"https://scholar.google.com/citations?user=DsGVfRwAAAAJ&hl=en"}}){:target="_blank" rel="noopener"}, we proposed the first demonstration of MPC with hard constraints on a torque-controlled robot at high frequency [1]. To do so, we exploited the sparse structure of optimization problems present in robotics and designed a state-of-the-art solver (available in the [mim_solver]({{"https://github.com/machines-in-motion/mim_solvers"}}){:target="_blank" rel="noopener"} library).

In addition, I studied how infinite-horizon formulations can help MPC escape local minima. In [2], we combined value function learning with MPC and showed on real hardware how the infinite-horizon formulation could guide MPC out of local minima.

During my PhD, I also collaborated with [Arthur Haffemayer]({{"https://scholar.google.com/citations?user=HY-vC2kAAAAJ&hl=fr"}}){:target="_blank" rel="noopener"} on MPC with collision avoidance [3, 4] and with [Avadesh Meduri]({{"https://scholar.google.com/citations?user=DsGVfRwAAAAJ&hl=en"}}){:target="_blank" rel="noopener"} on vision-based MPC [5].


## Selected publications


[1] {% include bibliography/sqp.html %}

[2] {% include bibliography/value.html %}

[3] {% include bibliography/haffemayer2025icra.html %}

[4] {% include bibliography/haffemayer2024ur.html %}

[5] {% include bibliography/qp-net.html %}