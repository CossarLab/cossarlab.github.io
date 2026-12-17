

---
header: images/cossar-protein-complex-banner.png
header-dark: true
seo_title: "Cossar Lab | Molecular Glues & Chemical Biology | Dundee"
description: "The Cossar Lab at the University of Dundee develops molecular glues and induced-proximity technologies to reprogramme protein interactions and advance drug discovery."
---

<style>
/* ---------- HOMEPAGE HERO ---------- */
/* Keep the template's title, logo/animation and navigation over the banner. */
header[data-big] {
  min-height: 420px;
  padding: 50px 24px 60px;
  background: #03152c;
  box-shadow: none;
}

header[data-big]::before {
  background-size: contain;
  background-position: center center;
  background-repeat: no-repeat;
  opacity: 0.60;
}

header[data-big] .title-text,
header[data-big] nav a {
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.85);
}

/* A dedicated dark section below the banner: no negative margins or clipping. */
main > section:first-of-type {
  background: #03152c !important;
  padding: 30px 24px 48px;
}

.home-hero-copy {
  max-width: 880px;
  margin: 0 auto;
  text-align: center;
}

.home-hero-copy p {
  margin: 0 auto 16px;
  color: #dce8f4;
  font-size: 17px;
  line-height: 1.75;
  text-align: center;
}

.home-hero-copy p:last-child { margin-bottom: 0; }

.home-hero-copy .lead {
  color: #ffffff;
  font-size: clamp(18px, 2vw, 22px);
  font-weight: 600;
  line-height: 1.6;
}

/* ---------- HIGHLIGHTS ---------- */
.home-highlights .feature {
  margin: 32px 0 52px;
}

.home-highlights .feature:last-child {
  margin-bottom: 10px;
}

/* ---------- EXPLORE & CONNECT ---------- */
/* Use a div, not a nested section: the theme adds padding to all sections. */
.cossar-connect {
  background: #0c1829;
  color: #ffffff;
  padding: 42px 32px;
  border-radius: 18px;
  margin: 0 auto;
  max-width: 1060px;
  box-sizing: border-box;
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
  line-height: 1.7;
  margin: 0 auto 26px;
  max-width: 650px;
  text-align: center;
}

.cossar-connect .cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

/* Override the Lab Website theme's global .card width and margins. */
.cossar-connect .card {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  width: 100%;
  max-width: none;
  margin: 0;
  background: #173048;
  border: 1px solid #29445b;
  border-radius: 14px;
  box-shadow: none;
  overflow: hidden;
  text-decoration: none !important;
  color: #ffffff !important;
  transition: transform 0.25s, border-color 0.25s;
  box-sizing: border-box;
}

.cossar-connect .card:hover,
.cossar-connect .card:focus-visible {
  transform: translateY(-3px);
  border-color: #64e0cd;
}

