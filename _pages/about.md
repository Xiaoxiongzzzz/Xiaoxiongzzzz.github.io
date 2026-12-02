---
permalink: /
title: "Xiaoxiong Zhang"
excerpt: "About me"
description: "Xiaoxiong Zhang — M.S. student in Robotics at SUSTech (CLEAR Lab), advised by Prof. Wei Zhang. Research on generalist robot manipulation policies from in-the-wild manipulation videos."
layout: single
redirect_from:
  - /about/
  - /about.html
---

<section class="ed-hero">
  <div class="ed-hero__text">
    <p class="ed-eyebrow">Shenzhen &middot; Robotics</p>
    <h1 class="ed-hero__name">Xiaoxiong Zhang</h1>

    <div class="ed-hero__bio">
      <p>
        I am an M.S. student in Robotics at the Southern University of Science and Technology (SUSTech), advised by
        <a href="https://faculty.sustech.edu.cn/?tagid=zhangw3&go=2" target="_blank" rel="noopener noreferrer">Prof. Wei Zhang</a>
        in the
        <a href="https://www.wzhanglab.site/" target="_blank" rel="noopener noreferrer">CLEAR Lab</a>.
        Earlier, I earned my B.E. in Mechanical Engineering from Wuhan University of Technology (WHUT) in 2024.
      </p>
      <p>
        My research sits at the intersection of <strong>machine learning and robotics</strong>, where I develop generalist manipulation policies that learn from in-the-wild human videos.
      </p>
    </div>

    {% if site.author.research_interests %}
    <p class="ed-interests">
      {{ site.author.research_interests | join: " &middot; " }}
    </p>
    {% endif %}

    <div class="ed-contact">
      <a href="mailto:{{ site.author.email }}">Email</a>
      <span class="ed-sep" aria-hidden="true">/</span>
      <a href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener noreferrer">GitHub</a>
      <span class="ed-sep" aria-hidden="true">/</span>
      <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>
    </div>
  </div>

  <figure class="ed-portrait">
    <div class="ed-portrait__frame">
      <img src="{{ '/images/zxx.png' | relative_url }}" alt="Xiaoxiong Zhang reading by a sunlit window" loading="eager">
    </div>
  </figure>
</section>

<section class="ed-section" id="publications">
  <div class="ed-section__head">
    <h2 class="ed-section__title"><span class="ed-section__num">01</span> Selected Publications</h2>
    <span class="ed-section__range">2025 &mdash; 2026</span>
  </div>

  <div class="ed-pub-list">
    <article class="ed-pub">
      <a class="ed-pub__media" href="https://arxiv.org/abs/2611.28707" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/iris_teaser.png' | relative_url }}" alt="IRIS framework: a video planner turns the side view into side-view subgoals, and an inverse dynamics model turns the subgoals, the side view and the eye-in-hand view into an action chunk" width="1120" height="630" loading="lazy">
      </a>
      <div>
        <h3 class="ed-pub__title">
          <a href="https://arxiv.org/abs/2611.28707" target="_blank" rel="noopener noreferrer">IRIS: Inverse Dynamics from Random Exploration with Eye-in-hand Sensing</a>
        </h3>
        <p class="ed-pub__authors">
          <strong>Xiaoxiong Zhang*</strong>, Zhiqiang Zhou*, Tze Ho Elden Tse, Linfang Zheng<sup>&dagger;</sup>, Wei Zhang<sup>&dagger;</sup>
        </p>
        <div class="ed-pub__meta">
          <span class="ed-venue">RA-L 2026</span>
          <span class="ed-sep" aria-hidden="true">&middot;</span>
          <span class="ed-pub__links">
            <a href="https://arxiv.org/abs/2611.28707" target="_blank" rel="noopener noreferrer">arXiv</a>
            <a href="https://arxiv.org/pdf/2611.28707" target="_blank" rel="noopener noreferrer">PDF</a>
          </span>
        </div>
      </div>
    </article>

    <article class="ed-pub">
      <a class="ed-video-poster" href="https://www.youtube.com/watch?v=fGzu_huiuvE" target="_blank" rel="noopener noreferrer" aria-label="Watch GVF-TAPE project video on YouTube">
        <span class="ed-video-poster__play" aria-hidden="true">
          <svg width="11" height="12" viewBox="0 0 11 12" fill="none">
            <path d="M1.5 1.2L9.5 6L1.5 10.8V1.2Z" fill="currentColor"/>
          </svg>
        </span>
        <span class="ed-video-poster__label">Project Film</span>
        <span class="ed-video-poster__sub">GVF-TAPE &middot; CoRL</span>
      </a>
      <div>
        <h3 class="ed-pub__title">
          <a href="https://clearlab-sustech.github.io/gvf-tape/" target="_blank" rel="noopener noreferrer">Generative Visual Foresight Meets Task-Agnostic Pose Estimation in Robotic Table-top Manipulation</a>
        </h3>
        <p class="ed-pub__authors">
          Chuye Zhang*, <strong>Xiaoxiong Zhang*</strong>, Wei Pan, Linfang Zheng<sup>&dagger;</sup>, Wei Zhang<sup>&dagger;</sup>
        </p>
        <div class="ed-pub__meta">
          <span class="ed-venue">CoRL 2025</span>
          <span class="ed-sep" aria-hidden="true">&middot;</span>
          <span class="ed-pub__links">
            <a href="https://arxiv.org/abs/2509.00361" target="_blank" rel="noopener noreferrer">arXiv</a>
            <a href="https://arxiv.org/pdf/2509.00361" target="_blank" rel="noopener noreferrer">PDF</a>
            <a href="https://clearlab-sustech.github.io/gvf-tape/" target="_blank" rel="noopener noreferrer">Project Page</a>
          </span>
        </div>
      </div>
    </article>

    <article class="ed-pub ed-pub--text">
      <div>
        <h3 class="ed-pub__title">
          <a href="https://clearlab-sustech.github.io/WorldModelSurvey/" target="_blank" rel="noopener noreferrer">From World Models to World Action Models: A Concise Tutorial for Robotics</a>
        </h3>
        <p class="ed-pub__authors">
          <strong>Xiaoxiong Zhang</strong>, Xiong Zeng, Wei Zhang
        </p>
        <p class="ed-pub__desc">
          A tutorial that frames world models as action-conditioned predictive models and charts the path to <em>world action models</em> &mdash; turning predicted futures into executable robot actions.
        </p>
        <div class="ed-pub__meta">
          <span class="ed-venue">Tutorial &middot; arXiv 2026</span>
          <span class="ed-sep" aria-hidden="true">&middot;</span>
          <span class="ed-pub__links">
            <a href="https://clearlab-sustech.github.io/WorldModelSurvey/" target="_blank" rel="noopener noreferrer">Project Page</a>
            <a href="https://clearlab-sustech.github.io/WorldModelSurvey/assets/Understanding_World_Models__A_Tutorial_Perspective.pdf" target="_blank" rel="noopener noreferrer">PDF</a>
            <a href="https://arxiv.org/abs/2607.00836" target="_blank" rel="noopener noreferrer">arXiv</a>
            <a href="https://github.com/clearlab-sustech/WorldModelSurvey" target="_blank" rel="noopener noreferrer">Code</a>
          </span>
        </div>
      </div>
    </article>
  </div>
