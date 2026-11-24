---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


I am a postdoctoral researcher at TU Berlin and Fraunhofer HHI, working with [Marc Toussaint]({{"https://www.user.tu-berlin.de/mtoussai/"}}){:target="_blank" rel="noopener"} and [Wojciech Samek]({{"https://iphome.hhi.de/samek/"}}){:target="_blank" rel="noopener"}. Currently, I am most interested in goal-conditioned reinforcement learning and its connections to planning.

Before that, I was postdoctoral researcher at LAAS-CNRS (Toulouse, France), working with [Nicolas Mansard]({{"https://gepettoweb.laas.fr/index.php/Members/NicolasMansard"}}){:target="_blank" rel="noopener"}. Prior to that, I completed my PhD at New York University, where I was supervised by [Ludovic Righetti]({{"https://engineering.nyu.edu/faculty/ludovic-righetti"}}){:target="_blank" rel="noopener"} and [Justin Carpentier]({{"https://jcarpent.github.io/"}}){:target="_blank" rel="noopener"}. During my PhD, I developed efficient numerical optimization solvers to make Model Predictive Control more robust and risk-aware. 

 My research interests include optimal control, numerical optimization for robotics, estimation, and robot learning. Here is a list of the main research projects I have been involved in.<br><br>


<h2 id="projects-heading" style="margin: 0 0 1rem 0; border: 0; padding: 0;">Research Projects</h2>
<style>
  /* grid stays the same */
  #projects .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }
  @media (max-width: 640px) {
    #projects .grid { grid-template-columns: 1fr; gap: 18px; }
  }

  /* captions match body text */
  #projects figcaption {
    font-size: 1rem;
    font-family: inherit;
    font-style: normal;
    line-height: 1.4;
    margin-top: 8px;
  }

  /* make the whole tile the hover target */
  #projects figure { margin: 0; }
  #projects a {
    display: block;
    padding: 6px;                 /* small breathing room so shadow wraps caption too */
    border-radius: 12px;          /* rounded like your image */
    text-decoration: none;
    color: inherit;
  }

  /* remove the browser outline + image's own hover shadow */
  #projects a:focus { outline: none; }
  #projects a:hover img,
  #projects a:focus-visible img {
    box-shadow: none !important;  /* prevents double shadow */
  }

  /* single soft shadow on the whole card (image + caption) */
  #projects a:hover,
  #projects a:focus-visible {
    box-shadow: 0 6px 18px rgba(0,0,0,0.12), 0 2px 6px rgba(0,0,0,0.08);
    background: transparent;      /* keeps light/dark mode look */
  }

  /* keep the image nicely rounded */
  #projects img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 10px;
  }

  /* Kill any sneaky divider above/below #projects */
  #projects, 
  #projects::before, 
  #projects::after {
    border: none !important;
    box-shadow: none !important;
    background: none !important;
  }

  /* If the theme inserts an <hr> nearby */
  #projects hr,
  hr + #projects,
  #projects + hr {
    display: none !important;
  }

  /* Stop collapsed margins from drawing a faint line */
  #projects { 
    margin-top: 0 !important; 
    padding-top: 0 !important; 
  }
</style>



<div id="projects" style="max-width:1000px;margin:0 auto;">
  <div class="grid">
    
    <figure style="margin:0; text-align:center;">
      <a href="/projects/zero_order" style="text-decoration:none; color:inherit;">
        <img src="/images/projects/zero-order.png" alt="" style="width:100%;height:auto;display:block;border-radius:10px;">
        <figcaption style="margin-top:8px;">Zero-order optimization</figcaption>
      </a>
    </figure>

    <figure style="margin:0; text-align:center;">
      <a href="/projects/mpc" style="text-decoration:none; color:inherit;">
        <img src="/images/projects/mpc.png" alt="" style="width:100%;height:auto;display:block;border-radius:10px;">
        <figcaption style="margin-top:8px;">Model Predictive Control</figcaption>
      </a>
    </figure>

    <figure style="margin:0; text-align:center;">
      <a href="/projects/risk_sensitive" style="text-decoration:none; color:inherit;">
        <img src="/images/projects/risk-sensitive.png" alt="" style="width:100%;height:auto;display:block;border-radius:10px;">
        <figcaption style="margin-top:8px;">Risk-sensitive control</figcaption>
      </a>
    </figure>

    <figure style="margin:0; text-align:center;">
      <a href="/projects/force_control" style="text-decoration:none; color:inherit;">
        <img src="/images/projects/force_control.png" alt="" style="width:100%;height:auto;display:block;border-radius:10px;">
        <figcaption style="margin-top:8px;">Force control</figcaption>
      </a>
    </figure>

  </div>
</div>
