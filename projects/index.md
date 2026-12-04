
---
title: Projects
nav:
  order: 2
  tooltip: Explore our research projects
---

<style>
.feature {
  gap: 45px;
  margin: 50px 0;
  align-items: center;
}

.feature .feature-image {
  width: 44%;
  aspect-ratio: 4 / 3;
  background: #f4f6fa;
  border-radius: 14px;
}

.feature .feature-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  padding: 15px;
  box-sizing: border-box;
}

.feature .feature-title {
  font-size: 1.5rem;
  font-weight: 700;
}

.feature .feature-text {
  text-align: left;
  line-height: 1.7;
}

.project-number {
  color: #38bdf8;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  text-align: center;
}

.project-subtitle {
  font-size: 1.15rem;
  font-style: italic;
  text-align: center;
  opacity: 0.85;
  margin-bottom: 30px;
}

@media (max-width: 800px) {
  .feature .feature-image {
    width: 100%;
    max-width: 600px;
  }
}
</style>

# {% include icon.html icon="fa-solid fa-flask" %} Research Projects

## Reprogramming Protein Interactions Through Chemistry

At the Cossar Lab, we develop innovative chemical strategies
to capture, stabilise and reprogramme protein interactions.

Our research brings together chemical biology, molecular glue
discovery, structural biophysics and induced proximity to
address fundamental challenges in drug discovery.

By shifting the focus from individual proteins to the
biomolecular complexes they form, we aim to expand the
chemically tractable proteome and establish new therapeutic
opportunities for human disease.

{% include section.html %}

<!-- PROJECT 01 -->

<div class="project-number">Research Theme 01</div>

## Capturing Disordered Protein Complexes

<div class="project-subtitle">
Transforming dynamic protein interactions into chemically tractable targets
</div>

{% capture project1 %}

Intrinsically disordered proteins (IDPs) and proteins containing
intrinsically disordered regions (IDRs) play fundamental roles
in cellular signalling, transcriptional regulation and protein
homeostasis.

Despite their importance in human disease, their dynamic nature
and lack of persistent binding pockets make them particularly
challenging targets for conventional drug discovery.

Our research seeks to overcome these limitations by shifting
the focus of small-molecule discovery from individual proteins
to the biomolecular complexes they form.

By exploiting composite binding interfaces that emerge upon
protein–protein association, we aim to discover molecular
glues that capture and stabilise specific conformational
and interaction states of disordered proteins.

{% endcapture %}

{% include feature.html
  image="images/projects/disordered-complexes.png"
  text=project1
%}

### Our Research Approach

We combine fragment-based drug discovery, reversible covalent
chemistry, quantitative biophysics and structural biology
to identify and characterise these molecules.

Through this approach, we seek to establish fundamental
principles governing the chemical recognition and stabilisation
of dynamic protein complexes and understand how their
stabilisation can be exploited to manipulate biological function.

### Key Research Objectives

- Discover molecular glues that capture and stabilise dynamic
  protein complexes.

- Explore composite binding interfaces as opportunities for
  small-molecule discovery.

- Establish the molecular and structural principles governing
  the stabilisation of disordered protein complexes.

- Understand how chemical stabilisation influences protein
  function and cellular signalling.

**Our ambition** is to expand the chemically tractable proteome
and establish new therapeutic opportunities for targeting
disordered proteins implicated in cancer and neurodegenerative
diseases.

{% include section.html %}

<!-- PROJECT 02 -->

<div class="project-number">Research Theme 02</div>

## 14-3-3/LRRK2 Molecular Glues

<div class="project-subtitle">
Exploiting endogenous regulatory mechanisms to modulate LRRK2 function
</div>

{% capture project2 %}

Leucine-rich repeat kinase 2 (LRRK2) is a genetically
validated therapeutic target in Parkinson's disease.

While considerable efforts have focused on inhibiting its
kinase activity, alternative approaches that exploit endogenous
mechanisms of LRRK2 regulation remain comparatively underexplored.

Our research investigates the therapeutic potential of
stabilising the interaction between LRRK2 and the 14-3-3
family of regulatory proteins.

These interactions are phosphorylation-dependent and contribute
to the regulation of LRRK2 localisation, conformation and
cellular function.

We are developing molecular glue stabilisers that enhance
the formation of the 14-3-3/LRRK2 complex, providing an
alternative approach to manipulating LRRK2 function.

{% endcapture %}

{% include feature.html
  image="images/projects/lrrk2-molecular-glues.png"
  flip=true
  text=project2
%}

### Our Research Approach

