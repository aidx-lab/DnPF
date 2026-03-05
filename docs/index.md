---
layout: page
title: "ICRA\u00A02026"
usemathjax: true
---
## Denoising Particle Filters: Learning State Estimation with Single-Step Objectives

This site complements our paper [**Denoising Particle Filters: Learning State Estimation with Single-Step Objectives**](https://arxiv.org/abs/2602.19651){:target="_blank"} by [Lennart Röstel](https://scholar.google.com/citations?user=BPUd5h0AAAAJ&hl=en&oi=sra){:target="_blank"} and [Berthold Bäuml](https://scholar.google.com/citations?hl=en&user=fjvpDsEAAAAJ){:target="_blank"} accepted at ICRA 2026.

<p align="center">
<img src="{{ '/assets/DiffPF.png' | relative_url }}" alt="Denoising Particle Filters teaser" style="max-width:100%;">
</p>

## Abstract

Learning-based methods commonly treat state estimation in robotics as a sequence modeling problem. While this paradigm can be effective at maximizing end-to-end performance, models are often difficult to interpret and expensive to train, since training requires unrolling sequences of predictions in time. As an alternative to end-to-end trained state estimation, we propose a novel particle filtering algorithm in which models are trained from individual state transitions, fully exploiting the Markov property in robotic systems. In this framework, measurement models are learned implicitly by minimizing a denoising score matching objective. At inference, the learned denoiser is used alongside a (learned) dynamics model to approximately solve the Bayesian filtering equation at each time step, effectively guiding predicted states toward the data manifold informed by measurements. We evaluate the proposed method on challenging robotic state estimation tasks in simulation, demonstrating competitive performance compared to tuned end-to-end trained baselines. Importantly, our method offers the desirable composability of classical filtering algorithms, allowing prior information and external sensor models to be incorporated without retraining.

<button onclick="window.location.href='https://arxiv.org/abs/2602.19651';">arXiv preprint</button>

<p align="center">
<video style="width:100%; aspect-ratio:16/9;" controls playsinline muted autoplay loop>
  <source src="{{ '/assets/DnPF_vid.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>
</p>

Consider citing this paper as:

```
@inproceedings{Roestel_2026,
    title={Denoising Particle Filters: Learning State Estimation with Single-Step Objectives},
    booktitle={Accepted at 2026 IEEE International Conference on Robotics and Automation (ICRA)},
    publisher={IEEE},
    author={Röstel, Lennart and Bäuml, Berthold},
    year={2026},
    month=may }
```

{lennart.roestel,berthold.baeuml}@tum.de
