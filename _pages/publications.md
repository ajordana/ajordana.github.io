---
layout: archive
title: Publications
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
You can also find a complete list of my articles on [my Google Scholar profile]({{ site.author.googlescholar }}).<br><br>


# Selected Publications
{% endif %}





## 2025


- <u>Armand Jordana</u>, Jianghan Zhang, Joseph Amigo, and Ludovic Righetti. "An Introduction to Zero-Order Optimization Techniques for Robotics." preprint (2025).

  <div class="pub-actions">
    <a class="action-chip" href="https://arxiv.org/pdf/2506.22087" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        Zero-order optimization techniques are becoming increasingly popular in robotics due to their ability to handle non-differentiable functions and escape local minima. These advantages make them particularly useful for trajectory optimization and policy optimization. In this work, we propose a mathematical tutorial on random search. It offers a simple and unifying perspective for understanding a wide range of algorithms commonly used in robotics. Leveraging this viewpoint, we classify many trajectory optimization methods under a common framework and derive novel competitive RL algorithms. 
      </div>
    </details>
  </div>


- <u>Armand Jordana<sup>★</sup></u>, Sébastien Kleff<sup>★</sup>, Avadesh Meduri<sup>★</sup>, Justin Carpentier, Nicolas Mansard, and Ludovic Righetti. "Structure-Exploiting Sequential Quadratic Programming for Model-Predictive Control." IEEE Transactions on Robotics (2025).

  <div class="pub-actions">
    <a class="action-chip" href="https://laas.hal.science/hal-04330251v2/file/SQP_OC_paper_final.pdf" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <a class="action-chip" href="https://www.youtube.com/watch?v=eXAQ10NDbbg" target="_blank" rel="noopener">
      <i class="fab fa-youtube"></i> Video
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        The promise of model-predictive control in robotics has led to extensive development of efficient numerical optimal control solvers in line with differential dynamic programming because it exploits the sparsity induced by time. In this work, we argue that this effervescence has hidden the fact that sparsity can be equally exploited by standard nonlinear optimization. In particular, we show how a tailored implementation of sequential quadratic programming achieves state-of-the-art model-predictive control. Then, we clarify the connections between popular algorithms from the robotics community and well-established optimization techniques. Further, the sequential quadratic program formulation naturally encompasses the constrained case, a notoriously difficult problem in the robotics community. Specifically, we show that it only requires a sparsity-exploiting implementation of a state-of-the-art quadratic programming solver. We illustrate the validity of this approach in a comparative study and experiments on a torque-controlled manipulator. To the best of our knowledge, this is the first demonstration of closed loop nonlinear model-predictive control with constraints on a real robot.
      </div>
    </details>
  </div>





- <u>Armand Jordana</u>, Sébastien Kleff, Arthur Haffemayer, Joaquim Ortiz-Haro, Justin Carpentier, Nicolas Mansard, and Ludovic Righetti. "Infinite-Horizon Value Function Approximation for Model Predictive Control." IEEE Robotics and Automation Letters (2025).

  <div class="pub-actions">
    <a class="action-chip" href="https://laas.hal.science/hal-04330251v2/file/SQP_OC_paper_final.pdf" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <a class="action-chip" href="https://www.youtube.com/watch?v=CruTx2CvcFQ" target="_blank" rel="noopener">
      <i class="fab fa-youtube"></i> Video
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        Model Predictive Control has emerged as a popular tool for robots to generate complex motions. However, the real-time requirement has limited the use of hard constraints and large preview horizons, which are necessary to ensure safety and stability. In practice, practitioners have to carefully design cost functions that can imitate an infinite horizon formulation, which is tedious and often results in local minima. In this work, we study how to approximate the infinite horizon value function of constrained optimal control problems with neural networks using value iteration and trajectory optimization. Furthermore, we experimentally demonstrate how using this value function approximation as a terminal cost provides global stability to the model predictive controller. The approach is validated on two toy problems and a real-world scenario with online obstacle avoidance on an industrial manipulator where the value function is conditioned to the goal and obstacle.
      </div>
    </details>
  </div>



## 2024

## 2023












<sup>★</sup> denotes equal contributions.