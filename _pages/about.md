---
permalink: /
title: ""
excerpt: "Yili Shen — generative modeling, model steering and reliability, and AI for science."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="profile-hero">
  <p class="profile-kicker">Generative AI · Controllable AI · AI for Science</p>
  <h1>Building generative models that are more controllable, interpretable, and reliable.</h1>
  <p class="profile-lead">
    I am a Ph.D. student in Computer Science and Engineering at the University of Notre Dame,
    advised by <a href="https://mine-lab-nd.github.io/">Prof. Xiangliang Zhang</a>. My research studies
    how generative models learn, represent, steer, and execute complex behavior—from training dynamics
    and test-time behavior in language models to scientific modeling and discovery.
  </p>
  <p class="profile-lead">
    I am curious whether machines can learn to reason about reactions, and whether we can watch that
    reasoning take shape inside them, bond by bond, and gently turn it toward chemistry no one has made.
  </p>
  <div class="profile-actions">
    <a class="profile-button profile-button--primary" href="/publications/">View publications</a>
    <a class="profile-button" href="/files/yili_shen_resume.pdf">Download resume</a>
  </div>
</div>

## Education

<div class="experience-list">
  <div class="experience-item">
    <div><strong>University of Notre Dame</strong><span>Ph.D. in Computer Science and Engineering</span></div>
    <time>2023 – 2028 (expected)</time>
  </div>
  <div class="experience-item">
    <div><strong>Tongji University</strong><span>B.Eng. in Software Engineering (AI Concentration)</span></div>
    <time>2019 – 2023</time>
  </div>
  <div class="experience-item">
    <div><strong>Tongji University · Department of Chemistry</strong><span>First-Year Chemistry Major</span></div>
    <time>2018 – 2019</time>
  </div>
</div>

## Experience

<div class="experience-list">
  <div class="experience-item">
    <div><strong>Zillow</strong><span>Applied Scientist Intern</span></div>
    <time>May 2026 – Oct. 2026</time>
  </div>
  <div class="experience-item">
    <div><strong>University of Notre Dame · <a href="https://mine-lab-nd.github.io/">MINE Lab</a></strong><span>Graduate Research Assistant</span></div>
    <time>Aug. 2023 – Present</time>
  </div>
  <div class="experience-item">
    <div><strong>Caltech · Nelson Lab</strong><span>Visiting Researcher, AI for Crystallography</span></div>
    <time>Feb. 2025 – May 2025</time>
  </div>
  <div class="experience-item">
    <div><strong>University of Massachusetts Amherst</strong><span>Undergraduate Research Assistant</span></div>
    <time>Jul. 2021 – May 2023</time>
  </div>
</div>

## Selected Publications

