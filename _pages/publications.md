---
layout: archive
title: Publications
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
You can also find a complete list of my articles on [my Google Scholar profile]({{ site.author.googlescholar }}){:target="_blank" rel="noopener"}.<br><br>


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
    <a class="action-chip" href="https://arxiv.org/abs/2502.06760" target="_blank" rel="noopener">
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


- <u>Armand Jordana</u>, Avadesh Meduri, Etienne Arlaud, Justin Carpentier, and Ludovic Righetti. "Risk-sensitive extended kalman filter." In 2024 IEEE International Conference on Robotics and Automation (ICRA).

  <div class="pub-actions">
    <a class="action-chip" href="https://arxiv.org/pdf/2305.11573" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <a class="action-chip" href="https://youtu.be/-BPq86Tdf0U" target="_blank" rel="noopener">
      <i class="fab fa-youtube"></i> Video
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        Designing robust algorithms in the face of estimation uncertainty is a challenging task. Indeed, controllers seldom consider estimation uncertainty and only rely on the most likely estimated state. Consequently, sudden changes in the environment or the robot’s dynamics can lead to catastrophic behaviors. Leveraging recent results in risk-sensitive optimal control, this paper presents a risk-sensitive Extended Kalman Filter that can adapt its estimation to the control objective, hence allowing safe output-feedback Model Predictive Control (MPC). By taking a pessimistic estimate of the value function resulting from the MPC controller, the filter provides increased robustness to the controller in phases of uncertainty as compared to a standard Extended Kalman Filter (EKF). The filter has the same computational complexity as an EKF and can be used for real-time control. The paper evaluates the risk-sensitive behavior of the proposed filter when used in a nonlinear MPC loop on a planar drone and industrial manipulator in simulation, as well as on an external force estimation task on a real quadruped robot. These experiments demonstrate the ability of the approach to significantly improve performance in face of uncertainties.
      </div>
    </details>
  </div>

- <u>Armand Jordana</u><sup>★</sup>, Sébastien Kleff<sup>★</sup>, Justin Carpentier, Nicolas Mansard, and Ludovic Righetti. "Force feedback model-predictive control via online estimation." In 2024 IEEE International Conference on Robotics and Automation (ICRA).

  <div class="pub-actions">
    <a class="action-chip" href="https://hal.science/hal-04564888v1/document" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <a class="action-chip" href="https://youtu.be/4A-766qsWHI" target="_blank" rel="noopener">
      <i class="fab fa-youtube"></i> Video
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        Nonlinear model-predictive control has recently shown its practicability in robotics. However it remains limited in contact interaction tasks due to its inability to leverage sensed efforts. In this work, we propose a novel model-predictive control approach that incorporates direct feedback from force sensors while circumventing explicit modeling of the contact force evolution. Our approach is based on the online estimation of the discrepancy between the force predicted by the dynamics model and force measurements, combined with high-frequency nonlinear model-predictive control. We report an experimental validation on a torque-controlled manipulator in challenging tasks for which accurate force tracking is necessary. We show that a simple reformulation of the optimal control problem combined with standard estimation tools enables to achieve state-of-the-art performance in force control while preserving the benefits of model-predictive control, thereby outperforming traditional force control techniques. This work paves the way toward a more systematic integration of force sensors in model predictive control.
      </div>
    </details>
  </div>



## 2022

- <u>Armand Jordana</u>, Bilal Hammoud, Justin Carpentier, and Ludovic Righetti. "Stagewise newton method for dynamic game control with imperfect state observation." IEEE Control Systems Letters 6 (2022). "Infinite-Horizon Value Function Approximation for Model Predictive Control." IEEE Robotics and Automation Letters (2025).

  <div class="pub-actions">
    <a class="action-chip" href="https://arxiv.org/pdf/2206.11341" target="_blank" rel="noopener">
      <i class="fas fa-file-pdf"></i> Paper
    </a>
    <details class="abstract-wrap">
      <summary class="action-chip">Abstract</summary>
      <div class="abstract-text">
        In this letter, we study dynamic game optimal control with imperfect state observations and introduce an iterative method to find a local Nash equilibrium. The algorithm consists of an iterative procedure combining a backward recursion similar to minimax differential dynamic programming and a forward recursion resembling a risk-sensitive Kalman smoother. A coupling equation renders the resulting control dependent on the estimation. In the end, the algorithm is equivalent to a Newton step but has linear complexity in the time horizon length. Furthermore, a merit function and a line search procedure are introduced to guarantee convergence of the iterative scheme. The resulting controller reasons about uncertainty by planning for the worst case disturbances. Lastly, the low computational cost of the proposed algorithm makes it a promising method to do output-feedback model predictive control on complex systems at high frequency. Numerical simulations on realistic robotic problems illustrate the risk-sensitive behavior of the resulting controller.
      </div>
    </details>
  </div>





<sup>★</sup> denotes equal contributions.