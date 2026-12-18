---
permalink: /
title: ""
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<div class="home-page">

<section class="home-hero">
  <div class="home-hero__copy">
    <p class="home-eyebrow">AI Researcher · Software Engineer</p>
    <h1>Gideon Kofi Amo Appau</h1>
    <p class="home-lead">Building adaptive intelligent systems through reinforcement learning, world models, and agentic AI.</p>
    <p class="home-intro">I am a master's student in Software Engineering at the University of Science and Technology of China (USTC), where my research explores learning under data scarcity and optimization for long-tailed visual recognition. Alongside my thesis, I build and evaluate reinforcement-learning agents, learned world models, and practical AI systems.</p>
    <div class="home-actions">
      <a href="{{ '/files/Appau_Gideon_CV.pdf' | relative_url }}">Download CV</a>
      <a href="{{ '/portfolio/' | relative_url }}">Explore research</a>
    </div>
    <div class="home-social">
      <a href="https://github.com/Amo-Gideon" target="_blank" rel="noopener">GitHub</a>
      <a href="https://www.linkedin.com/in/gideon-appau-022312212/" target="_blank" rel="noopener">LinkedIn</a>
      <a href="mailto:gideonamoappau@mail.ustc.edu.cn">Email</a>
    </div>
  </div>
  <figure class="home-portrait">
    <img src="{{ '/images/profile.png' | relative_url }}" alt="Portrait of Gideon Kofi Amo Appau">
  </figure>
</section>

<section class="home-section" id="research">
  <p class="section-kicker">Research direction</p>
  <h2>Research interests</h2>
  <p class="section-intro">I am interested in how intelligent systems can learn continually, plan over long horizons, and remain reliable when data or environments change.</p>
  <div class="interest-grid">
    <article class="interest-item">
      <h3>Continual & Long-Horizon RL</h3>
      <p>Agents that accumulate skills and adapt their behavior across tasks, environments, and changing objectives.</p>
    </article>
    <article class="interest-item">
      <h3>World Models & Model-Based RL</h3>
      <p>Learning predictive environment models and using planning to improve sample efficiency and decision-making.</p>
    </article>
    <article class="interest-item">
      <h3>Adaptive & Agentic Systems</h3>
      <p>Tool-using agents, execution harnesses, evaluation, memory, and mechanisms for dependable improvement.</p>
    </article>
    <article class="interest-item">
      <h3>Learning Under Data Scarcity</h3>
      <p>Optimization and learning methods for imbalanced data, including sharpness-aware approaches to long-tailed recognition.</p>
    </article>
  </div>
</section>

<section class="home-section" id="selected-research">
  <p class="section-kicker">Research & experimentation</p>
  <h2>Selected research projects</h2>
  <p class="section-intro">Research-led projects where I investigate learning, planning, and generalization through reproducible experiments.</p>
  <div class="project-grid">
    <article class="project-card">
      <span class="project-type">Master's research · USTC</span>
      <h3>Class-Adaptive Sharpness-Aware Minimization</h3>
      <p>Studying class-adaptive optimization for long-tailed visual recognition, with a focus on scarcity-aware adaptation and careful evaluation across imbalance settings.</p>
      <div class="project-links"><a href="mailto:gideonamoappau@mail.ustc.edu.cn?subject=Research%20inquiry">Research inquiry</a></div>
    </article>
    <article class="project-card">
      <span class="project-type">Model-based reinforcement learning</span>
      <h3>World-Model Control of a Robot Arm</h3>
      <p>Comparing PPO with learned-dynamics planning using an ensemble world model and cross-entropy method (CEM), including tests under shifted physics.</p>
      <div class="project-links"><a href="https://github.com/Amo-Gideon/rl-portfolio" target="_blank" rel="noopener">Source code</a><a href="{{ '/portfolio/rl-portfolio/' | relative_url }}">Project details</a></div>
    </article>
    <article class="project-card">
      <span class="project-type">Language-guided agents</span>
      <h3>Language-Guided Navigation Agent</h3>
      <p>Training a compact language model to follow natural-language navigation instructions and produce structured actions in a verifiable environment.</p>
      <div class="project-links"><a href="https://github.com/Amo-Gideon/rl-portfolio/tree/main/language-guided-navigation" target="_blank" rel="noopener">Source code</a><a href="{{ '/portfolio/language-guided-navigation/' | relative_url }}">Project details</a></div>
    </article>
  </div>
</section>

<section class="home-section" id="engineering">
  <p class="section-kicker">Building practical systems</p>
  <h2>AI engineering projects</h2>
  <p class="section-intro">I also enjoy turning ideas into usable software: designing APIs, connecting models to tools, and building systems that can be tested and maintained.</p>
  <div class="project-grid">
    <article class="project-card">
      <span class="project-type">Backend engineering · In progress</span>
      <h3>Task Manager API</h3>
      <p>A Python backend project evolving from JSON storage to SQLite and PostgreSQL, with FastAPI, database migrations, authentication, authorization, and automated tests.</p>
      <div class="project-links"><a href="https://github.com/Amo-Gideon/Task_Manager" target="_blank" rel="noopener">GitHub repository</a></div>
    </article>
    <article class="project-card">
      <span class="project-type">Retrieval-augmented generation</span>
      <h3>Campus Knowledge Base RAG</h3>
      <p>A knowledge-assistant project exploring document ingestion, retrieval, and grounded question answering for campus information.</p>
      <div class="project-links"><a href="https://github.com/Amo-Gideon" target="_blank" rel="noopener">GitHub profile</a></div>
    </article>
    <article class="project-card">
      <span class="project-type">Agent systems · In development</span>
      <h3>Local Agent Harness</h3>
      <p>Building the foundations of a tool-using agent loop with local models, structured tool execution, state, memory, and evaluation.</p>
      <div class="project-links"><a href="https://github.com/Amo-Gideon" target="_blank" rel="noopener">GitHub profile</a></div>
    </article>
  </div>
  <p class="home-note">Project status is stated transparently: ongoing research and works in progress are not presented as completed publications or released products.</p>
</section>

<section class="home-section">
  <p class="section-kicker">Academic background</p>
  <h2>Education</h2>
  <div class="interest-grid">
    <article class="interest-item">
      <h3>M.Sc. Software Engineering</h3>
      <p>University of Science and Technology of China (USTC), Suzhou, China · Expected March 2027</p>
    </article>
    <article class="interest-item">
      <h3>B.Sc. Information Technology Education</h3>
      <p>University of Education, Winneba, Ghana · First Class Honours</p>
    </article>
  </div>
  <p class="home-footer-note">I am preparing for PhD research opportunities in reinforcement learning and adaptive intelligent systems. For my background and experience, please see my <a href="{{ '/cv/' | relative_url }}">CV</a>.</p>
</section>

</div>