<div class="featured-publications">
  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--published">AAAI 2027</span>
      <h3>Persistent Activation Steering Disrupts Language-Model Termination</h3>
      <p class="featured-publication__authors"><strong>Yili Shen</strong>, Yijun Tian, Ruomeng Xu, Sayan Chakraborty, Baoyuan Wang, Xiangliang Zhang</p>
      <p>Persistent steering can preserve fluent output while selectively suppressing termination.</p>
    </div>
    <a class="featured-publication__teaser steering-figure" href="/images/publications/activation-steering.png?v=aaai27" title="View full-size figure">
      <img src="/images/publications/activation-steering.png?v=aaai27" width="1005" height="827" alt="With steering toward a formal style, 91.4% of responses reach the 1,024-token limit. All unsteered responses stop earlier.">
      <img src="/images/publications/activation-steering.png?v=aaai27" alt="" hidden>
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--published">NeurIPS 2026</span>
      <h3>Emergent Steering Beyond Endpoint Alignment in Chemical Reaction Models</h3>
      <p class="featured-publication__authors"><strong>Yili Shen</strong>, Kehan Guo, Haomin Zhuang, Xiangliang Zhang</p>
      <p>A directional latent audit reveals endpoint-orthogonal steering that carries most retrosynthesis utility.</p>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/emergent-steering.png" title="View full-size figure">
      <img class="teaser-emergent-steering" src="/images/publications/emergent-steering.png" width="1200" height="657" alt="Directional decomposition of a chemical-reaction model update into endpoint-parallel and orthogonal components">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--oral">KDD 2026 Oral</span>
      <h3><a href="https://dl.acm.org/doi/10.1145/3770855.3819042">Driving Reaction Trajectories via Latent Flow Matching</a></h3>
      <p class="featured-publication__authors"><strong>Yili Shen</strong>, Xiangliang Zhang</p>
      <p>LatentRxnFlow models reactions as continuous generative trajectories for prediction, diagnosis, and uncertainty estimation.</p>
      <div class="featured-publication__links">
        <a class="featured-publication__link" href="https://dl.acm.org/doi/10.1145/3770855.3819042">Paper →</a>
        <a class="featured-publication__link" href="https://github.com/yilish/LatentRxnFlow/tree/codex/reproducibility-files">Code →</a>
        <a class="featured-publication__link" href="/files/latentrxnflow-kdd2026-slides.pdf">Slides →</a>
      </div>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/latent-rxn-flow.png" title="View full-size figure">
      <img class="teaser-latent-rxn-flow" src="/images/publications/latent-rxn-flow.png" width="1400" height="787" alt="Continuous reaction trajectories moving across a learned latent energy landscape">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--published">CIKM 2025</span>
      <h3><a href="https://doi.org/10.1145/3746252.3761236">Towards Few-shot Chemical Reaction Outcome Prediction</a></h3>
      <p class="featured-publication__authors"><strong>Yili Shen</strong>, Yijun Tian, Cheng-Wei Ju, Olaf Wiest, Xiangliang Zhang</p>
      <p>A task-aware meta-learning framework adapts reaction-outcome prediction to sparse reaction classes.</p>
      <a class="featured-publication__link" href="https://doi.org/10.1145/3746252.3761236">Paper →</a>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/fewrxn.png" title="View full-size figure">
      <img src="/images/publications/fewrxn.png" width="1400" height="887" alt="Task-aware model for few-shot chemical reaction outcome prediction">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--published">ICML 2022 AI4Science</span>
      <h3><a href="https://arxiv.org/abs/2205.13038">Improving Subgraph Representation Learning via Multi-View Augmentation</a></h3>
      <p class="featured-publication__authors"><strong>Yili Shen</strong>, Jiaxu Yan, Cheng-Wei Ju, Jun Yi, Zhou Lin, Hui Guan</p>
      <p>Multi-view graph augmentation improves subgraph representations while avoiding duplicated graph encodings.</p>
      <a class="featured-publication__link" href="https://arxiv.org/abs/2205.13038">arXiv →</a>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/multiview-subgraph.png" title="View full-size figure">
      <img src="/images/publications/multiview-subgraph.png" width="1400" height="347" alt="Comparison of multi-view graph augmentation strategies for subgraph representation learning">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status">arXiv 2026</span>
      <h3><a href="https://arxiv.org/abs/2605.13940">AgentTrap: Measuring Runtime Trust Failures in Third-Party Agent Skills</a></h3>
      <p class="featured-publication__authors">Haomin Zhuang, Hanwen Xing, Yujun Zhou, Yuchen Ma, Yue Huang, <strong>Yili Shen</strong>, Yufei Han, Xiangliang Zhang</p>
      <p>A runtime benchmark exposes trust failures that arise when third-party agent skills execute inside real frameworks.</p>
      <a class="featured-publication__link" href="https://arxiv.org/abs/2605.13940">arXiv →</a>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/agenttrap.png" title="View full-size figure">
      <img class="teaser-agenttrap" src="/images/publications/agenttrap.png" width="1400" height="706" alt="AgentTrap benchmark construction and runtime evaluation framework">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status">arXiv 2026</span>
      <h3><a href="https://arxiv.org/abs/2604.01988">SenseMath: Do LLMs Have Number Sense?</a></h3>
      <p class="featured-publication__authors">Haomin Zhuang, Xiangqi Wang, <strong>Yili Shen</strong>, Ying Cheng, Xiangliang Zhang</p>
      <p>A matched benchmark tests whether LLMs genuinely exercise number sense or rely on convenient shortcuts.</p>
      <a class="featured-publication__link" href="https://arxiv.org/abs/2604.01988">arXiv →</a>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/sensemath.png" title="View full-size figure">
      <img class="teaser-sensemath" src="/images/publications/sensemath.png" width="1400" height="956" alt="SenseMath benchmark construction and three-level evaluation framework">
    </a>
  </article>

  <article class="featured-publication">
    <div class="featured-publication__body">
      <span class="status status--published">JCP 2026</span>
      <h3><a href="https://arxiv.org/abs/2604.09320">Transferable FB-GNN-MBE Framework for Potential Energy Surfaces</a></h3>
      <p class="featured-publication__authors">Siqi Chen, Zhiqiang Wang, <strong>Yili Shen</strong>, Xianqi Deng, Xi Cheng, Cheng-Wei Ju, Jun Yi, Guo Ling, Dieaa Alhmoud, Hui Guan, Zhou Lin</p>
      <p>Data-adaptive transfer learning extends deep-learned many-body expansion models across potential-energy surfaces.</p>
      <a class="featured-publication__link" href="https://arxiv.org/abs/2604.09320">arXiv →</a>
    </div>
    <a class="featured-publication__teaser" href="/images/publications/fb-gnn-mbe.png" title="View full-size figure">
      <img src="/images/publications/fb-gnn-mbe.png" width="1400" height="552" alt="Fragment-based graph neural network many-body expansion framework">
    </a>
  </article>
</div>

<p class="featured-publications__all"><a href="/publications/">View all publications →</a></p>

## Honors

<div class="experience-list experience-list--compact">
  <div class="experience-item">
    <div><strong>National Scholarship</strong><span>Top 0.2% Nationwide · Ministry of Education of China</span></div>
    <time>2021</time>
  </div>
</div>
