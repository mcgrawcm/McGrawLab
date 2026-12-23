---
title: "McGraw Lab - Team"
layout: gridlay
excerpt: "McGraw Lab: Team members"
sitemap: false
permalink: /team/
---

# Meet the McGraw Lab Team

<div markdown="0">
<p class="team-intro"><strong>We are looking for new PhD students and Postdocs to join the team</strong> <a href="{{ '/joinus/' | relative_url }}">(see openings)</a>.</p>

<nav class="team-jump" aria-label="Team sections">
  <a href="#staff">Staff</a>
  <a href="#post-docs-grad-students">Post-docs, grad students</a>
  <a href="#undergraduate-students">Undergraduate students</a>
  <a href="#alumni">Alumni</a>
</nav>

<h2 id="principal-investigator">Principal Investigator</h2>
<div class="team-feature">
{% for member in site.data.team_pi %}
{% include team_member.html member=member featured=true alt="Chris McGraw" %}
{% endfor %}
</div>

<h2 id="staff">Staff</h2>
<div class="team-grid">
{% for member in site.data.team_members %}
{% include team_member.html member=member lazy=true %}
{% endfor %}
</div>

<h2 id="post-docs-grad-students">Post-docs, grad students</h2>
<div class="team-grid">
{% for member in site.data.team_trainees %}
{% include team_member.html member=member lazy=true %}
{% endfor %}
</div>

{% if site.data.students %}
<h2 id="undergraduate-students">Undergraduate students</h2>
<div class="team-grid">
{% for member in site.data.students %}
{% include team_member.html member=member lazy=true %}
{% endfor %}
</div>
{% endif %}

<aside class="team-cta">
  <h2>Join the McGraw Lab</h2>
  <p>We are looking for new PhD students, postdocs, and research staff. See current openings and how to apply.</p>
  <p><a class="btn btn-primary" href="{{ '/joinus/' | relative_url }}">See openings</a></p>
</aside>

<h2 id="alumni">Alumni</h2>
<div class="team-grid team-grid-alumni">
{% for member in site.data.alumni_members %}
{% include team_member.html member=member compact=true lazy=true %}
{% endfor %}
</div>
</div>