.cossar-connect .featured {
  background: linear-gradient(135deg, #173048, #124349);
}

.cossar-connect .card-image {
  display: block;
  width: 100%;
  height: 215px;
  object-fit: cover;
  object-position: center 35%;
  margin: 0;
  border-radius: 0;
}

.cossar-connect .card-content {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding: 24px;
  text-align: left;
}

.cossar-connect .card i {
  display: block;
  color: #64e0cd;
  font-size: 25px;
  margin-bottom: 16px;
}

.cossar-connect .card h3 {
  color: #ffffff;
  font-size: 22px;
  margin: 0 0 12px;
  text-align: left;
}

.cossar-connect .card p {
  color: #b4c1d1;
  font-size: 15px;
  line-height: 1.7;
  margin: 0 0 20px;
  text-align: left;
}

.cossar-connect .cta {
  display: block;
  color: #64e0cd;
  font-weight: 600;
  margin-top: auto;
}

/* ---------- FUNDERS ---------- */
.home-funding-logos {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 25px 45px;
  margin: 35px auto 10px;
}

.home-funding-logos a {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 90px;
  max-width: 220px;
}

.home-funding-logos img {
  display: block;
  max-width: 100%;
  max-height: 90px;
  width: auto;
  height: auto;
  object-fit: contain;
}

/* ---------- RESPONSIVE ---------- */
@media (max-width: 800px) {
  header[data-big] {
    min-height: 350px;
    padding: 35px 20px 45px;
  }

  .home-highlights .feature {
    margin: 26px 0 40px;
  }
}

@media (max-width: 650px) {
  header[data-big] {
    min-height: 0;
    padding: 28px 16px 36px;
  }

  header[data-big]::before {
    background-position: center center;
  }

  main > section:first-of-type {
    padding: 28px 20px 34px;
  }

  .home-hero-copy p { font-size: 15px; }

  .cossar-connect {
    padding: 30px 20px;
    border-radius: 14px;
  }

  .cossar-connect .cards {
    grid-template-columns: 1fr;
  }

  .cossar-connect .card-image { height: 190px; }
  .cossar-connect .card-content { padding: 22px; }
  .home-funding-logos { gap: 20px 30px; }
  .home-funding-logos a { max-width: 180px; }
}
</style>

<div class="home-hero-copy">
  <p class="lead">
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

## Highlights

<div class="home-highlights">

{% capture research_text %}

We develop molecular glues and induced-proximity strategies to target protein complexes, including challenging and partially disordered proteins.

{% include button.html
  link="research"
  text="Explore our research"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{% include feature.html
  image="images/d3sc01732j-ga.png"
  link="research"
  title="Our Research"
  text=research_text
%}

{% capture team_text %}

Meet the researchers bringing together chemistry, biophysics and structural biology to understand and reprogramme protein interactions.

{% include button.html
  link="team"
  text="Meet our team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{% include feature.html
  image="images/labphoto_2026.jpg"
  link="team"
  title="Our Team"
  text=team_text
  flip=true
%}

</div>

{% include section.html %}

<div class="cossar-connect">
  <div class="eyebrow">COSSAR LAB</div>
  <h2>Explore &amp; Connect</h2>
  <p class="intro">
    Discover our research environment, scientific community and opportunities
    to connect with the Cossar Lab.
  </p>

  <div class="cards">
    <a class="card featured" href="{{ '/in-the-lab/' | relative_url }}">
      <img class="card-image"
           src="{{ '/images/inthelab/NativeMS.png' | relative_url }}"
           alt="A researcher working at the native mass spectrometer"
           loading="lazy">
      <div class="card-content">
        <i class="fa-solid fa-flask" aria-hidden="true"></i>
        <h3>In the Lab</h3>
        <p>
          Go behind the scenes in the Cossar Lab. Discover the people,
          experimental techniques and technologies driving our research.
        </p>
        <span class="cta">Explore our lab &rarr;</span>
      </div>
    </a>

    <a class="card featured"
       href="https://sites.dundee.ac.uk/alessio-ciulli/publications/journal-club/"
       target="_blank" rel="noopener noreferrer">
      <img class="card-image"
           src="{{ '/images/JounalClub.jpg' | relative_url }}"
           alt="CeTPD Journal Club"
           loading="lazy">
      <div class="card-content">
        <i class="fa-solid fa-book-open" aria-hidden="true"></i>
        <h3>CeTPD Journal Club</h3>
        <p>
          Explore the latest publications, emerging discoveries and scientific
          discussions from the Centre for Targeted Protein Degradation.
        </p>
        <span class="cta">Explore Journal Club &rarr;</span>
      </div>
    </a>

    <a class="card"
       href="https://www.linkedin.com/in/peter-cossar-a4317368/"
       target="_blank" rel="noopener noreferrer">
      <div class="card-content">
        <i class="fa-brands fa-linkedin" aria-hidden="true"></i>
        <h3>LinkedIn</h3>
        <p>Follow our research updates, publications and opportunities to join the lab.</p>
        <span class="cta">Connect &rarr;</span>
      </div>
    </a>

    <a class="card"
       href="https://www.dundee.ac.uk/people/peter-cossar"
       target="_blank" rel="noopener noreferrer">
      <div class="card-content">
        <i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
        <h3>University of Dundee</h3>
        <p>Explore Dr Peter Cossar's academic profile, research interests and affiliations.</p>
        <span class="cta">View profile &rarr;</span>
      </div>
    </a>
  </div>
</div>

{% include section.html %}

## Funding and Acknowledgements

The Cossar Lab gratefully acknowledges funding from the **Royal Society** and the **Michael J. Fox Foundation for Parkinson's Research**, through the **LRRK2 Investigative Therapeutic Exchange (LITE)** initiative.

We also acknowledge the support of the **University of Dundee**, where our research is conducted within the Centre for Targeted Protein Degradation (CeTPD).

<div class="home-funding-logos">
  <a href="https://royalsociety.org/" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/images/RS-funder.jpg' | relative_url }}" alt="The Royal Society">
  </a>
  <a href="https://www.michaeljfox.org/" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/images/MJFF.png' | relative_url }}" alt="Michael J. Fox Foundation">
  </a>
  <a href="https://www.dundee.ac.uk/" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/images/cetpd.jpg' | relative_url }}" alt="Centre for Targeted Protein Degradation, University of Dundee">
  </a>
</div>
