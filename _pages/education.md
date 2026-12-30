---
layout: default
title: Education
permalink: /education/
nav: true
nav_order: 2
---

<style>
.edu-page {
  padding-top: 20px;
}

.edu-section-title {
  font-size: 1.65rem;
  font-weight: 500;
  color: #005A9C;
  border-bottom: 2px solid #005A9C;
  padding-bottom: 8px;
  margin-top: 35px;
  margin-bottom: 25px;
}

.edu-item {
  display: flex;
  align-items: flex-start;
  gap: 22px;
  padding: 20px 0 25px;
  border-bottom: 1px solid var(--global-divider-color, #e0e0e0);
}

.edu-icon {
  width: 50px;
  height: 50px;
  min-width: 50px;
  border-radius: 50%;
  background-color: #eaf1f8;
  color: #005A9C;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 23px;
}

.edu-content {
  flex: 1;
  min-width: 0;
}

.edu-date {
  color: #808080;
  font-size: 0.95rem;
  margin-bottom: 6px;
}

.edu-degree {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 6px;
}

.edu-institute {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 5px;
}

.edu-page a {
  color: #005A9C !important;
  text-decoration: none;
}

.edu-page a:hover {
  color: #003366 !important;
  text-decoration: underline;
}

.edu-location {
  font-size: 0.95rem;
  color: var(--global-text-color-light, #666666);
  margin-bottom: 12px;
}

.edu-details {
  font-size: 1rem;
  line-height: 1.7;
}

.edu-details p {
  margin: 3px 0;
}

/* ================= ACADEMIC MILESTONES ================= */

.milestone-timeline {
  border-left: 2px solid #005A9C;
  margin: 25px 0 35px 12px;
  padding-left: 30px;
}

.milestone-item {
  position: relative;
  padding-bottom: 28px;
}

.milestone-item:last-child {
  padding-bottom: 10px;
}

.milestone-item::before {
  content: "";
  position: absolute;
  left: -37px;
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: #005A9C;
}

.milestone-year {
  color: #005A9C;
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 6px;
}

.milestone-title {
  font-size: 1.15rem;
  font-weight: 700;
  margin-bottom: 5px;
}

.milestone-description {
  font-size: 1rem;
  line-height: 1.6;
  color: var(--global-text-color, #333333);
}

/* ================= MOBILE RESPONSIVE ================= */

@media (max-width: 576px) {
  .edu-item {
    gap: 12px;
  }

  .edu-icon {
    width: 38px;
    height: 38px;
    min-width: 38px;
    font-size: 18px;
  }

  .edu-degree {
    font-size: 1.1rem;
  }

  .edu-section-title {
    font-size: 1.4rem;
  }

  .milestone-title {
    font-size: 1.05rem;
  }
}


/* Institution logos */

.edu-institute-logo {
  flex: 0 0 155px;
  align-self: center;
  margin-left: auto;
  margin-right: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.edu-institute-logo img {
  width: 100%;
  height: 105px;
  object-fit: contain;
  transition: transform 0.25s ease;
}

.edu-institute-logo:hover img {
  transform: scale(1.06);
}

/* Mobile responsive layout */

@media (max-width: 576px) {
  .edu-institute-logo {
    flex: 0 0 75px;
    margin-right: 0;
  }

  .edu-institute-logo img {
    height: 65px;
  }
}


  /* Academic honors and awards */

.award-item {
  align-items: center;
  gap: 25px;
  padding: 22px 0;
}

.award-year {
  flex: 0 0 115px;
  box-sizing: border-box;
  padding: 12px 8px;
  border-radius: 6px;
  background-color: #eaf1f8;
  color: #005A9C;
  font-size: 1.15rem;
  font-weight: 700;
  text-align: center;
  white-space: nowrap;
  align-self: center;
}

.award-item .edu-degree {
  margin-bottom: 7px;
}

.award-item .edu-details {
  line-height: 1.6;
}

/* Mobile responsive layout */

@media (max-width: 576px) {
  .award-item {
    gap: 15px;
  }

  .award-year {
    flex: 0 0 90px;
    font-size: 0.9rem;
    padding: 10px 5px;
  }
}

  
</style>

<div class="edu-page">

<h1>Employment, education, and award</h1>

<!-- ================= RESEARCH EXPERIENCE ================= -->

<h2 class="edu-section-title">Employment</h2>

<!-- UCSF Postdoc -->

<div class="edu-item">

  <div class="edu-icon">
    <i class="fas fa-briefcase"></i>
  </div>

  <div class="edu-content">

    <div class="edu-date">Mar 2024 – Present</div>

    <div class="edu-degree">
      Postdoctoral Researcher
    </div>

    <div class="edu-institute">
      <a href="https://www.ucsf.edu/" target="_blank"
         rel="noopener noreferrer">
        University of California, San Francisco (UCSF)
      </a>
    </div>

    <div class="edu-location">
      San Francisco, California 94158, USA
    </div>

    <div class="edu-details">
      <p>
        <strong>PI:</strong>
        <a href="https://profiles.ucsf.edu/youngho.seo"
           target="_blank" rel="noopener noreferrer">
          Prof. Youngho Seo
        </a>
        (UC San Francisco and UC Berkeley)
      </p>
    </div>

  </div>

  <!-- UCSF Logo -->

  <a class="edu-institute-logo"
     href="https://www.ucsf.edu/"
     target="_blank" rel="noopener noreferrer">

    <img src="{{ '/assets/img/UCSF_logo.jpg' | relative_url }}"
         alt="UCSF Logo">

  </a>

</div>





<!-- Berkeley Lab Postdoc Affiliate -->

<div class="edu-item">
  <div class="edu-icon">
    <i class="fas fa-briefcase"></i>
  </div>

  <div class="edu-content">
    <div class="edu-date">May 2025 – Present</div>

    <div class="edu-degree">
      Postdoctoral Affiliate
    </div>

    <div class="edu-institute">
      <a href="https://www.lbl.gov/" target="_blank" rel="noopener noreferrer">
        Lawrence Berkeley National Laboratory (LBNL)
      </a>
    </div>

    <div class="edu-location">
      Berkeley, California 94720, USA
    </div>

    <div class="edu-details">
      <p>
        <strong>PI:</strong>
        <a href="https://www.javiercaravacaphd.com/about-me" target="_blank" rel="noopener noreferrer">
          Dr. Javier Caravaca
        </a>
        (Lawrence Berkeley National Lab)
      </p>
    </div>
  </div>

<!-- LBNL Logo -->

<a class="edu-institute-logo"
   href="https://www.lbl.gov/"
   target="_blank" rel="noopener noreferrer">

  <img src="{{ '/assets/img/Berkeley_Lab.jpg' | relative_url }}"
       alt="Berkeley Lab Logo">

</a>
  
</div>







<!-- TIFR Research Associate -->

<div class="edu-item">
  <div class="edu-icon">
    <i class="fas fa-briefcase"></i>
  </div>

  <div class="edu-content">
    <div class="edu-date">Jan 2024 – Feb 2024</div>

    <div class="edu-degree">
      Research Associate
    </div>

    <div class="edu-institute">
      <a href="https://main.tifr.res.in/" target="_blank" rel="noopener noreferrer">
        Tata Institute of Fundamental Research (TIFR), Mumbai
      </a>
    </div>

    <div class="edu-location">
      Mumbai, Maharashtra 400005, India
    </div>

    <div class="edu-details">
      <p>
        <strong>PI:</strong>
        <a href="https://www.tifr.res.in/~dnap/discrete-gamma-spectroscopy-of-atomic-nuclei.html" target="_blank" rel="noopener noreferrer">
          Prof. Rudrajyoti Palit
        </a>
      </p>
    </div>
  </div>
  <!-- TIFR Logo -->

<a class="edu-institute-logo"
   href="https://main.tifr.res.in/"
   target="_blank" rel="noopener noreferrer">

  <img src="{{ '/assets/img/TIFR_Logo.png' | relative_url }}"
       alt="TIFR Mumbai Logo">

</a>
</div>






<!-- ================= EDUCATION ================= -->

<h2 class="edu-section-title">Education</h2>

<!-- PhD -->

<div class="edu-item">
  <div class="edu-icon">
    <i class="fas fa-graduation-cap"></i>
  </div>

  <div class="edu-content">
    <div class="edu-date">Aug 2019 – Dec 2023</div>

    <div class="edu-degree">
      Doctor of Philosophy (Ph.D.) in Physics
    </div>

    <div class="edu-institute">
      <a href="https://main.tifr.res.in/" target="_blank" rel="noopener noreferrer">
        Tata Institute of Fundamental Research (TIFR), Mumbai
      </a>
    </div>

    <div class="edu-location">
     Mumbai, Maharashtra 400005, India
    </div>

    <div class="edu-details">
      <p>
        <strong>Thesis title:</strong>
        <em>Gamma-ray spectroscopy of ⁵⁴Cr and detector development</em>
      </p>

      <p>
        <strong>Ph.D. Supervisor:</strong>
        <a href="https://www.tifr.res.in/~dnap/discrete-gamma-spectroscopy-of-atomic-nuclei.html" target="_blank" rel="noopener noreferrer">
          Prof. Rudrajyoti Palit
        </a>
      </p>
    </div>
  </div>
    <!-- TIFR Logo -->

<a class="edu-institute-logo"
   href="https://main.tifr.res.in/"
   target="_blank" rel="noopener noreferrer">

  <img src="{{ '/assets/img/TIFR_Logo.png' | relative_url }}"
       alt="TIFR Mumbai Logo">

</a>
</div>


<!-- MSc -->

<div class="edu-item">
  <div class="edu-icon">
    <i class="fas fa-graduation-cap"></i>
  </div>

  <div class="edu-content">
    <div class="edu-date">Aug 2017 – Jul 2019</div>

    <div class="edu-degree">
      Master of Science (M.Sc.) in Physics
    </div>

    <div class="edu-institute">
      <a href="https://main.tifr.res.in/" target="_blank" rel="noopener noreferrer">
        Tata Institute of Fundamental Research (TIFR), Mumbai
      </a>
    </div>

    <div class="edu-location">
      Mumbai, Maharashtra 400005, India
    </div>

    <div class="edu-details">
      <p><strong>Academic Distinction:</strong> First Class</p>
    </div>
  </div>
    <!-- TIFR Logo -->

<a class="edu-institute-logo"
   href="https://main.tifr.res.in/"
   target="_blank" rel="noopener noreferrer">

  <img src="{{ '/assets/img/TIFR_Logo.png' | relative_url }}"
       alt="TIFR Mumbai Logo">

</a>
</div>




<!-- BSc -->

<div class="edu-item">
  <div class="edu-icon">
    <i class="fas fa-graduation-cap"></i>
  </div>

  <div class="edu-content">
    <div class="edu-date">Jul 2014 – Jun 2017</div>

    <div class="edu-degree">
      Bachelor of Science (B.Sc.) in Physics (Hons.)
    </div>

    <div class="edu-institute">
      <a href="https://midnaporecollege.ac.in/" target="_blank" rel="noopener noreferrer">
        Midnapore College (Autonomous)
      </a>
    </div>

    <div class="edu-location">
      Midnapore, West Bengal 721101, India
    </div>

    <div class="edu-details">
      <p><strong>Academic Distinction:</strong> First Class</p>
    </div>
  </div>
    <!-- Midnapore college Logo -->

<a class="edu-institute-logo"
   href="https://midnaporecollege.ac.in/"
   target="_blank" rel="noopener noreferrer">

  <img src="{{ '/assets/img/Midnapore_College_logo.png' | relative_url }}"
       alt="Midnapore College Logo">

</a>
</div>




<!-- ================= ACADEMIC HONORS AND AWARDS ================= -->

<h2 class="edu-section-title">Academic honors and awards</h2>


<!-- 2026 IEEE Trainee Grants -->

<div class="edu-item award-item">

  <div class="award-year">2026</div>

  <div class="edu-content">

    <div class="edu-degree">
      IEEE Trainee Grants
    </div>

    <div class="edu-details">
      IEEE NSS MIC RTSD Conference 2026, Granada, Spain.
    </div>

  </div>

</div>


<!-- 2025 Jordanov Award -->

<div class="edu-item award-item">

  <div class="award-year">2025</div>

  <div class="edu-content">

    <div class="edu-degree">
      Valentin T. Jordanov Radiation Instrumentation Award
    </div>

    <div class="edu-details">
      IEEE NSS MIC RTSD Conference 2025, Yokohama, Japan.
    </div>

  </div>

</div>


<!-- 2025 IEEE Trainee Grants -->

<div class="edu-item award-item">

  <div class="award-year">2025</div>

  <div class="edu-content">

    <div class="edu-degree">
      IEEE Trainee Grants
    </div>

    <div class="edu-details">
      IEEE NSS MIC RTSD Conference 2025, Yokohama, Japan.
    </div>

  </div>

</div>


<!-- 2024 IEEE Trainee Grants -->

<div class="edu-item award-item">

  <div class="award-year">2024</div>

  <div class="edu-content">

    <div class="edu-degree">
      IEEE Trainee Grants
    </div>

    <div class="edu-details">
      IEEE NSS MIC RTSD Conference 2024, Tampa, Florida, USA.
    </div>

  </div>

</div>


<!-- 2023 Infosys Leading Edge Award -->

<div class="edu-item award-item">

  <div class="award-year">2023</div>

  <div class="edu-content">

    <div class="edu-degree">
      Infosys-TIFR Leading Edge Travel Grant
    </div>

    <div class="edu-details">
      Awarded for international scientific travel.
    </div>

  </div>

</div>


<!-- 2021 Best Student Research Paper Award -->

<div class="edu-item award-item">

  <div class="award-year">2021</div>

  <div class="edu-content">

    <div class="edu-degree">
      Best Student Research Paper Award (1st Position)
    </div>

    <div class="edu-details">
      ANIMMA Conference 2021, Prague, Czech Republic.
    </div>

  </div>

</div>


<!-- 2017 IAPT Award -->

<div class="edu-item award-item">

  <div class="award-year">2017</div>

  <div class="edu-content">

    <div class="edu-degree">
      IAPT Award
    </div>

    <div class="edu-details">
      Ranked among the top 1% of graduate students in
      Physics at the national level in India.
    </div>

  </div>

</div>


<!-- Merit-cum-Means Scholarship -->

<div class="edu-item award-item">

  <div class="award-year">2012 – 2017</div>

  <div class="edu-content">

    <div class="edu-degree">
      Merit-cum-Means Scholarship
    </div>

    <div class="edu-details">
      By the Government of West Bengal, India.
    </div>

  </div>

</div>
