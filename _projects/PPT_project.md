---
layout: page
title: Pair Production Tomography (PPT)
description: An emerging imaging modality for MeV-scale gamma-emitting theranostic radionuclides.
img: assets/img/Cover_Img_NEW_1.png
importance: 1
category: work
related_publications: false
---

<style>

/* Research content */

.research-content {
  text-align: justify;
  line-height: 1.75;
}

/* Section headings */

.research-content h2 {
  color: #005A9C;
  font-weight: 600;
  font-size: 1.5rem;
  border-bottom: 2px solid #005A9C;
  padding-bottom: 8px;
  margin-top: 30px;
  margin-bottom: 18px;
}

/* Headings without horizontal lines */

.research-content h2.no-divider {
  border-bottom: none;
  padding-bottom: 0;
}

/* Hyperlink color */

.research-content a {
  color: #005A9C !important;
}

/* Research figures */

.research-figure {
  text-align: center;
  margin: 30px auto;
}

.research-figure img {
  width: 100%;
  max-width: 1100px;
  height: auto;
  border-radius: 5px;
}

/* Research overview layout */

.research-overview {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 38%);
  align-items: start;
  gap: 30px;
  margin-top: 20px;
  margin-bottom: 25px;
}

/* Research paragraph */

.research-overview p {
  text-align: justify;
  line-height: 1.8;
  margin: 0;
}

/* First image: right-side image */

.research-overview .research-figure {
  width: 100%;
  max-width: 420px;
  margin: 0;
  justify-self: end;
}

.research-overview .research-figure img {
  width: 100%;
  height: auto;
  border-radius: 5px;
  display: block;
}

/* Individual figure blocks */

.research-image-block {
  margin-bottom: 25px;
}

.research-image-block:last-child {
  margin-bottom: 0;
}

/* Second image: PPT experimental results */

.research-result {
  text-align: center;
  margin: 25px auto;
}

.research-result img {
  width: 65%;
  max-width: 650px;
  height: auto;
  display: block;
  margin: 0 auto;
  border-radius: 5px;
}

/* Figure captions */

.research-caption {
  font-size: 0.85rem;
  color: #808080;
  text-align: center;
  line-height: 1.5;
  margin-top: 10px;
}

/* Mobile responsive layout */

@media (max-width: 768px) {

  .research-overview {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .research-overview .research-figure {
    max-width: 420px;
    justify-self: center;
  }

  .research-result img {
    width: 100%;
    max-width: 650px;
  }

}

</style>


<div class="research-content" markdown="1">


<!-- ================= RESEARCH OVERVIEW ================= -->

<h2 class="no-divider">Research overview</h2>

<div class="research-overview">

  <!-- Left-side research description -->

  <div>

    <p>
      Pair production tomography (PPT) is an emerging imaging
      modality that enables tomographic imaging of high-energy
      gamma-emitting radionuclides by exploiting the electron–positron
      pair production process and the subsequent detection of
      coincident 511 keV annihilation photons. Our research focuses
      on the development and experimental validation of PPT as a
      novel imaging technology for nuclear medicine, with particular
      emphasis on imaging MeV-scale gamma-emitting theranostic
      radionuclides relevant to targeted alpha therapy (TAT).
      This research involves experimental investigations using
      clinical and preclinical PET systems, Monte Carlo simulations,
      image reconstruction, and imaging of
      <sup>212</sup>Pb decay daughters, with the broader objective
      of advancing molecular imaging technologies for cancer
      theranostics and radiopharmaceutical therapy.
    </p>

  </div>


  <!-- Figure 1: PPT principle -->

  <div class="research-figure">

    <div class="research-image-block">

      <img src="{{ '/assets/img/Cover_Img_NEW_1.png' | relative_url }}"
           alt="Pair production tomography principle">

      <div class="research-caption">
        Principle of pair production tomography for imaging
        high-energy gamma-emitting theranostic radionuclides.
      </div>

    </div>

  </div>

</div>


<!-- ================= RESEARCH FOCUS ================= -->

<h2 class="no-divider">Research focus</h2>

- Demonstration of pair production tomography.
- Imaging of MeV-scale gamma-emitting radionuclides (<sup>212</sup>Pb daughter) using PET.
- Experimental validation using clinical and preclinical PET systems.
- Monte Carlo simulation and image reconstruction.
- Applications in targeted alpha therapy and cancer theranostics.


<!-- ================= FIGURE 2: PPT RESULTS ================= -->

<div class="research-result">

  <img src="{{ '/assets/img/PPT_results.png' | relative_url }}"
       alt="Pair production tomography imaging results">

  <div class="research-caption">
    Experimental imaging results obtained using
    pair production tomography.
  </div>

</div>


<!-- ================= RELATED PUBLICATIONS ================= -->

<h2>Reference</h2>

**Biswajit Das**, Robin Peter, Javier Caravaca, and Youngho Seo, *Pair production tomography enables imaging of MeV-scale gamma-emitting theranostic radionuclides*, Theranostics 17(2), 716–733 (2027). [DOI: 10.7150/thno.139082](https://doi.org/10.7150/thno.139082).

</div>
