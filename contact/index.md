---
title: Contact
seo_title: "Join the Cossar Lab | PhD & Postdoctoral Opportunities"
description: "Explore PhD, postdoctoral and student research opportunities in molecular glue discovery and chemical biology at the University of Dundee."
nav:
  order: 5
  tooltip: Opportunities, collaborations and contact
---


# {% include icon.html icon="fa-solid fa-flask" %} Join the Cossar Lab

We are always interested in hearing from enthusiastic and motivated
researchers who share our passion for chemical biology, molecular
glues, and innovative approaches to drug discovery.

Based at the Centre for Targeted Protein Degradation (CeTPD),
University of Dundee, our research brings together chemistry,
biophysics, molecular biology and structural biology to develop
new chemical approaches to manipulating protein function.

{% capture opportunities %}

We welcome enquiries from prospective:

- Postdoctoral researchers
- PhD students
- Master's students
- Undergraduate students
- Fellowship applicants

All advertised vacancies are shared on Dr Peter Cossar's
LinkedIn page. We encourage prospective applicants to follow
his profile to stay informed about new opportunities.

{% endcapture %}


{% capture applications %}

If you are interested in joining the Cossar Lab,
please get in touch with:

- Your curriculum vitae (CV)
- A brief description of your research interests and experience
- An explanation of what particularly excites you about our research

**Email subject lines**

- PhD enquiries: **Application PhD**
- Postdoctoral enquiries: **Application Postdoc**

If applying for a specific advertised position, please
include the relevant position title or reference number.

{% endcapture %}


{% capture col1 %}

{% include content-card.html
  title="Opportunities in Our Lab"
  icon="fa-solid fa-graduation-cap"
  text=opportunities
  link="https://www.linkedin.com/in/peter-cossar-a4317368/"
  button="Vacancies and Updates"
  button_icon="fa-brands fa-linkedin"
%}

{% endcapture %}


{% capture col2 %}

{% include content-card.html
  title="How to Apply"
  icon="fa-solid fa-file-lines"
  text=applications
  accent=true
  link="mailto:pcossar001@dundee.ac.uk"
  button="Contact Us"
  button_icon="fa-solid fa-envelope"
%}

{% endcapture %}


{% include cols.html col1=col1 col2=col2 %}


{% include section.html %}


## Collaborations and General Enquiries

We welcome enquiries from academic and industrial researchers
interested in exploring potential collaborations, as well as
patient advocacy groups and other organisations interested in
public engagement, science communication and outreach activities.


{% capture contact %}

**Dr Peter Cossar**

Principal Investigator

Centre for Targeted Protein Degradation

University of Dundee

[pcossar001@dundee.ac.uk](mailto:pcossar001@dundee.ac.uk)

{% endcapture %}


{% capture location %}

**Centre for Targeted Protein Degradation (CeTPD)**

School of Life Sciences

University of Dundee

Dundee, Scotland, United Kingdom

{% endcapture %}


{% capture col1 %}

{% include content-card.html
  title="Get in Touch"
  icon="fa-solid fa-envelope"
  text=contact
  link="https://www.dundee.ac.uk/people/peter-cossar"
  button="University Profile"
  button_icon="fa-solid fa-arrow-right"
%}

{% endcapture %}


{% capture col2 %}

{% include content-card.html
  title="Find Our Lab"
  icon="fa-solid fa-location-dot"
  text=location
  link="https://www.google.com/maps/search/?api=1&query=Centre+for+Targeted+Protein+Degradation+University+of+Dundee"
  button="Location and Directions"
  button_icon="fa-solid fa-map-location-dot"
%}

{% endcapture %}


{% include cols.html col1=col1 col2=col2 %}


{% include section.html %}


## Life in the Cossar Lab

Beyond our research, we value a collaborative, supportive
and engaging laboratory environment.


{% capture photo1 %}

{% include photo-card.html
  image="images/Summer gathering.jpg"
  title="Summer Gathering 2026"
  caption="The Cossar Lab coming together outside the laboratory."
%}

{% endcapture %}


{% capture photo2 %}

{% include photo-card.html
  image="images/Fishing cryrstals .jpg"
  title="Fishing Protein Crystals"
  caption="Chloe and Claudine fishing protein crystals for X-ray crystallography."
%}

{% endcapture %}


{% include cols.html col1=photo1 col2=photo2 %}


{% include button.html
  link="/in-the-lab/"
  text="Explore Life in the Lab"
  icon="fa-solid fa-arrow-right"
  style="bare"
%}
