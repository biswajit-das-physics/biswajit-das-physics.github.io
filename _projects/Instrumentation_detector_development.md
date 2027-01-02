---
layout: page
title: Instrumentation and Detector Development
description: Development of radiation detectors, position-sensitive detectors, and active collimator for INGA.
img: assets/img/instrumentation_collimator_design.png
importance: 2
category: work
related_publications: false
---

<style>
.instrumentation-content {
  text-align: justify;
  line-height: 1.75;
}

.instrumentation-content a {
  color: #005A9C !important;
}

.instrumentation-content .project-heading {
  color: #005A9C;
  font-size: 1.6rem;
  font-weight: 600;
  text-align: left;
  border-bottom: 2px solid #005A9C;
  padding-bottom: 8px;
  margin: 34px 0 20px;
}

.instrumentation-content .project-subheading {
  color: #005A9C;
  font-size: 1.35rem;
  font-weight: 600;
  border-bottom: none;
  padding-bottom: 0;
  text-align: left;
  margin: 24px 0 14px;
}

.instrumentation-content .research-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 38%);
  align-items: start;
  gap: 30px;
  margin: 18px 0 25px;
}

.instrumentation-content .research-row > div {
  min-width: 0;
}

.instrumentation-content .research-row p {
  text-align: justify;
  line-height: 1.8;
  margin: 0;
}

.instrumentation-content .research-row ul {
  margin: 0;
  padding-left: 1.35rem;
  line-height: 1.8;
  text-align: left;
}

.instrumentation-content .research-row li {
  margin-bottom: 5px;
}

.instrumentation-content .research-figure {
  width: 100%;
  max-width: 420px;
  margin: 0;
  justify-self: end;
  text-align: center;
}

.instrumentation-content .research-figure a.figure-link {
  display: block;
}

.instrumentation-content .research-figure img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  border-radius: 5px;
}

