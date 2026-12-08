
---
title: About the Lab
nav:
  order: 5
  tooltip: Join the Cossar Lab, collaborations and contact
---

<style>
/* =========================================
   COSSAR LAB — JOIN & CONTACT PAGE
   Compatible with light and dark themes
   ========================================= */

.contact-page {
  max-width: 1100px;
  margin: 0 auto;
}

/* Page introduction */
.contact-intro {
  margin: 0 0 38px;
}

.contact-eyebrow {
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 12px;
}

.contact-page h1 {
  font-size: clamp(2rem, 4vw, 3rem);
  line-height: 1.2;
  margin: 0 0 18px;
}

.contact-lead {
  font-size: 1.1rem;
  line-height: 1.8;
  max-width: 850px;
  color: var(--text);
}

/* Main recruitment area */
.contact-recruitment {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 24px;
  margin: 30px 0 45px;
}

.contact-card {
  padding: 30px;
  border: 1px solid var(--light-gray);
  border-radius: 14px;
  background: var(--background-alt);
}

.contact-card h2 {
  font-size: 1.5rem;
  margin: 0 0 18px;
}

.contact-card p {
  line-height: 1.75;
}

.contact-card ul {
  padding-left: 22px;
  margin: 15px 0 20px;
}

.contact-card li {
  margin-bottom: 12px;
  line-height: 1.6;
}

/* Application information */
.contact-application {
  border-left: 4px solid var(--primary);
}

.contact-note {
  padding: 16px 18px;
  border-radius: 8px;
  background: var(--overlay);
  margin: 22px 0;
  line-height: 1.7;
}

.contact-note strong {
  color: var(--primary);
}

/* Action buttons */
.contact-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 22px;
}

.contact-action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 11px 18px;
  border-radius: 8px;
  background: var(--primary);
  color: var(--background) !important;
  text-decoration: none !important;
  font-weight: 600;
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.contact-action:hover {
  opacity: 0.85;
  transform: translateY(-2px);
}

.contact-action.secondary {
  background: transparent;
  color: var(--primary) !important;
  border: 1px solid var(--primary);
}

/* Section headings */
.contact-section-heading {
  margin: 55px 0 24px;
}

.contact-section-heading h2 {
  font-size: 1.8rem;
  margin: 0 0 10px;
}

.contact-section-heading p {
  max-width: 850px;
  line-height: 1.75;
}

/* General contact cards */
.contact-details {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  margin-bottom: 45px;
}

.contact-detail-card {
  padding: 26px;
  border: 1px solid var(--light-gray);
  border-radius: 12px;
  background: var(--background-alt);
}

.contact-detail-card h3 {
  margin: 0 0 15px;
}

.contact-detail-card p {
  line-height: 1.7;
  margin-bottom: 15px;
}

/* Photograph gallery */
.contact-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  margin: 25px 0 20px;
}

.contact-photo {
  margin: 0;
  border: 1px solid var(--light-gray);
  border-radius: 12px;
  overflow: hidden;
  background: var(--background-alt);
}

.contact-photo-image {
  height: 340px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--background-alt);
}

.contact-photo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.contact-photo figcaption {
  padding: 18px 20px;
  text-align: left;
  line-height: 1.6;
}

.contact-photo figcaption strong {
  display: block;
  font-size: 1.05rem;
  margin-bottom: 5px;
}

.contact-photo figcaption span {
  color: var(--dark-gray);
  font-size: 0.95rem;
}

/* Mobile */
@media (max-width: 800px) {
  .contact-recruitment,
  .contact-details,
  .contact-gallery {
    grid-template-columns: 1fr;
  }

  .contact-card {
    padding: 23px;
  }

  .contact-photo-image {
    height: 300px;
  }
}

@media (max-width: 480px) {
  .contact-action {
    width: 100%;
  }

  .contact-photo-image {
    height: 260px;
  }

  .contact-page h1 {
    font-size: 2rem;
  }
}
</style>

