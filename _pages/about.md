---
permalink: /
title: "Charles Opuba | Cloud & Production Support Engineer"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section class="portfolio-hero" aria-labelledby="hero-title">
  <div class="portfolio-hero__copy">
    <p class="eyebrow">CLOUD · OPERATIONS · RELIABILITY</p>
    <h1 id="hero-title">I make cloud systems<br>clear, secure, and reliable.</h1>
    <p class="hero-lede">I'm Charles, a Cloud and Production Support Engineer focused on AWS infrastructure, automation, observability, and reliability.</p>
    <p>I enjoy the calm, methodical troubleshooting that keeps systems running—from tracing application and connectivity issues to automating infrastructure and improving how systems are monitored and operated.</p>
    <div class="hero-actions">
      <a class="portfolio-button portfolio-button--primary" href="#projects">Explore my work <span aria-hidden="true">↓</span></a>
      <a class="portfolio-button" href="https://github.com/Copubah">GitHub <span aria-hidden="true">↗</span></a>
      <a class="portfolio-button" href="https://d7kla1ca2zt2q.cloudfront.net/">Live portfolio <span aria-hidden="true">↗</span></a>
    </div>
    <p class="hero-location">Based in Nairobi, Kenya <span aria-hidden="true">·</span> Working globally</p>
  </div>
  <div class="terminal-card" aria-label="Infrastructure deployment status">
    <div class="terminal-card__top"><span></span><span></span><span></span><code>terraform apply</code></div>
    <div class="terminal-card__body">
      <p class="terminal-muted">$ terraform apply</p>
      <p class="terminal-accent">Building secure edge delivery...</p>
      <div class="terminal-status"><span>Private S3 origin</span><b>READY</b></div>
      <div class="terminal-status"><span>CloudFront + HTTPS</span><b>READY</b></div>
      <div class="terminal-status"><span>GitHub OIDC</span><b>READY</b></div>
      <div class="terminal-status"><span>Automated delivery</span><b>READY</b></div>
      <p class="terminal-success">✓ Apply complete. Infrastructure is live.</p>
    </div>
  </div>
</section>

<section class="portfolio-section" id="about">
  <p class="eyebrow">01 / ABOUT</p>
  <h2>Support-minded.<br>Builder-driven.</h2>
  <div class="section-copy">
    <p>Cloud infrastructure and reliability engineer with hands-on experience across AWS, Linux, networking, Terraform, Docker, Kubernetes, Python, Bash, and CI/CD.</p>
    <p>I turn ambiguous technical problems into observable, repeatable solutions: troubleshooting connectivity and application issues, analyzing logs, strengthening observability, automating infrastructure with Terraform, and building reliable deployment pipelines.</p>
    <p>My AWS experience covers EC2, S3, RDS, Lambda, IAM, VPC, and CloudWatch, with a focus on infrastructure as code, security, monitoring, automation, and fault-tolerant architecture. As an AWS Community Builder in Cloud Operations, I continue sharpening my cloud architecture and reliability engineering skills through hands-on projects that mirror real production environments.</p>
  </div>
  <div class="skill-list" aria-label="Skills">
    <span>AWS</span><span>Terraform</span><span>Linux</span><span>Docker</span><span>Kubernetes</span><span>Python</span><span>Bash</span><span>Networking</span><span>CI/CD</span><span>GitHub Actions</span><span>Observability</span><span>Production Support</span>
  </div>
</section>