.instrumentation-content .research-caption {
  font-size: 0.85rem;
  color: var(--global-text-color-light, #808080);
  text-align: center;
  line-height: 1.5;
  margin-top: 10px;
}

.instrumentation-content .research-reference {
  font-size: 0.95rem;
  line-height: 1.75;
  text-align: left;
  overflow-wrap: anywhere;
  margin: 0 0 32px;
}

@media (max-width: 768px) {
  .instrumentation-content .research-row {
    grid-template-columns: minmax(0, 1fr);
    gap: 20px;
  }

  .instrumentation-content .research-figure {
    max-width: 420px;
    justify-self: center;
  }

  .instrumentation-content .project-heading {
    font-size: 1.4rem;
  }
}
</style>

<div class="instrumentation-content">

<!-- ================= PROJECT 1: ACTIVE COLLIMATOR ================= -->

<section>

<h2 class="project-heading">Active collimator development for hybrid gamma-ray detector arrays</h2>

<h3 class="project-subheading">Research overview</h3>

<div class="research-row">
  <div>
    <p>
      Conventional heavy-metal collimators in Compton-suppressed clover high-purity germanium (HPGe) detectors absorb incident gamma rays without providing an additional detection signal. To recover this information, we developed and characterized an active collimator consisting of eight bismuth germanate (BGO) scintillation crystals, each coupled to an individual photomultiplier tube. Experimental characterization with a <sup>60</sup>Co source demonstrated comparable Compton-suppressed peak-to-total ratios for the conventional heavy-metal collimator and the active collimator, with measured values of 0.430(5) and 0.438(5), respectively. GEANT4 simulations of a hybrid Indian National Gamma Array (INGA) comprising 24 clover HPGe detectors, 24 active collimators, and 18 LaBr<sub>3</sub>(Ce) detectors further indicated enhanced sensitivity to high-multiplicity gamma-ray cascades. For the simulated eleven-gamma cascade, the accessible multiplicity increased from approximately four with the clover detectors alone to eight with active collimators and up to eleven with LaBr<sub>3</sub>(Ce) detectors included. This development offers a promising approach to gamma-ray multiplicity selection and sum-energy calorimetry for nuclear structure investigations.
    </p>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_collimator_design.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_collimator_design.png' | relative_url }}"
           alt="Engineering drawings and photograph of the assembled eight-crystal BGO active collimator">
    </a>
    <figcaption class="research-caption">
      Engineering design and assembled BGO active collimator.
      Source: <a href="https://doi.org/10.1016/j.nima.2023.169030" target="_blank" rel="noopener noreferrer">Das et al. (2024), Fig. 1</a>.
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Research focus</h3>

<div class="research-row">
  <div>
    <ul>
      <li>Design and characterization of an eight-element BGO active collimator for Compton-suppressed clover HPGe detectors.</li>
      <li>Experimental evaluation of gamma-ray absorption, energy response, and peak-to-total ratio.</li>
      <li>GEANT4 modelling of the hybrid INGA detector configuration.</li>
      <li>Improved gamma-ray multiplicity selection for high-spin nuclear structure studies.</li>
      <li>Evaluation of sum-energy calorimetric applications using the hybrid array.</li>
    </ul>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_collimator_multiplicity.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_collimator_multiplicity.png' | relative_url }}"
           alt="GEANT4-simulated gamma-ray multiplicity distributions for three hybrid detector configurations and total energy versus multiplicity"
           loading="lazy">
    </a>
    <figcaption class="research-caption">
      GEANT4-simulated multiplicity distributions and summed-energy response for an eleven-gamma cascade in different hybrid array configurations.
      Source: <a href="https://doi.org/10.1016/j.nima.2023.169030" target="_blank" rel="noopener noreferrer">Das et al. (2024), Fig. 4</a>.
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Reference</h3>

<p class="research-reference">
  <strong>Biswajit Das</strong>, R. Palit, N.R. Khan Chowdhury, S. Saha, Md.S.R. Laskar, F.S. Babra, P. Dey, S.K. Jadhav, A. Kundu, Vishal Malik, B.S. Naidu, A. Sindhu, A.T. Vazhappilly, S.S. Ghugre, R. Raut, S. Bhattacharyya, G. Mukherjee, S. Mukhopadhyay, and R.P. Singh.<br>
  <a href="https://doi.org/10.1016/j.nima.2023.169030" target="_blank" rel="noopener noreferrer">A novel active collimator for compton-suppressed clover HPGe detector and its role in a hybrid gamma detector array</a>.<br>
  <em>Nucl. Instrum. Methods Phys. Res. A</em> <strong>1060</strong>, 169030 (2024).
  <a href="https://doi.org/10.1016/j.nima.2023.169030" target="_blank" rel="noopener noreferrer">DOI: 10.1016/j.nima.2023.169030</a>.
</p>

</section>

<!-- ================= PROJECT 2: GAGG SCANNING SYSTEM ================= -->

<section>

<h2 class="project-heading">GAGG(Ce)-based compact 3D scanning system for gamma-ray detectors</h2>

<h3 class="project-subheading">Research overview</h3>

<div class="research-row">
  <div>
    <p>
      We developed a compact position-sensitive detector based on a cerium-doped gadolinium aluminium gallium garnet (GAGG(Ce)) scintillator coupled to a 64-channel position-sensitive photomultiplier tube (PSPMT) for rapid assessment of the active volume of gamma-ray detectors. A resistive charge-division network reduces the 64 anode outputs to four position-encoding signals, substantially simplifying the readout electronics. Using oppositely directed 511 keV annihilation photons from a <sup>22</sup>Na source, coincidence measurements enable reconstruction of front-face and side-face projections of HPGe detectors. A spatial resolution of approximately 3 mm FWHM was obtained near the centre of the GAGG crystal using a 2 mm collimated source. Scans of a single-crystal coaxial HPGe detector at reverse-bias voltages from 100 to 3000 V visualized the progressive growth of the active depletion region towards the axial cavity, with the tested detector becoming almost fully depleted at approximately 1500 V. The technique also revealed a dysfunctional region in one crystal of a clover HPGe detector. Supported by GEANT4 simulations, the system provides a practical alternative to time-consuming point-by-point scanning for detector diagnostics and characterization.
    </p>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_gagg_design.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_gagg_design.png' | relative_url }}"
           alt="GAGG(Ce) scintillator, H8500C photomultiplier, readout connections, and coupled detector assembly"
           loading="lazy">
    </a>
    <figcaption class="research-caption">
      GAGG(Ce) crystal, multianode photomultiplier, 64-channel readout, and assembled position-sensitive detector.
      Source: <a href="https://doi.org/10.1016/j.nima.2022.167928" target="_blank" rel="noopener noreferrer">Das et al. (2023), Fig. 1</a>.
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Research focus</h3>

<div class="research-row">
  <div>
    <ul>
      <li>Development of compact position-sensitive GAGG(Ce) scintillation detectors and reduced-channel readout electronics.</li>
      <li>Coincidence imaging using 511 keV annihilation photons.</li>
      <li>Non-invasive assessment of the active volume of coaxial and clover HPGe detectors through front-face and side-face scans.</li>
      <li>Visualization of bias-dependent depletion-region growth and identification of dysfunctional detector regions.</li>
      <li>Experimental characterization and GEANT4-based validation of gamma-ray detector response.</li>
    </ul>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_gagg_active_volume.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_gagg_active_volume.png' | relative_url }}"
           alt="Measured HPGe front-face coincidence images and line profiles for reverse-bias voltages from 100 to 3000 volts"
           loading="lazy">
    </a>
    <figcaption class="research-caption">
      Experimental front-face images of a coaxial HPGe detector at different reverse-bias voltages, illustrating the depletion-region growth.
      Source: <a href="https://doi.org/10.1016/j.nima.2022.167928" target="_blank" rel="noopener noreferrer">Das et al. (2023), Fig. 4</a>.
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Reference</h3>

<p class="research-reference">
  <strong>Biswajit Das</strong>, A. Kundu, R. Palit, V. Malik, P. Dey, D. Negi, S.K. Jadhav, A.T. Vazhappilly, and B.S. Naidu.<br>
  <a href="https://doi.org/10.1016/j.nima.2022.167928" target="_blank" rel="noopener noreferrer">Development of a GAGG(Ce)-based compact 3D scanning setup for assessment of active volume in γ-ray detectors</a>.<br>
  <em>Nucl. Instrum. Methods Phys. Res. A</em> <strong>1048</strong>, 167928 (2023).
  <a href="https://doi.org/10.1016/j.nima.2022.167928" target="_blank" rel="noopener noreferrer">DOI: 10.1016/j.nima.2022.167928</a>.
</p>

</section>

<!-- ================= PROJECT 3: POSITION-SENSITIVE LaBr3(Ce) ================= -->

<section>

<h2 class="project-heading">Position-sensitive LaBr<sub>3</sub>(Ce) detector for gamma-ray imaging</h2>

<h3 class="project-subheading">Research overview</h3>

<div class="research-row">
  <div>
    <p>
      We developed and characterized a position-sensitive fast scintillation detector by coupling a LaBr<sub>3</sub>(Ce) crystal to a multianode position-sensitive photomultiplier tube. A compact resistive readout network provides four position-dependent anode signals, while the cathode signal is used for energy and timing measurements. Experimental characterization yielded an energy resolution of approximately 6% at 511 keV, a coincidence timing resolution of 761(2) ps with a complementary LaBr<sub>3</sub>(Ce) detector, and a measured spatial resolution of approximately 3.5–4.0 mm FWHM using a 2 mm collimated 122 keV gamma-ray source. Coincidence measurements demonstrated two-dimensional reconstruction of the geometry of a hexagonal BGO crystal and a cylindrical LaBr<sub>3</sub>(Ce) crystal, with GEANT4 simulations supporting the experimental findings. A complementary simulation of Compton backscattering further investigated the feasibility of imaging a metallic ring. The research establishes a compact platform for position-sensitive gamma-ray measurements, detector scanning, and future development of radiation imaging systems, including potential applications as an absorber in Compton cameras.
    </p>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_labr3_design.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_labr3_design.png' | relative_url }}"
           alt="Front, side, and rear views of the position-sensitive LaBr3(Ce) detector showing its signal readout"
           loading="lazy">
    </a>
    <figcaption class="research-caption">
      Front, side, and rear views of the LaBr<sub>3</sub>(Ce)–PSPMT detector and compact resistive readout electronics.
      Source: <a href="https://doi.org/10.1051/epjconf/202125311005" target="_blank" rel="noopener noreferrer">Das et al. (2021), Fig. 1</a>
      (<a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener noreferrer">CC BY 4.0</a>; cropped from published page).
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Research focus</h3>

<div class="research-row">
  <div>
    <ul>
      <li>Development of fast position-sensitive LaBr<sub>3</sub>(Ce) scintillation detector systems.</li>
      <li>Compact charge-division electronics and reconstruction of gamma-ray interaction positions.</li>
      <li>Experimental evaluation of energy, spatial, and coincidence timing resolution.</li>
      <li>Coincidence-based two-dimensional gamma-ray imaging and GEANT4 validation.</li>
      <li>Simulation studies of Compton backscattering imaging and potential Compton camera applications.</li>
    </ul>
  </div>
  <figure class="research-figure">
    <a class="figure-link" href="{{ '/assets/img/instrumentation_labr3_imaging.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/assets/img/instrumentation_labr3_imaging.png' | relative_url }}"
           alt="Experimental two-dimensional coincidence image of a hexagonal BGO detector reconstructed with the position-sensitive LaBr3(Ce) detector"
           loading="lazy">
    </a>
    <figcaption class="research-caption">
      Experimentally reconstructed two-dimensional image of a hexagonal BGO detector using 511 keV coincidence events.
      Source: <a href="https://doi.org/10.1051/epjconf/202125311005" target="_blank" rel="noopener noreferrer">Das et al. (2021), Fig. 8(B)</a>
      (<a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener noreferrer">CC BY 4.0</a>; panel B extracted).
    </figcaption>
  </figure>
</div>

<h3 class="project-subheading">Reference</h3>

<p class="research-reference">
  <strong>Biswajit Das</strong>, R. Palit, R. Donthi, A. Kundu, Md. S. R. Laskar, P. Dey, D. Negi, F. S. Babra, S. Jadhav, B. S. Naidu, and A. T. Vazhappilly.<br>
  <a href="https://doi.org/10.1051/epjconf/202125311005" target="_blank" rel="noopener noreferrer">Development of a position-sensitive fast scintillator (LaBr<sub>3</sub>(Ce)) detector setup for gamma-ray imaging application</a>.<br>
  <em>EPJ Web of Conferences</em> <strong>253</strong>, 11005 (2021), ANIMMA 2021.
  <a href="https://doi.org/10.1051/epjconf/202125311005" target="_blank" rel="noopener noreferrer">DOI: 10.1051/epjconf/202125311005</a>.
</p>

</section>

</div>
