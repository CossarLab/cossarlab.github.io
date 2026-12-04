---
header: images/cossar-protein-complex-banner.png
header-dark: true
---

{% include section.html %}

<div class="home-hero-copy">
  <div class="home-hero-kicker">OUR RESEARCH FOCUS</div>
  <h1>Targeting protein complexes to unlock new opportunities in drug discovery</h1>
  <p>
    At the Cossar Lab, we develop innovative chemical strategies to control
    protein function and unlock new opportunities for drug discovery.
  </p>
  <p>
    By combining chemical biology, molecular glue discovery and structural
    biophysics, we aim to reprogramme protein interactions, tackle challenging
    therapeutic targets and develop new approaches to treating human disease.
  </p>
</div>

{% include section.html %}

<style>
/* Make the homepage header use the banner as the visual hero */
header[data-big] {
  padding: 40px 20px 185px;
  min-height: 430px;
  box-shadow: inset 0 0 0 2000px rgba(3, 16, 34, 0.28);
}

/* Pull the first section upward so the focus text sits on the same hero */
main > section:first-of-type {
  margin-top: -150px;
  position: relative;
  z-index: 2;
  background: transparent !important;
  padding-top: 0;
  padding-bottom: 30px;
}

/* Overlay card for the research focus wording */
.home-hero-copy {
  max-width: 720px;
  margin: 0 auto 0 max(40px, calc((100% - 1000px) / 2));
  padding: 30px 34px;
  background: rgba(5, 18, 38, 0.72);
  border: 1px solid rgba(100, 224, 205, 0.22);
  border-radius: 18px;
  backdrop-filter: blur(6px);
  text-align: left;
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.28);
}

.home-hero-kicker {
  color: #64e0cd;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 12px;
}

.home-hero-copy h1 {
  color: #ffffff;
  margin: 0 0 16px;
  font-size: clamp(1.9rem, 2.8vw, 3rem);
  line-height: 1.1;
}

.home-hero-copy p {
  color: #d8e3ef;
  margin: 0 0 14px;
  line-height: 1.7;
}

.home-hero-copy p:last-child {
  margin-bottom: 0;
}

/* Mobile adjustments */
@media (max-width: 900px) {
  header[data-big] {
    padding: 30px 20px 150px;
    min-height: 360px;
  }

  main > section:first-of-type {
    margin-top: -110px;
  }

  .home-hero-copy {
    margin: 0 20px;
    padding: 24px;
  }
}

@media (max-width: 700px) {
  header[data-big] {
    padding: 24px 16px 120px;
    min-height: 320px;
  }

  main > section:first-of-type {
    margin-top: -85px;
  }

  .home-hero-copy h1 {
    font-size: 1.8rem;
  }
}
</style>

## Highlights

{% capture text %}

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

{%
  include button.html
  link="research"
  text="See our publications"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/d3sc01732j-ga.png"
  link="research"
  title="Our Research"
  text=text
%}

{% capture text %}

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

{%
  include button.html
  link="projects"
  text="Browse our projects"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/photo.jpg"
  link="projects"
  title="Our Projects"
  flip=true
  style="bare"
  text=text
%}

{% capture text %}

Meet our great team. 

{%
  include button.html
  link="team"
  text="Meet our team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/labphoto_2026.jpg"
  link="team"
  title="Our Team"
  text=text
%}

{% include section.html %}



<style>
.cossar-connect {
  background: #0c1829;
  color: #ffffff;
  padding: 44px 32px;
  border-radius: 18px;
  margin: 50px auto;
  text-align: left;
}

.cossar-connect .eyebrow {
  color: #64e0cd;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.cossar-connect h2 {
  color: #ffffff;
  margin: 8px 0 12px;
}

.cossar-connect .intro {
  color: #b4c1d1;
  margin-bottom: 26px;
}

.cossar-connect .cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.cossar-connect .card {
  display: flex;
  flex-direction: column;
  background: #173048;
  border: 1px solid #29445b;
  border-radius: 14px;
  overflow: hidden;
  text-decoration: none !important;
  color: #ffffff !important;
  transition: transform 0.25s, border-color 0.25s;
}

.cossar-connect .card:hover {
  transform: translateY(-5px);
  border-color: #64e0cd;
}

.cossar-connect .card-content {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding: 25px;
}