By integrating medicinal chemistry, quantitative biophysics,
structural biology and cellular pharmacology, we aim to
understand the molecular determinants of complex stabilisation
and establish how this translates into modulation of
LRRK2-dependent cellular signalling.

### Key Research Objectives

- Discover molecular glues that enhance the formation of
  14-3-3/LRRK2 complexes.

- Establish the molecular mechanisms underlying complex
  stabilisation.

- Develop structure–activity relationships to optimise
  molecular glue potency and cooperativity.

- Investigate the cellular consequences of 14-3-3/LRRK2
  stabilisation.

- Develop cell-active chemical probes to interrogate
  LRRK2 biology.

**Our ambition** is to establish molecular glue stabilisation
as an alternative therapeutic modality for targeting LRRK2
in Parkinson's disease.

### Research Funding and Partnerships

This research is supported by the **Michael J. Fox Foundation
for Parkinson's Research**, through the LRRK2 Investigative
Therapeutic Exchange (LITE) initiative.

<div style="display: flex; justify-content: center; margin: 30px 0;">
  <a href="https://www.michaeljfox.org/"
     target="_blank"
     rel="noopener noreferrer">
    <img
      src="{{ '/images/MJFF.png' | relative_url }}"
      alt="The Michael J. Fox Foundation for Parkinson's Research"
      style="max-width: 240px; width: 100%; background: white;
             padding: 15px; border-radius: 10px;"
    >
  </a>
</div>

{% include section.html %}

<!-- PROJECT 03 -->

<div class="project-number">Research Theme 03</div>

## Molecular Glue–PROTACs

<div class="project-subtitle">
Harnessing protein complex formation to reprogramme protein fate
</div>

{% capture project3 %}

Molecular glue stabilisers and proteolysis-targeting chimeras
(PROTACs) represent two powerful but distinct approaches
to chemically induced proximity.

Our research brings these modalities together to establish
new strategies for targeting challenging proteins and
manipulating their post-translational regulation.

We are developing molecular glue–PROTACs, heterobifunctional
molecules that simultaneously stabilise a protein–protein
interaction and recruit an E3 ubiquitin ligase.

Rather than requiring a conventional ligand for the protein
of interest, this approach exploits the composite binding
interface formed between interacting proteins, creating
opportunities to target proteins that have traditionally
been considered difficult to drug.

{% endcapture %}

{% include feature.html
  image="images/NatCom_2026.png"
  text=project3
%}

### Our Research Approach

As a proof of concept, we demonstrated that a 14-3-3-directed
molecular glue–PROTAC can induce ubiquitination of the
partially disordered estrogen receptor alpha (ERα),
establishing a strategy for targeting disordered proteins
through their interaction partners.

Building on this work, we seek to understand how protein
complex architecture, molecular glue cooperativity and
the spatial organisation of recruited enzymatic machinery
govern induced ubiquitination and degradation.

### Key Research Objectives

- Develop molecular glue–PROTAC architectures that exploit
  composite protein interfaces.

- Understand the relationship between protein complex
  stabilisation and induced ubiquitination.

- Establish the spatial and molecular determinants of
  productive E3 ubiquitin ligase recruitment.

- Explore opportunities to selectively modify individual
  components of biomolecular complexes.

- Expand induced-proximity approaches beyond conventional
  targeted protein degradation.

**Our ambition** is to move beyond targeted protein degradation
towards the chemical reprogramming of protein complexes,
exploiting induced proximity to direct enzymatic activities
towards selected components of biomolecular assemblies.

### Featured Publication

**Nature Communications | 2026**

*Induced ubiquitination of the partially disordered estrogen
receptor alpha via a 14-3-3 directed molecular glue-PROTAC.*

{% include button.html
  link="https://doi.org/10.1038/s41467-026-75333-w"
  text="Read Publication"
  icon="fa-solid fa-arrow-right"
  style="bare"
%}

{% include section.html %}

<!-- RESEARCH VISION -->

## From Protein Stabilisation to Functional Reprogramming

Our research is united by a central hypothesis: that
biomolecular complexes, rather than individual proteins,
represent a powerful unit of chemical intervention.

By developing molecules that capture dynamic protein
complexes, stabilise endogenous regulatory interactions
and recruit enzymatic machinery, we aim to establish
new principles for chemically controlling protein function.

Through this integrated approach, we seek to bridge
fundamental discoveries in chemical biology with the
development of innovative therapeutic modalities.

{% include button.html
  link="research"
  text="Explore Our Publications"
  icon="fa-solid fa-book-open"
  style="bare"
%}

{% include button.html
  link="team"
  text="Meet Our Research Team"
  icon="fa-solid fa-users"
  style="bare"
%}


