---
layout: default
title: Contact
permalink: /contact/
nav: true
nav_order: 9
contact_email: ""
second_email: ""
orcid_url: ""
linkedin_url: ""
---

<style>
.contact-page {
  padding-top: 20px;
  padding-bottom: 30px;
}

.contact-page h1 {
  margin-bottom: 24px;
}

.contact-page a {
  color: #005A9C !important;
  text-decoration: none;
}

.contact-page a:hover {
  color: #003366 !important;
  text-decoration: underline;
}

.contact-page a:focus-visible {
  outline: 2px solid #005A9C;
  outline-offset: 3px;
}

.contact-profile,
.contact-location {
  background: var(--global-card-bg-color, var(--global-bg-color, #fff));
  border: 1px solid var(--global-divider-color, #e0e0e0);
  border-radius: 12px;
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.07);
}

.contact-profile {
  padding: 26px 30px;
  margin-bottom: 24px;
}

.contact-profile h2 {
  font-size: 1.45rem;
  font-weight: 650;
  color: var(--global-text-color, #222);
  margin-bottom: 8px;
}

.contact-profile p {
  line-height: 1.65;
  margin-bottom: 10px;
}

.contact-profile-links {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 22px;
  margin-top: 17px;
  font-weight: 500;
}

.contact-location-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.contact-location {
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow: hidden;
  border-top: 3px solid #005A9C;
}

.contact-location-info {
  padding: 24px;
  flex: 1;
}

.contact-location h2 {
  font-size: 1.2rem;
  font-weight: 650;
  margin: 0 0 10px;
  line-height: 1.45;
}

.contact-role {
  font-weight: 600;
  margin-bottom: 12px;
}

.contact-location address {
  font-style: normal;
  line-height: 1.7;
  margin-bottom: 16px;
}

.contact-map-link {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 0.95rem;
  font-weight: 600;
}

.contact-map {
  width: 100%;
  height: 320px;
  display: block;
  border: 0;
  border-top: 1px solid var(--global-divider-color, #e0e0e0);
}

@media (max-width: 767px) {
  .contact-location-grid {
    grid-template-columns: 1fr;
  }

  .contact-profile,
  .contact-location-info {
    padding: 20px;
  }

  .contact-map {
    height: 280px;
  }
}
</style>

<div class="contact-page">

<h1>Contact</h1>

<section class="contact-profile">
  <h2>Dr. Biswajit Das</h2>

  <p>Postdoctoral Researcher, University of California, San Francisco (UCSF)<br>
  Postdoctoral Affiliate, Lawrence Berkeley National Laboratory (LBNL)</p>

  {% assign primary_email = page.contact_email | default: site.data.socials.email | default: site.email %}
  {% if primary_email != blank and primary_email != 'you@example.com' %}
  <p><strong>Email:</strong> <a href="mailto:{{ primary_email | escape }}">{{ primary_email | escape }}</a></p>
  {% endif %}

  {% if page.second_email != blank %}
  <p><strong>Alternative email:</strong> <a href="mailto:{{ page.second_email | escape }}">{{ page.second_email | escape }}</a></p>
  {% endif %}

  <div class="contact-profile-links">
    <a href="https://scholar.google.com/citations?user=f9LO6loAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Google Scholar</a>
    <a href="https://www.researchgate.net/profile/Biswajit-Das-34/research" target="_blank" rel="noopener noreferrer">ResearchGate</a>
    <a href="https://www.linkedin.com/in/biswajit-das-4b0190280/" target="_blank" rel="noopener noreferrer">Linkedin</a>
    {% if page.orcid_url != blank %}
    <a href="{{ page.orcid_url | escape }}" target="_blank" rel="noopener noreferrer">ORCID</a>
    {% endif %}
    {% if page.linkedin_url != blank %}
    <a href="{{ page.linkedin_url | escape }}" target="_blank" rel="noopener noreferrer">LinkedIn</a>
    {% endif %}
  </div>
</section>

<div class="contact-location-grid">

  <!-- UCSF -->
  <section class="contact-location">
    <div class="contact-location-info">
      <h2>
        <a href="https://www.ucsf.edu/" target="_blank" rel="noopener noreferrer">
          University of California, San Francisco (UCSF)
        </a>
      </h2>

      <div class="contact-role">Postdoctoral Researcher</div>

      <address>
        185 Berry St., Lobby 6<br>
        San Francisco, California 94107<br>
        USA
      </address>

      <a class="contact-map-link"
         href="https://www.google.com/maps/search/?api=1&amp;query=185+Berry+St%2C+San+Francisco%2C+CA+94107%2C+USA"
         target="_blank" rel="noopener noreferrer">
        <i class="fas fa-map-marker-alt" aria-hidden="true"></i>
        Open in Google Maps
      </a>
    </div>

    <iframe class="contact-map"
      title="Map of UCSF at 185 Berry Street, San Francisco"
      src="https://maps.google.com/maps?q=185+Berry+St%2C+San+Francisco%2C+CA+94107%2C+USA&amp;z=16&amp;output=embed"
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"
      allowfullscreen>
    </iframe>
  </section>

  <!-- LBNL -->
  <section class="contact-location">
    <div class="contact-location-info">
      <h2>
        <a href="https://www.lbl.gov/" target="_blank" rel="noopener noreferrer">
          Lawrence Berkeley National Laboratory (LBNL)
        </a>
      </h2>

      <div class="contact-role">Postdoctoral Affiliate</div>

      <address>
        1 Cyclotron Rd.<br>
        Berkeley, California 94720<br>
        USA
      </address>

      <a class="contact-map-link"
         href="https://www.google.com/maps/search/?api=1&amp;query=Lawrence+Berkeley+National+Laboratory%2C+1+Cyclotron+Rd%2C+Berkeley%2C+CA+94720%2C+USA"
         target="_blank" rel="noopener noreferrer">
        <i class="fas fa-map-marker-alt" aria-hidden="true"></i>
        Open in Google Maps
      </a>
    </div>

    <iframe class="contact-map"
      title="Map of Lawrence Berkeley National Laboratory, Berkeley"
      src="https://maps.google.com/maps?q=Lawrence+Berkeley+National+Laboratory%2C+1+Cyclotron+Rd%2C+Berkeley%2C+CA+94720%2C+USA&amp;z=15&amp;output=embed"
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"
      allowfullscreen>
    </iframe>
  </section>

</div>
</div>
