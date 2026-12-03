---
title: Team
nav:
  order: 3
  tooltip: Meet our team
---

# {% include icon.html icon="fa-solid fa-users" %} Our Team

Meet the researchers and students working in the Cossar Lab at the University of Dundee.

{% include section.html %}

## Principal Investigator

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}

## Lab Members

{% include list.html data="members" component="portrait" filter="role != 'principal-investigator'" %}

