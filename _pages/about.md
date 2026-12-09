---
layout: default
permalink: /
title: "About Me"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<div class="alfian-home" markdown="0">
<style>
/* Monochrome homepage and its surrounding AcademicPages chrome. */
body:has(.alfian-home) { background: #ffffff; color: #111111; }
body:has(.alfian-home) .masthead,
body:has(.alfian-home) .greedy-nav,
body:has(.alfian-home) .greedy-nav .hidden-links { background: #ffffff; color: #111111; }
body:has(.alfian-home) .masthead { border-bottom-color: #e5e5e5; }
body:has(.alfian-home) .greedy-nav a { color: #111111; }
body:has(.alfian-home) .greedy-nav a:hover { color: #555555; }
body:has(.alfian-home) .greedy-nav .navicon,
body:has(.alfian-home) .greedy-nav .navicon::before,
body:has(.alfian-home) .greedy-nav .navicon::after { background: #111111; }
body:has(.alfian-home) .page__footer { background: #ffffff; color: #555555; border-top: 1px solid #e5e5e5; }
body:has(.alfian-home) .page__footer a,
body:has(.alfian-home) .page__footer-copyright { color: #555555; }
.alfian-home {
  --bg: #ffffff; --card: #111111; --line: #e5e5e5;
  --text: #111111; --muted: #555555; --accent: #111111;
  background: var(--bg); color: var(--text); padding: 0 24px 56px;
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  font-size: 16px; line-height: 1.7;
}
.alfian-home * { box-sizing: border-box; }
.alfian-home .ph-container { max-width: 1120px; margin: 0 auto; }
.alfian-home h1, .alfian-home h2, .alfian-home h3 { color: var(--text); font-family: inherit; line-height: 1.3; border: 0; margin: 0; padding: 0; }
.alfian-home h1 { font-size: clamp(2.2rem, 5vw, 3.65rem); letter-spacing: -.045em; margin: 8px 0 12px; }
.alfian-home h2 { font-size: 1.65rem; letter-spacing: -.025em; margin-bottom: 18px; }
.alfian-home h3 { font-size: 1.1rem; margin-bottom: 6px; }
.alfian-home p { color: var(--muted); margin: 0 0 12px; }
.alfian-home a { color: var(--accent); text-decoration: none; }
.alfian-home a:hover { text-decoration: underline; }
.alfian-home a:focus-visible { outline: 2px solid var(--accent); outline-offset: 4px; }
.alfian-home .ph-hero { display: grid; grid-template-columns: minmax(0, 1fr) 220px; align-items: center; gap: 44px; padding: 64px 0 48px; border-bottom: 1px solid var(--line); }
.alfian-home .ph-eyebrow { color: var(--accent); font-size: .78rem; font-weight: 700; text-transform: uppercase; letter-spacing: .15em; }
.alfian-home .ph-role { color: var(--accent); font-size: 1.1rem; font-weight: 600; }
.alfian-home .ph-intro { max-width: 660px; font-size: 1.04rem; }
.alfian-home .ph-portrait { width: 210px; height: 210px; max-width: 100%; aspect-ratio: 1; border-radius: 50%; border: 2px solid var(--accent); background: var(--card); display: grid; place-items: center; overflow: hidden; color: #ffffff; font-size: 3rem; font-weight: 700; }
.alfian-home .ph-portrait img { width: 100%; height: 100%; object-fit: cover; display: block; }
.alfian-home .ph-actions, .alfian-home .ph-socials { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; margin-top: 22px; }
.alfian-home .ph-button { display: inline-flex; align-items: center; gap: 8px; padding: 10px 16px; border-radius: 8px; font-size: .9rem; font-weight: 650; border: 1px solid #111111; color: var(--text); }
.alfian-home .ph-primary { background: #111111; border-color: #111111; color: #fff; }
.alfian-home .ph-disabled { color: var(--muted); border-style: dashed; }
.alfian-home .ph-socials { font-size: .9rem; margin-top: 16px; }
.alfian-home .ph-section { padding-top: 38px; scroll-margin-top: 100px; }
.alfian-home .ph-section > p { max-width: 850px; }
.alfian-home .ph-grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 16px; }
.alfian-home .ph-grid-3 { grid-template-columns: repeat(3,minmax(0,1fr)); }
.alfian-home .ph-card { --text: #ffffff; --muted: #d4d4d4; --accent: #ffffff; color: var(--text); background: var(--card); border: 1px solid #292929; border-radius: 12px; padding: 20px; min-width: 0; }
.alfian-home .ph-card a { color: #ffffff; text-decoration: underline; text-underline-offset: 3px; }
.alfian-home .ph-card p:last-child { margin-bottom: 0; }
.alfian-home .ph-icon { font-size: 1.5rem; color: var(--accent); margin-bottom: 12px; display: block; }
.alfian-home .ph-media { aspect-ratio: 16/9; background: #292929; border-radius: 8px; overflow: hidden; margin-bottom: 16px; display: grid; place-items: center; color: var(--muted); text-align: center; }
.alfian-home .ph-media img { width: 100%; height: 100%; object-fit: cover; display: block; }
.alfian-home .ph-placeholder { display: grid; justify-items: center; gap: 8px; font-size: .88rem; }
.alfian-home .ph-placeholder i { color: #bdbdbd; font-size: 2rem; }
.alfian-home .ph-cert { text-align: center; }
.alfian-home .ph-badge { width: 95px; height: 95px; display: grid; place-items: center; margin: 0 auto 12px; color: var(--accent); font-size: 2.4rem; }
.alfian-home .ph-badge img { width: 100%; height: 100%; object-fit: contain; }
.alfian-home .ph-kicker { font-size: .74rem; color: var(--accent); letter-spacing: .09em; font-weight: 700; text-transform: uppercase; display: block; margin-bottom: 8px; }
.alfian-home .ph-stack { display: grid; gap: 12px; }
.alfian-home .ph-small { font-size: .88rem; color: var(--muted); }
.alfian-home .ph-timeline { border-left: 2px solid var(--line); padding-left: 18px; display: grid; gap: 18px; }
.alfian-home .ph-timeline p { margin-bottom: 0; }
@media (max-width: 700px) {
  .alfian-home { padding-left: 18px; padding-right: 18px; }
  .alfian-home .ph-hero { grid-template-columns: 1fr; gap: 24px; padding: 36px 0; }
  .alfian-home .ph-portrait { grid-row: 1; width: 150px; height: 150px; }
  .alfian-home .ph-grid, .alfian-home .ph-grid-3 { grid-template-columns: 1fr; }
}
</style>
<div class="ph-container">
  <main aria-label="Muhammad Alfian's portfolio">
    <section class="ph-hero" id="home">
      <div>
        <span class="ph-eyebrow">Hello world, I'm</span>
        <h1>Muhammad Alfian</h1>
        <p class="ph-role">DFIR &middot; Threat Intelligence &middot; Security Operations</p>
        <p class="ph-intro">Investigating digital evidence, understanding cyber threats and sharing knowledge with the cybersecurity community.</p>
        <div class="ph-actions">
          {% assign resume = site.static_files | where: 'path', '/files/resume.pdf' | first %}
          {% if resume %}
          <a class="ph-button ph-primary" href="{{ '/files/resume.pdf' | relative_url }}" download><i class="fas fa-download" aria-hidden="true"></i> Download Resume</a>
          {% else %}
          <span class="ph-button ph-disabled">Resume coming soon</span>
          {% endif %}
          <a class="ph-button" href="#research">Explore My Work</a>
        </div>
        <div class="ph-socials">
          <a href="https://github.com/M-Alfian"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
          <a href="https://www.linkedin.com/in/muhammad-alfian-207130268/"><i class="fab fa-linkedin" aria-hidden="true"></i> LinkedIn</a>
          <span class="ph-small">Malaysia</span>
        </div>
      </div>
      <div class="ph-portrait">
        {% assign portrait = site.static_files | where: 'path', '/images/portrait.jpg' | first %}
        {% if portrait %}
        <img src="{{ '/images/portrait.jpg' | relative_url }}" alt="Portrait of Muhammad Alfian">
        {% else %}
        <span aria-label="Muhammad Alfian">MA</span>
        {% endif %}
      </div>
    </section>
    <section class="ph-section" id="about">
      <h2>About Me</h2>
      <p>I am a cybersecurity practitioner from Malaysia with a background in Computer System Security and a strong interest in Digital Forensics and Incident Response (DFIR), Cyber Threat Intelligence and Security Operations.</p>
      <p>My experience includes security monitoring, incident investigation, digital evidence analysis, threat research and developing cybersecurity learning environments. Beyond technical work, I enjoy sharing knowledge through hands-on workshops, technical training and community engagement.</p>
      <p>This portfolio is my personal knowledge base: a place to document my learning journey, professional development, technical research and contributions to the cybersecurity community.</p>
    </section>
    <section class="ph-section" id="expertise">
      <h2>Areas of Expertise</h2>
      <div class="ph-grid">
        <div class="ph-card"><i class="fas fa-fingerprint ph-icon" aria-hidden="true"></i><h3>Digital Forensics &amp; Incident Response</h3><p>Memory, host and network forensics; evidence analysis and incident investigation.</p></div>
        <div class="ph-card"><i class="fas fa-shield-alt ph-icon" aria-hidden="true"></i><h3>Cyber Threat Intelligence</h3><p>Malware research, vulnerability analysis, indicators of compromise and threat reporting.</p></div>
        <div class="ph-card"><i class="fas fa-desktop ph-icon" aria-hidden="true"></i><h3>Security Operations</h3><p>SIEM monitoring, alert triage, detection and incident response.</p></div>
        <div class="ph-card"><i class="fas fa-chalkboard-teacher ph-icon" aria-hidden="true"></i><h3>Knowledge Sharing</h3><p>Hands-on cybersecurity workshops, technical presentations and practical learning resources.</p></div>
      </div>
    </section>
    <section class="ph-section" id="experience">
      <h2>Experience &amp; Education</h2>
      <div class="ph-timeline">
        <div><span class="ph-kicker">2026</span><h3>Industrial Training &middot; ASK Pentest Sdn. Bhd.</h3><p>Security operations, incident investigation and client reporting.</p></div>
        <div><h3>Bachelor of Information Technology (Hons.) Computer System Security</h3><p>Universiti Kuala Lumpur &ndash; Malaysian Institute of Information Technology.</p></div>
        <div><h3>Diploma in Information Technology</h3><p>Politeknik Mersing.</p></div>
      </div>
    </section>
    <section class="ph-section" id="community">
      <h2>Community &amp; Professional Development</h2>
      <div class="ph-grid">
        <div class="ph-card">
          <div class="ph-media">
            {% assign workshop = site.static_files | where: 'path', '/images/workshop.jpg' | first %}
            {% if workshop %}<img src="{{ '/images/workshop.jpg' | relative_url }}" alt="Cybersecurity workshop" loading="lazy">{% else %}<div class="ph-placeholder"><i class="fas fa-chalkboard-teacher" aria-hidden="true"></i>Workshop photograph</div>{% endif %}
          </div>
          <span class="ph-kicker">Knowledge sharing</span><h3>Talks &amp; Workshops</h3><p>Hands-on sessions covering digital forensics, incident response, phishing investigations and cybersecurity fundamentals.</p>
        </div>
        <div class="ph-card">
          <div class="ph-media">
            {% assign conference = site.static_files | where: 'path', '/images/conference.jpg' | first %}
            {% if conference %}<img src="{{ '/images/conference.jpg' | relative_url }}" alt="Cybersecurity conference" loading="lazy">{% else %}<div class="ph-placeholder"><i class="fas fa-users" aria-hidden="true"></i>Conference photograph</div>{% endif %}
          </div>
          <span class="ph-kicker">Continuous learning</span><h3>Conferences &amp; Events</h3><p>Cybersecurity community engagement, professional development and learning from fellow practitioners.</p>
        </div>
      </div>
    </section>
    <section class="ph-section" id="certifications">
      <h2>Professional Certifications</h2>
      <p>Professional learning and certification experiences.</p>
      <div class="ph-grid ph-grid-3">
        {% assign cert_names = 'CompTIA CySA+|CompTIA PenTest+|HTB CDSA' | split: '|' %}
        {% assign cert_images = 'cysa-plus.png|pentest-plus.png|htb-cdsa.png' | split: '|' %}
        {% assign cert_topics = 'Cybersecurity analysis|Penetration testing|Defensive security' | split: '|' %}
        {% for cert in cert_names %}
        {% assign index = forloop.index0 %}
        {% assign cert_path = '/images/certifications/' | append: cert_images[index] %}
        {% assign cert_asset = site.static_files | where: 'path', cert_path | first %}
        <div class="ph-card ph-cert">
          <div class="ph-badge">{% if cert_asset %}<img src="{{ cert_path | relative_url }}" alt="{{ cert | escape }} badge" loading="lazy">{% else %}<i class="fas fa-award" aria-hidden="true"></i>{% endif %}</div>
          <h3>{{ cert }}</h3><p class="ph-small">{{ cert_topics[index] }}</p>
        </div>
        {% endfor %}
      </div>
    </section>
    <section class="ph-section" id="research">
      <h2>Research &amp; Knowledge Sharing</h2>
      <div class="ph-stack">
        <article class="ph-card" id="dfir"><span class="ph-kicker">Digital Forensics</span><h3>My DFIR Journey</h3><p>How I started learning DFIR, the fundamentals I recommend, and practical learning paths for memory, Windows and network forensics.</p><span class="ph-small">Articles and learning roadmap to be added.</span></article>
        <article class="ph-card" id="threat-intelligence"><span class="ph-kicker">Threat Intelligence</span><h3>Cyber Threat Research</h3><p>Threat research, malware analysis, vulnerability assessments, MITRE ATT&amp;CK mapping and SOC detection opportunities.</p><span class="ph-small">Research articles to be added.</span></article>
        <article class="ph-card" id="projects"><span class="ph-kicker">Cybersecurity Projects</span><h3>CyberEd SIEM Platform</h3><p>A blue-team cybersecurity learning environment using Wazuh and threat intelligence integrations.</p><p class="ph-small">Project documentation to be added.</p></article>
      </div>
    </section>
  </main>
</div>
</div>
