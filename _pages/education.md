---
layout: default
title: education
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
</style>

<div class="edu-page">

<h1>Experience and Education</h1>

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
      <a href="https://www.ucsf.edu/" target="_blank" rel="noopener noreferrer">
        University of California, San Francisco (UCSF)
      </a>
    </div>

    <div class="edu-location">
      San Francisco, California 94158, USA
    </div>

    <div class="edu-details">
      <p>
        <strong>PI:</strong>
        <a href="https://profiles.ucsf.edu/youngho.seo" target="_blank" rel="noopener noreferrer">
          Prof. Youngho Seo
        </a>
        (UC San Francisco, UC Berkeley, &amp; Berkeley National Lab)
      </p>
    </div>
  </div>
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
        (Lawrence Berkeley National Lab &amp; UC San Francisco)
      </p>
    </div>
  </div>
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
        Tata Institute of Fundamental Research (TIFR)
      </a>
    </div>

    <div class="edu-location">
      Mumbai 400005, India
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
        Tata Institute of Fundamental Research (TIFR)
      </a>
    </div>

    <div class="edu-location">
      Mumbai 400005, India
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
        Tata Institute of Fundamental Research (TIFR)
      </a>
    </div>

    <div class="edu-location">
      Mumbai 400005, India
    </div>

    <div class="edu-details">
      <p><strong>Academic Distinction:</strong> First Class</p>
    </div>
  </div>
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
</div>

<!-- ================= ACADEMIC MILESTONES & ACHIEVEMENTS ================= -->

<h2 class="edu-section-title">
  Academic news &amp; achievements
</h2>

  <!-- 2026 IEEE conference -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2026</div>
    <div class="milestone-title">
      Two oral presentations at the IEEE NSS MIC 2026 conference, @ Granada, Spain
    </div>
  </div>

  <!-- 2026 IEEE Trainee Grant -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2026</div>
    <div class="milestone-title">
      IEEE NSS MIC Trainee Grant, @ Granada, Spain
    </div>
  </div>