<div class="contact-page">

  <!-- PAGE INTRODUCTION -->

  <div class="contact-intro">

    <div class="contact-eyebrow">
      Opportunities & Collaborations
    </div>

    <h1>Join the Cossar Lab</h1>

    <p class="contact-lead">
      We are always interested in hearing from enthusiastic
      and motivated researchers who share our passion for
      chemical biology, molecular glues, and innovative
      approaches to drug discovery.
    </p>

    <p>
      Based at the Centre for Targeted Protein Degradation
      (CeTPD), University of Dundee, our multidisciplinary
      research brings together chemistry, biophysics,
      molecular biology and structural biology to develop
      new approaches to manipulating protein function.
    </p>

  </div>


  <!-- RECRUITMENT -->

  <div class="contact-recruitment">

    <div class="contact-card">

      <h2>Opportunities in Our Lab</h2>

      <p>
        We welcome enquiries from prospective PhD students,
        postdoctoral researchers, undergraduate students,
        and master's students interested in joining our team.
      </p>

      <p>
        We are particularly interested in researchers with
        backgrounds in chemical biology, synthetic and
        medicinal chemistry, molecular biophysics,
        structural biology, and protein science.
      </p>

      <p>
        Whether you are interested in an advertised position,
        a fellowship application, or exploring opportunities
        to join our research group, we encourage you to
        get in touch.
      </p>

      <div class="contact-actions">

        <a class="contact-action"
           href="https://www.linkedin.com/in/peter-cossar-a4317368/"
           target="_blank"
           rel="noopener noreferrer">
          {% include icon.html icon="fa-brands fa-linkedin" %}
          Vacancies & Updates
        </a>

      </div>

    </div>


    <div class="contact-card contact-application">

      <h2>How to Apply</h2>

      <p>
        If you are interested in joining the Cossar Lab,
        please email the following:
      </p>

      <ul>
        <li>
          <strong>Curriculum Vitae</strong><br>
          An up-to-date CV outlining your education,
          research experience and relevant skills.
        </li>

        <li>
          <strong>Research Interests</strong><br>
          A brief description of your scientific
          interests and previous research experience.
        </li>

        <li>
          <strong>Motivation</strong><br>
          An explanation of what particularly excites
          you about our research and why you would
          like to join our team.
        </li>
      </ul>

      <div class="contact-note">
        <strong>Email subject lines</strong>

        <p>
          For PhD enquiries, please use
          <strong>Application PhD</strong>.
        </p>

        <p>
          For postdoctoral enquiries, please use
          <strong>Application Postdoc</strong>.
        </p>

        <p>
          If applying for an advertised vacancy,
          please include the relevant position
          title or reference number.
        </p>
      </div>

      <div class="contact-actions">

        <a class="contact-action"
           href="mailto:pcossar001@dundee.ac.uk">
          {% include icon.html icon="fa-solid fa-envelope" %}
          Contact Us
        </a>

      </div>

    </div>

  </div>


  <!-- GENERAL ENQUIRIES -->

  <div class="contact-section-heading">

    <h2>Collaborations & General Enquiries</h2>

    <p>
      We welcome enquiries from academic and industrial
      researchers interested in exploring potential
      collaborations. We are equally interested in
      connecting with patient advocacy groups and
      organisations involved in public engagement,
      science communication and outreach activities.
    </p>

  </div>


  <div class="contact-details">

    <div class="contact-detail-card">

      <h3>
        {% include icon.html icon="fa-solid fa-envelope" %}
        Get in Touch
      </h3>

      <p>
        <strong>Dr Peter Cossar</strong><br>
        Principal Investigator<br>
        Centre for Targeted Protein Degradation<br>
        University of Dundee
      </p>

      <p>
        Email:
        <a href="mailto:pcossar001@dundee.ac.uk">
          pcossar001@dundee.ac.uk
        </a>
      </p>

      <div class="contact-actions">

        <a class="contact-action"
           href="mailto:pcossar001@dundee.ac.uk">
          Send Email
        </a>

        <a class="contact-action secondary"
           href="https://www.dundee.ac.uk/people/peter-cossar"
           target="_blank"
           rel="noopener noreferrer">
          University Profile
        </a>

      </div>

    </div>


    <div class="contact-detail-card">

      <h3>
        {% include icon.html icon="fa-solid fa-location-dot" %}
        Find Our Lab
      </h3>

      <p>
        <strong>Centre for Targeted Protein Degradation</strong><br>
        1 James Lindsay Place<br>
        Dundee, DD1 5JJ<br>
        Scotland, United Kingdom
      </p>

      <p>
        The Cossar Lab is based within the
        University of Dundee's Centre for
        Targeted Protein Degradation.
      </p>

      <div class="contact-actions">

        <a class="contact-action secondary"
           href="https://www.dundee.ac.uk/cetpd/contact"
           target="_blank"
           rel="noopener noreferrer">
          {% include icon.html icon="fa-solid fa-map-location-dot" %}
          Location & Directions
        </a>

      </div>

    </div>

  </div>


  <!-- LAB PHOTO GALLERY -->

  <div class="contact-section-heading">

    <h2>Life in the Cossar Lab</h2>

    <p>
      Beyond our research, we value a collaborative,
      supportive and engaging laboratory environment.
      Take a glimpse into life in the Cossar Lab.
    </p>

  </div>


  <div class="contact-gallery">

    <figure class="contact-photo">

      <div class="contact-photo-image">

        <img
          src="{{ 'images/Summer gathering.jpg' | relative_url | uri_escape }}"
          alt="Cossar Lab summer gathering in 2026"
          loading="lazy"
        >

      </div>

      <figcaption>

        <strong>Summer Gathering 2026</strong>

        <span>
          The Cossar Lab coming together outside
          the laboratory.
        </span>

      </figcaption>

    </figure>


    <figure class="contact-photo">

      <div class="contact-photo-image">

        <img
          src="{{ 'images/Fishing cryrstals .jpg' | relative_url | uri_escape }}"
          alt="Chloe and Claudine fishing protein crystals for X-ray crystallography"
          loading="lazy"
        >

      </div>

      <figcaption>

        <strong>Fishing Protein Crystals</strong>

        <span>
          Chloe and Claudine fishing protein
          crystals for X-ray crystallography.
        </span>

      </figcaption>

    </figure>

  </div>

</div>