</section>

<section class="ed-section" id="experience">
  <div class="ed-section__head">
    <h2 class="ed-section__title"><span class="ed-section__num">02</span> Experience &amp; Education</h2>
  </div>

  <div class="ed-index-group">
    <p class="ed-group-label">Internships</p>
    <div class="ed-row">
      <span class="ed-row__date">Jul 2026 &mdash; Present</span>
      <div>
        <div class="ed-row__org"><a href="https://wuji.tech/en" target="_blank" rel="noopener noreferrer">Wuji Tech</a></div>
        <div class="ed-row__detail">Research Intern &middot; Robotic Foundation Model</div>
      </div>
    </div>

    <div class="ed-row">
      <span class="ed-row__date">Sep 2024 &mdash; Mar 2025</span>
      <div>
        <div class="ed-row__org"><a href="https://www.limxdynamics.com/en" target="_blank" rel="noopener noreferrer">LimX Dynamics</a></div>
        <div class="ed-row__detail">Research Intern &middot; World Action Model</div>
      </div>
    </div>
  </div>

  <div class="ed-index-group">
    <p class="ed-group-label">Education</p>
    <div class="ed-row">
      <span class="ed-row__date">Sep 2024 &mdash; Present</span>
      <div>
        <div class="ed-row__org"><a href="https://www.sustech.edu.cn/en/" target="_blank" rel="noopener noreferrer">Southern University of Science and Technology (SUSTech)</a></div>
        <div class="ed-row__detail">M.S. in Control Science and Engineering</div>
      </div>
    </div>

    <div class="ed-row">
      <span class="ed-row__date">Sep 2020 &mdash; Jul 2024</span>
      <div>
        <div class="ed-row__org"><a href="http://english.whut.edu.cn/" target="_blank" rel="noopener noreferrer">Wuhan University of Technology (WHUT)</a></div>
        <div class="ed-row__detail">B.E. in Mechanical Engineering &middot; GPA <strong>4.28/5.0</strong>, Rank <strong>2/178</strong></div>
      </div>
    </div>
  </div>
</section>

<section class="ed-section" id="honors">
  <div class="ed-section__head">
    <h2 class="ed-section__title"><span class="ed-section__num">03</span> Honors</h2>
  </div>

  <ul class="ed-ledger">
    <li class="ed-ledger__item">
      <span class="ed-ledger__year">2024</span>
      <span class="ed-ledger__name">Outstanding Graduate</span>
      <span class="ed-ledger__org">WHUT</span>
    </li>
    <li class="ed-ledger__item">
      <span class="ed-ledger__year">2022</span>
      <span class="ed-ledger__name">University Merit Student Award <span class="ed-ledger__note">(Top 1%)</span></span>
      <span class="ed-ledger__org">WHUT</span>
    </li>
    <li class="ed-ledger__item">
      <span class="ed-ledger__year">2022</span>
      <span class="ed-ledger__name">National Scholarship <span class="ed-ledger__note">(Top 2%)</span></span>
      <span class="ed-ledger__org">WHUT</span>
    </li>
    <li class="ed-ledger__item">
      <span class="ed-ledger__year">2021</span>
      <span class="ed-ledger__name">National Scholarship <span class="ed-ledger__note">(Top 2%)</span></span>
      <span class="ed-ledger__org">WHUT</span>
    </li>
  </ul>
</section>