<div class="milestone-timeline">
  

  <!-- 2026 Theranostics paper-->
  <div class="milestone-item">
    <div class="milestone-year">Oct 2026</div>
    <div class="milestone-title">
      Paper accepted in Theranostics journal (I.F. = 14.9) on pair production tomography.
    </div>
  </div>


  <!-- 2025 Jordanov Award -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2025</div>
    <div class="milestone-title">
      Valentin T. Jordanov Radiation Instrumentation Award, @ Tokyo, Japan
    </div>
  </div>

  <!-- 2025 IEEE conference -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2025</div>
    <div class="milestone-title">
      Oral presentations at the IEEE NSS MIC 2025 conference (joint session), @ Tokyo, Japan
    </div>
  </div>

  
  <!-- 2025 IEEE Trainee Grant -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2025</div>
    <div class="milestone-title">
      IEEE NSS MIC Trainee Grant, @ Tokyo, Japan
    </div>
  </div>

    <!-- 2025 LBNL join -->
  <div class="milestone-item">
    <div class="milestone-year">May 2025</div>
    <div class="milestone-title">
      Joined as a postdoc affiliate @ Berkeley Lab, Berkeley, USA
    </div>
  </div>








  <!-- 2024 IEEE conference -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2024</div>
    <div class="milestone-title">
      Oral presentations at the IEEE NSS MIC 2024 conference, @ Tampa, USA
    </div>
  </div>

  <!-- 2024 IEEE Trainee Grant -->
  <div class="milestone-item">
    <div class="milestone-year">Oct, 2024</div>
    <div class="milestone-title">
      IEEE NSS MIC Trainee Grant, @ Tampa, USA
    </div>
  </div>

  <!-- 2024 Radiology Research Symposium -->
  <div class="milestone-item">
    <div class="milestone-year">Sept 2024</div>
    <div class="milestone-title">
      Oral presentation at the 21st Radiology Research Symposium, San Francisco, California, USA.
    </div>

  <!-- 2024 Invited talk at Anjaneya University -->
  <div class="milestone-item">
    <div class="milestone-year">Sept 2024</div>
    <div class="milestone-title">
    Invited talk on “Nuclear medical imaging” at Anjaneya University, India.
    </div>

  <!-- 2024 Invited lecture on GEANT4 school at IUAC -->
  <div class="milestone-item">
    <div class="milestone-year">Apr 2024</div>
    <div class="milestone-title">
    Invited lectures delivered at a school named “School on Detectors and GEANT4 Simulations” at IUAC Delhi, India.
    </div>

    <!-- 2024 Joined as UCSF postdoc  -->
  <div class="milestone-item">
    <div class="milestone-year">March 2024</div>
    <div class="milestone-title">
      New position as a postdoc @ University of California, San Francisco, California, USA
    </div>
  </div>

      <!-- Thesis defence  -->
  <div class="milestone-item">
    <div class="milestone-year">Feb 2024</div>
    <div class="milestone-title">
      Thesis defended at TIFR Mumbai; Completion of Ph.D. in Nuclear Physics
    </div>
  </div>





  <!-- 2023 Dec PhD Synopsis -->
  <div class="milestone-item">
    <div class="milestone-year">Dec 2023</div>
    <div class="milestone-title">
      PhD Synopsis, @ TIFR Mumbai
    </div>
  </div>

  
      <!-- 2023 DAE symposium  -->
  <div class="milestone-item">
    <div class="milestone-year">Dec 2023</div>
    <div class="milestone-title">
    Oral presentation at DAE symposium, IIT Indore, India.
    </div>
  </div>


      <!-- J-PET talk 2023  -->
  <div class="milestone-item">
    <div class="milestone-year">July 2023</div>
    <div class="milestone-title">
    Invited seminar on γ-ray imaging, Jagiellonian University, Krakow, Poland.
    </div>
  </div>


      <!-- 2023 Academic visit  -->
  <div class="milestone-item">
    <div class="milestone-year">July 2023</div>
    <div class="milestone-title">
      Academic lab visit in the J-PET group (Prof. Pawel Moskal) for one month @ Krakow, Poland 
    </div>
  </div>


      <!-- ANNIMA conference 2023  -->
  <div class="milestone-item">
    <div class="milestone-year">June 2023</div>
    <div class="milestone-title">
      ANIMMA 2023 conference, presented two abstracts, @ Lucca, Italy. 
    </div>
  </div>


        <!-- ANNIMA School 2023  -->
  <div class="milestone-item">
    <div class="milestone-year">June 2023</div>
    <div class="milestone-title">
      Attended International Summer School on Advancements in Nuclear Instrumentation Measurement
