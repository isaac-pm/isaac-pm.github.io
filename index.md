<style>
  #header {
    display: none !important;
  }

  section {
    margin-top: 0 !important;
    max-width: 800px !important;
  }

  .wrapper {
    max-width: 800px !important;
  }

  .intro {
    margin-bottom: 28px;
  }

  .intro p {
    margin: 4px 0;
    color: #c0c0c0;
  }

  .links a {
    display: inline-block;
    background-color: #444;
    color: #fff;
    border: 1px solid #666;
    padding: 6px 14px;
    margin: 10px 6px 0 0;
    border-radius: 5px;
    font-size: 0.85em;
    font-weight: bold;
    text-transform: uppercase;
    text-decoration: none;
    transition: background-color 0.3s, border-color 0.3s;
  }

  .links a:hover {
    background-color: #666;
    border-color: #888;
  }

  .card {
    background-color: #333;
    padding: 20px;
    margin: 20px 0;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
  }

  .card h3 {
    margin: 0;
    color: #c0c0c0;
    font-size: 1.2em;
  }

  .card .org {
    margin: 2px 0 8px;
    color: #a8a8a8;
    font-style: italic;
  }

  .card ul {
    margin: 0;
    padding-left: 20px;
  }

  .card li {
    margin: 4px 0;
    color: #e0e0e0;
    font-size: 0.9em;
    line-height: 1.4;
  }

  .date {
    display: inline-block;
    background-color: #555;
    color: #fff;
    font-size: 0.8em;
    padding: 4px 8px;
    border-radius: 4px;
    margin-bottom: 10px;
    font-weight: bold;
  }

  .compact li {
    margin: 6px 0;
  }

  .compact .when {
    color: #a8a8a8;
    font-size: 0.85em;
  }

  /* Follows the browser or system setting. Dark is the theme default. */
  :root {
    color-scheme: light dark;
  }

  @media (prefers-color-scheme: light) {
    body {
      background: #fafafa;
      color: #2b2b2b;
    }

    h1, h2, h3, h4, h5, h6 {
      color: #1c1c1c;
    }

    section a {
      color: #26428b;
    }

    section a:hover {
      color: #4a6bc4;
    }

    ul {
      list-style-image: none;
    }

    hr {
      height: 1px;
      background: #d8d8d8;
    }

    section #title p,
    .intro p {
      color: #4a4a4a;
    }

    .links a {
      background-color: #fff;
      color: #26428b;
      border-color: #c4c9d6;
    }

    .links a:hover {
      background-color: #26428b;
      color: #fff;
      border-color: #26428b;
    }

    .card {
      background-color: #fff;
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.15);
    }

    .card h3 {
      color: #1c1c1c;
    }

    .card li {
      color: #333;
    }

    .card .org,
    .compact .when {
      color: #666;
    }

    .date {
      background-color: #e6eaf4;
      color: #26428b;
    }
  }
</style>

<div class="intro">
  <h1>Isaac Palma-Medina</h1>
  <p>I work on GPU computing and performance engineering for scientific applications. MSc student in High Performance Computing at the University of Luxembourg. Former collaborator at the LHCb experiment, CERN.</p>
  <p>I am looking for a PhD position in HPC or GPU computing that starts in 2027.</p>
  <div class="links">
    <a href="assets/CV%20Isaac%20Palma%20Medina.pdf" target="_blank">Curriculum Vitae</a>
    <a href="https://www.linkedin.com/in/isaac-palma-medina-9301a1264" target="_blank">LinkedIn</a>
    <a href="https://github.com/Isaac-PM" target="_blank">GitHub</a>
    <a href="mailto:isaacpalma21@gmail.com">Email</a>
  </div>
</div>

## Experience

<div class="card">
  <div class="date">Mar. 2026 — Present</div>
  <h3>Student Researcher & Teaching Assistant</h3>
  <p class="org">University of Luxembourg (UniLu)</p>
  <ul>
    <li><strong>Master's thesis</strong> — GPU parallelization of Cost Function Network (CFN) solving. Developed an exact branch-and-bound solver in C++ as the verified baseline for the GPU version. Supervisor: Pierre Talbot.</li>
    <li><strong>Efficient use of HPC resources</strong> — developed a portable benchmark suite with ReFrame, Apptainer and Slurm for clusters in Luxembourg and Costa Rica. Measured the carbon footprint of a job on a shared node.</li>
    <li><strong>Anomaly detection in weather-station data</strong> — compared seven unsupervised methods on a network of 13 stations, and trained a self-supervised LSTM autoencoder, with the University of Costa Rica.</li>
    <li><strong>Teaching assistant, Parallel Computing</strong> — review student solutions and give technical support in class.</li>
  </ul>