<section class="portfolio-section" id="experience">
  <p class="eyebrow">02 / PROFESSIONAL EXPERIENCE</p>
  <h2>Production-focused.<br>Reliability-led.</h2>
  <p class="section-intro">Hands-on experience supporting cloud environments, resolving production incidents, and delivering reliable software systems.</p>
  <article class="experience-card">
    <div class="experience-meta"><span>JAN 2025 — PRESENT</span><span>REMOTE · FREELANCE</span></div>
    <h3>Production Support Engineer</h3>
    <ul>
      <li>Run structured daily health checks and monitoring across enterprise AWS environments, including EC2, RDS, Lambda, ECS, and CloudFront, catching configuration drift and performance issues early.</li>
      <li>Own the incident lifecycle: ticket intake, CloudWatch log analysis, root-cause identification, fix deployment, and post-incident documentation against SLA commitments.</li>
      <li>Configure IAM policies and security groups, and flag or escalate vulnerabilities to reduce risk.</li>
      <li>Maintain CI/CD pipelines and infrastructure-as-code deployments with Terraform, EventBridge, and Lambda.</li>
      <li>Use PostgreSQL and MySQL queries to validate data integrity and reconcile records during investigations.</li>
      <li>Write incident runbooks and configuration documentation for repeatable operations and knowledge transfer.</li>
    </ul>
  </article>
  <article class="experience-card">
    <div class="experience-meta"><span>NOV 2023 — PRESENT</span><span>REMOTE · MICRO1 (FREELANCE)</span></div>
    <h3>Cloud Support Engineer</h3>
    <ul>
      <li>Manage EC2, S3, RDS, Lambda, and CloudFront across concurrent client accounts, supporting stability, availability, and secure configuration.</li>
      <li>Advise clients on infrastructure configuration, IAM and S3 access controls, performance, and cost optimization.</li>
      <li>Diagnose production infrastructure and application issues through log analysis and root-cause investigation, documenting resolutions to reduce repeat incidents.</li>
      <li>Validate configuration changes and deployments before and after release, identifying defects ahead of client sign-off.</li>
      <li>Resolve or escalate client-reported issues with complete documentation and reproduction steps.</li>
      <li>Automate recurring monitoring and operational checks with Python and Bash.</li>
    </ul>
  </article>
  <article class="experience-card">
    <div class="experience-meta"><span>JAN 2021 — OCT 2023</span><span>REMOTE &amp; PROJECT-BASED · INDEPENDENT</span></div>
    <h3>Full Stack Python Developer</h3>
    <ul>
      <li>Deployed and monitored production applications on Linux and AWS, coordinated releases, and resolved post-deployment issues with clients.</li>
      <li>Designed and maintained PostgreSQL and MySQL schemas, including query optimization, data-integrity checks, and migrations.</li>
      <li>Built and validated REST APIs with Python, Django, and FastAPI for authentication, data processing, and third-party integrations.</li>
      <li>Reviewed requirements and acceptance criteria with clients and supported delivery from requirements through post-launch.</li>
      <li>Tracked reported defects through verified resolution and closure using Git, testing, and technical documentation.</li>
    </ul>
  </article>
</section>

