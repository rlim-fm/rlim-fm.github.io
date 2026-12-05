---
title: "ALPS: Annealed Local Penalties for Efficient Sobolev Regularization on Implicit Neural Representations"
date: 2026-12-01
venue: "Under Review"
advisors:
  - name: "Jeová Farias, Ph.D."
    url: "https://jeovafarias.github.io/"
collaborators:
  - name: "András Benczúr, Ph.D."
  - name: "Bálint Zoltán Daróczy, Ph.D."
# TODO: add a representative image
# image: /images/pubs/clustered-minibatching.png
# image_alt: ""
# TODO: add links as they become available
links:
    paper: https://arxiv.org/abs/2612.02038
    code: https://github.com/rlim-fm/alps
#   poster:
#   slides:
#   bibtex:
---
Sobolev regularization applies a penalty on gradient norms to favor smooth solutions. It is an effective method for preventing overfitting, but conventional implementations use expensive autodiff computations of analytic gradients. Computationally efficient methods inject perturbations drawn from a fixed distribution, risking over-regularization if not carefully tuned. We introduce ALPS which approximates gradients using local neighborhoods and anneals the neighborhood size down to prevent early over-regularization. We test it on image denoising tasks using [SIRENs](https://www.vincentsitzmann.com/siren/), demonstrating comparable peak performance to oracle early-stopping, and improved regularization over analytic gradient methods without the added cost of double backpropagation.

Inspired by an earlier collaboration with the
[HUN-REN Institute for Computer Science and Control (SZTAKI)](https://sztaki.hun-ren.hu/en) in
Budapest, Hungary.