</div>

<div class="card">
  <div class="date">Jul. 2024 — Sept. 2025</div>
  <h3>Collaborator and Summer Student</h3>
  <p class="org">LHCb Experiment, European Organization for Nuclear Research (CERN)</p>
  <ul>
    <li>Co-developed the reconstruction for the RICH particle-identification detectors in CUDA, from raw-data decoding to photon reconstruction. The code is merged into the main branch of Allen, the GPU trigger software of LHCb.</li>
    <li>CERN Summer Student (Jul. — Aug. 2024): compared track resolution between the GPU and CPU trigger stages. The results supported the move of RICH to GPUs.</li>
    <li>Collaborator from Sept. 2024, funded by CNCA (CeNAT-CONARE), Costa Rica.</li>
  </ul>
</div>

<div class="card">
  <div class="date">Mar. 2023 — Nov. 2024</div>
  <h3>Software Developer</h3>
  <p class="org">9-1-1 Emergency System of Costa Rica · University of Costa Rica</p>
  <ul>
    <li>Led, as Scrum Master, the development of a real-time staff-scheduling system, valued at over US$50,000, for the national emergency service.</li>
    <li>Developed a digital emergency-call management system that replaced manual workflows.</li>
  </ul>
</div>

## Education

<div class="card">
  <div class="date">Sept. 2025 — Present</div>
  <h3>Master's Degree in High Performance Computing</h3>
  <p class="org">University of Luxembourg (UniLu)</p>
  <ul>
    <li>Full scholarship from the Government of Luxembourg; UniLu International Awards 2026 awardee.</li>
    <li>European Master for High Performance Computing (EUMaster4HPC) track. Expected completion: summer 2027.</li>
  </ul>
</div>

<div class="card">
  <div class="date">Feb. 2021 — Jun. 2025</div>
  <h3>Bachelor's Degree in Information Systems Engineering</h3>
  <p class="org">National University of Costa Rica (UNA)</p>
  <ul>
    <li>Highest GPA in the program (9.61/10), 2024 Distinguished Student Award.</li>
    <li>Academic-excellence scholarship.</li>
  </ul>
</div>

## Publications

<ul class="compact">
  <li>“Cross-Method Agreement in Unsupervised Anomaly Detection across a Distributed Meteorological Sensor Network in Costa Rica,” <em>IEEE BioInspired Processing</em>, 2026. In press.</li>
  <li>“Public Emergency Alerts as Weak Labels for Weather Station Anomaly Detection: Evaluating an LSTM Autoencoder in Costa Rica,” <em>Preprints.org</em>, 2026. <a href="https://www.preprints.org/manuscript/202611.0226" target="_blank">[preprint]</a></li>
  <li>“Studies on the track resolution difference between HLT1 and HLT2 at LHCb’s RICH1 subdetector,” <em>CERN</em>, 2024. <a href="https://repository.cern/records/hyzcb-4nn85" target="_blank">[report]</a></li>
</ul>

## Selected talks & activities

<ul class="compact">
  <li>Instructor — Introduction to HPC Workshop, 60+ participants across two editions, UNA <span class="when">· 2025, 2026</span></li>
  <li>Invited Speaker — “From International Experience to Research: HPC and AI from Costa Rica,” IEEE Student Branch, UNA <span class="when">· Sept. 2026</span></li>
  <li>1st Place, Team Challenge — Costa Rica HPC School (Kokkos & MPI), CNCA <span class="when">· Jan. 2025</span></li>
  <li>Participant & Local Organizing Support — CERN Latin-American School of High-Energy Physics (CLASHEP) <span class="when">· May 2025</span></li>
  <li>Instructor — Free Community Python Course, 100+ participants, Cisco NetAcad & UNA <span class="when">· 2023 — 2024</span></li>
</ul>

**Languages:** Spanish (native) · English (C1) · French (beginner)

<small>
Last updated: 2026-12-08
</small>