<section class="portfolio-section" id="projects">
  <p class="eyebrow">03 / SELECTED WORK</p>
  <h2>Built to solve.<br>Designed to last.</h2>
  <p class="section-intro">Projects where infrastructure, automation, and practical problem-solving meet.</p>
  <div class="project-grid">
    <article class="project-card project-card--featured">
      <p class="project-kicker">01 / FEATURED · INFRASTRUCTURE AS CODE · CI/CD · SECURITY</p>
      <h3>AWS Cloud Resume</h3>
      <p>A production-style static portfolio delivered through CloudFront from a private S3 origin. Terraform manages the infrastructure, while GitHub Actions deploys with temporary OIDC credentials—no long-lived AWS keys.</p>
      <ul><li>Private origin with CloudFront OAC and SigV4</li><li>HTTPS-only global edge delivery</li><li>Automated deployment and cache invalidation</li></ul>
      <div class="project-flow"><span>Source<br><b>GitHub</b></span><i>→</i><span>Automation<br><b>Actions + OIDC</b></span><i>→</i><span>Edge<br><b>CloudFront</b></span><i>→</i><span>Origin<br><b>Private S3</b></span></div>
      <div class="project-links"><a href="https://d7kla1ca2zt2q.cloudfront.net/">View live ↗</a><a href="https://github.com/Copubah">Source code ↗</a></div>
    </article>
    <article class="project-card"><p class="project-kicker">02 · SECURITY AUTOMATION</p><h3>S3 Bucket Security Detector</h3><p>Detects public S3 bucket configurations through CloudTrail and EventBridge, then uses Lambda to send real-time Slack alerts with optional automated remediation.</p><p class="project-stack">CloudTrail · EventBridge · Lambda · Slack</p></article>
    <article class="project-card"><p class="project-kicker">03 · HIGH AVAILABILITY</p><h3>AWS HA Auto Scaling</h3><p>A highly available AWS architecture designed to maintain application capacity and scale infrastructure as demand changes.</p><p class="project-stack">AWS · Auto Scaling · Resilience</p></article>
    <article class="project-card"><p class="project-kicker">04 · MULTI-REGION RESILIENCE</p><h3>Multi-Region Disaster Recovery</h3><p>Terraform-managed primary and recovery regions with Route 53 failover, ECS and load balancers, cross-region S3 replication, an RDS replica, and CloudWatch monitoring.</p><p class="project-stack">Terraform · Route 53 · ECS · S3 · RDS</p></article>
    <article class="project-card"><p class="project-kicker">05 · APPLICATION DEPLOYMENT</p><h3>FastAPI + PostgreSQL</h3><p>Cloud VM deployment with a PostgreSQL data layer, shell-based automation, and firewall configuration.</p><p class="project-stack">FastAPI · PostgreSQL · Linux</p></article>
    <article class="project-card"><p class="project-kicker">06 · CLOUD ARCHITECTURE</p><h3>AWS Three-Tier Architecture</h3><p>A layered AWS application design that separates presentation, application logic, and data concerns.</p><p class="project-stack">AWS · Networking · Architecture</p></article>
  </div>
</section>

<section class="portfolio-section" id="credentials">
  <p class="eyebrow">04 / CREDENTIALS &amp; GROWTH</p>
  <h2>Always learning.<br>Always shipping.</h2>
  <p class="section-intro">Validated fundamentals, structured training, and a clear path toward deeper architecture expertise.</p>
  <div class="credential-grid">
    <article class="credential-card"><p class="credential-status">CERTIFIED · 2025</p><h3>AWS Certified Cloud Practitioner</h3><p>Cloud concepts, security, technology, and billing.</p></article>
    <article class="credential-card"><p class="credential-status">GRADUATE · 2025</p><h3>AWS re/Start</h3><p>Hands-on training in cloud, Linux, networking, and Python.</p></article>
    <article class="credential-card"><p class="credential-status">COMPLETED TRAINING · LINUX FOUNDATION</p><h3>LFS250: Kubernetes and Cloud Native Essentials</h3><p>Kubernetes fundamentals, cloud-native architecture, containers, and application orchestration.</p></article>
    <article class="credential-card"><p class="credential-status">COMPLETED PROGRAM · POWER LEARN PROJECT</p><h3>Software Development Program</h3><p>Software development training with a specialization in software testing.</p></article>
    <article class="credential-card"><p class="credential-status">SOFTWARE DEVELOPMENT · MORINGA SCHOOL</p><h3>Software Development Program</h3><p>Structured training in software development principles and practical application development.</p></article>
    <article class="credential-card"><p class="credential-status">LEARNING PATH · IN PROGRESS</p><h3>AWS Solutions Architect Associate</h3><p>Studying secure, resilient, high-performing AWS architectures.</p></article>
    <article class="credential-card"><p class="credential-status">LEARNING PATH · IN PROGRESS</p><h3>Terraform Associate</h3><p>Studying infrastructure as code, state, modules, and workflows.</p></article>
  </div>
</section>

<section class="portfolio-contact">
  <p class="eyebrow">LET'S CONNECT</p>
  <h2>Building something reliable?</h2>
  <p>Explore my work or get in touch through GitHub.</p>
  <a class="portfolio-button portfolio-button--primary" href="https://github.com/Copubah">Find me on GitHub ↗</a>
</section>