.cossar-connect .featured {
  background: linear-gradient(135deg, #173048, #124349);
}

.cossar-connect .card-image {
  width: 100%;
  height: 210px;
  object-fit: cover;
  display: block;
  margin: 0;
}

.cossar-connect .card i {
  font-size: 25px;
  color: #64e0cd;
  margin-bottom: 18px;
  display: block;
}

.cossar-connect .card h3 {
  color: #ffffff;
  font-size: 22px;
  margin: 0 0 12px;
}

.cossar-connect .card p {
  color: #b4c1d1;
  font-size: 15px;
  line-height: 1.7;
  margin: 0 0 20px;
}

.cossar-connect .cta {
  color: #64e0cd;
  font-weight: 600;
  display: block;
  margin-top: auto;
}

@media (max-width: 650px) {
  .cossar-connect {
    padding: 30px 20px;
  }

  .cossar-connect .cards {
    grid-template-columns: 1fr;
  }

  .cossar-connect .card-image {
    height: 190px;
  }
}
</style>

<section class="cossar-connect">

  <div class="eyebrow">COSSAR LAB</div>

  <h2>Explore &amp; Connect</h2>

  <p class="intro">
    Discover our research environment, scientific community
    and opportunities to connect with the Cossar Lab.
  </p>

  <div class="cards">

    <!-- IN THE LAB -->

    <a class="card featured"
       href="{{ '/in-the-lab/' | relative_url }}">

      <img class="card-image"
     src="{{ '/images/inthelab/NativeMS.png' | relative_url }}"
     alt="Experimental research in the Cossar Lab"
     loading="lazy">

      <div class="card-content">

        <i class="fa-solid fa-flask"></i>

        <h3>In the Lab</h3>

        <p>
          Go behind the scenes in the Cossar Lab.
          Discover the people, experimental techniques
          and technologies driving our research in
          chemical biology, biophysics and drug discovery.
        </p>

        <span class="cta">
          Explore our lab &rarr;
        </span>

      </div>

    </a>

    <!-- JOURNAL CLUB -->

    <a class="card featured"
       href="https://sites.dundee.ac.uk/alessio-ciulli/publications/journal-club/"
       target="_blank" rel="noopener noreferrer">

      <img class="card-image"
           src="{{ '/images/JounalClub.jpg' | relative_url }}"
           alt="Molecular glue research"
           loading="lazy">

      <div class="card-content">

        <i class="fa-solid fa-book-open"></i>

        <h3>CeTPD Journal Club</h3>

        <p>
          Explore the latest publications, emerging discoveries
          and scientific discussions from the Centre for
          Targeted Protein Degradation.
        </p>

        <span class="cta">
          Explore Journal Club &rarr;
        </span>

      </div>

    </a>

    <!-- LINKEDIN -->

    <a class="card"
       href="https://www.linkedin.com/in/peter-cossar-a4317368/"
       target="_blank" rel="noopener noreferrer">

      <div class="card-content">

        <i class="fa-brands fa-linkedin"></i>

        <h3>LinkedIn</h3>

        <p>
          Follow our research updates, publications
          and opportunities to join the lab.
        </p>

        <span class="cta">
          Connect &rarr;
        </span>

      </div>

    </a>

    <!-- UNIVERSITY PROFILE -->

    <a class="card"
       href="https://www.dundee.ac.uk/people/peter-cossar"
       target="_blank" rel="noopener noreferrer">

      <div class="card-content">

        <i class="fa-solid fa-graduation-cap"></i>

        <h3>University of Dundee</h3>

        <p>
          Explore Dr Peter Cossar's academic profile,
          research interests and affiliations.
        </p>

        <span class="cta">
          View profile &rarr;
        </span>

      </div>

    </a>

  </div>

</section>

## Funding and Acknowledgements

The Cossar Lab gratefully acknowledges funding from the **Royal Society** and the **Michael J. Fox Foundation for Parkinson's Research**, through the **LRRK2 Investigative Therapeutic Exchange (LITE)** initiative.

We also acknowledge the support of the **University of Dundee**, where our research is conducted within the Centre for Targeted Protein Degradation (CeTPD).

<div style="display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 45px; margin: 35px 0;">

  <!-- Royal Society -->
  <a href="https://royalsociety.org/" target="_blank" rel="noopener noreferrer">
    <img
      src="{{ '/images/RS-funder.jpg' | relative_url }}"
      alt="The Royal Society"
      style="max-width: 200px; max-height: 90px; object-fit: contain;"
    >
  </a>

  <!-- Michael J. Fox Foundation -->
  <a href="https://www.michaeljfox.org/" target="_blank" rel="noopener noreferrer">
    <img
      src="{{ '/images/MJFF.png' | relative_url }}"
      alt="Michael J. Fox Foundation"
      style="max-width: 220px; max-height: 90px; object-fit: contain;"
    >
  </a>

  <!-- University of Dundee -->
  <a href="https://www.dundee.ac.uk/" target="_blank" rel="noopener noreferrer">
    <img
      src="{{ '/images/cetpd.jpg' | relative_url }}"
      alt="University of Dundee"
      style="max-width: 200px; max-height: 90px; object-fit: contain;"
    >
  </a>

</div>