Methods and their Applications @ Pisa University, Italy.
    </div>
  </div>


  <!-- 2023 Infosys-TIFR Travel Grant -->
  <div class="milestone-item">
    <div class="milestone-year">Mar 2023</div>
    <div class="milestone-title">
      Infosys-TIFR “Leading Edge” Travel Grant, TIFR, India.
    </div>
  </div>




  <!-- 2022 DAE symposium -->
  <div class="milestone-item">
    <div class="milestone-year">May 2022</div>
    <div class="milestone-title">
      Oral presentation DAE Symposium 2022, Cotton University @ Guwahati, India.
    </div>
  </div>

    <!-- 2022 GEANT4 school - advance course -->
  <div class="milestone-item">
    <div class="milestone-year">Oct 2022</div>
    <div class="milestone-title">
     Got technical training from "Geant4 Advanced Course 2022" organized by CERN, Geneva. 
    </div>
  </div>

  <!-- 2022 IDATEN collaboration workshop -->
  <div class="milestone-item">
    <div class="milestone-year">June 2022</div>
    <div class="milestone-title">
      Participated in the IDATEN collaboration workshop in person @ GSI, Germany.
    </div>
  </div>

  <!-- 2022 Germany visit -->
  <div class="milestone-item">
    <div class="milestone-year">May-July 2022</div>
    <div class="milestone-title">
      Research visit (for three months) to GSI, Germany.
    </div>
  </div>

    <!-- 2022 GEANT4 school - 1st step -->
  <div class="milestone-item">
    <div class="milestone-year">May 2022</div>
    <div class="milestone-title">
     Got technical training from "First steps with GEANT4 school" organized by CERN, Geneva. 
    </div>
  </div>






  <!-- 2021 ISSSO workshop -->
  <div class="milestone-item">
    <div class="milestone-year">Oct 2021</div>
    <div class="milestone-title">
      Oral presentation at ISOI symposium, IISC Bangalore, India.
    </div>
  </div>

  <!-- 2021 ECT Talent school -->
  <div class="milestone-item">
    <div class="milestone-year">July 2021</div>
    <div class="milestone-title">
       Attended ECT* TALENT online School on Machine Learning applied to Nuclear Physics experiment held @ Trento, Italy.
    </div>
  </div>

  <!-- 2021 Best Student Paper Award -->
  <div class="milestone-item">
    <div class="milestone-year">June 2021</div>
    <div class="milestone-title">
      Best Student Paper Award (1st Position), @ Prague, Czech Republic.
    </div>
  </div>

  <!-- 2021 ANIMMA conference -->
  <div class="milestone-item">
    <div class="milestone-year">June 2021</div>
    <div class="milestone-title">
      Plenary oral presentation at ANIMMA Conference 2021 @ Prague, Czech Republic.
    </div>
  </div>

  <!-- 2021 TIFR workshop -->
  <div class="milestone-item">
    <div class="milestone-year">June 2021</div>
    <div class="milestone-title">
      Oral presentation at Indian National Gamma Ray Workshop @ TIFR, Mumbai.
    </div>
  </div>



  <!-- 2020 ELI-NP Autumn School -->
  <div class="milestone-item">
    <div class="milestone-year">Nov 2020</div>
    <div class="milestone-title">
     Participated in the ELI-NP Autumn School held online @ ELINP, Romania.
    </div>
  </div>

  <!-- 2020 SFR -->
  <div class="milestone-item">
    <div class="milestone-year">Mar 2020</div>
    <div class="milestone-title">
      Started SFR @ TIFR, Mumbai.
    </div>
  </div>


  <!-- Feb 2019 Hyperfine conference -->
  <div class="milestone-item">
    <div class="milestone-year">Feb 2019</div>
    <div class="milestone-title">
      Hyperfine conference 2019, attended @ Goa, India.
    </div>
  </div>

  <!-- 2018 JRF started -->
  <div class="milestone-item">
    <div class="milestone-year">Aug 2018</div>
    <div class="milestone-title">
      Started JRF @ TIFR Mumbai.
    </div>
  </div>

      <!-- Feb 2018 FIG18 conference -->
  <div class="milestone-item">
    <div class="milestone-year">Feb 2018</div>
    <div class="milestone-title">
      Frontiers in Gamma Ray Spectroscopy FIG18 conference, attended at TIFR.
    </div>
  </div>

  

  <!-- 2017 MSc admission -->
  <div class="milestone-item">
    <div class="milestone-year">Aug 2017</div>
    <div class="milestone-title">
      Started Int-PhD program in Physics @ TIFR Mumbai.
    </div>
  </div>

  <!-- MSc selection -->
  <div class="milestone-item">
    <div class="milestone-year">May-Jul 2017</div>
    <div class="milestone-title">
      Selected for the Int-PhD program at TIFR Mumbai, IMSC Chennai, IISER Pune,  TIFR Hyderabad, IIT Kanpur, IISER Kolkata, etc. (finally taken admission @ TIFR Mumbai). 
    </div>
  </div>

  <!-- 2017 IIT Kanpur-->
  <div class="milestone-item">
    <div class="milestone-year">Jun 2017</div>
    <div class="milestone-title">
      Offer letter for admission to the M.Sc. through JAM @ IIT Kanpur
    </div>
  </div>

    <!-- 2017 IIT JAM -->
  <div class="milestone-item">
    <div class="milestone-year">May 2017</div>
    <div class="milestone-title">
      Qualified IIT JAM (Joint Admission Test for Masters); AIR: 46
    </div>
  </div>

    <!-- 2017 JEST -->
  <div class="milestone-item">
    <div class="milestone-year">Apr 2017</div>
    <div class="milestone-title">
      Qualified JEST (for Int-PhD program); AIR: 10
    </div>
  </div>
  
  <!-- 2017 NGPE Award -->
  <div class="milestone-item">
    <div class="milestone-year">Apr 2017</div>
    <div class="milestone-title">
      National Graduate Physics Examination (NGPE), ranked among the national top 27 students.
      In the written exam, AIR: 1st
    </div>
  </div>




</div>
</div>
