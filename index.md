---
---
# Cossar Lab Website
Chemical Biology and Induced Proximity

At the Cossar Lab, we develop innovative chemical strategies to control protein function and unlock new opportunities for drug discovery. By combining chemical biology, molecular glue discovery, and structural biophysics, we aim to reprogramme protein interactions, tackle challenging therapeutic targets, and develop new approaches to treating human disease.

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

### CeTPD Journal Club

Explore the latest research discussed at the CeTPD Journal Club.

{% include button.html
  link="https://sites.dundee.ac.uk/alessio-ciulli/publications/journal-club/"
  text="CeTPD Journal Club"
  icon="fa-solid fa-arrow-up-right-from-square"
  style="bare"
%}

# site social media and other links
- [LinkedIn](https://www.linkedin.com/in/peter-cossar-a4317368/)
- [University of Dundee Profile](https://www.dundee.ac.uk/people/peter-cossar)

{% include section.html %}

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
