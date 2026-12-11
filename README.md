# Heavy Hugs

An editorial gift guide comparing the best weighted stuffed animals for kids, teens, and adults across price, weight, and care. **[View the live guide](https://ndabney562.github.io/cozy-weighted-guide/)**.

![Static HTML](https://img.shields.io/badge/Stack-Static%20HTML-0D9488?style=flat-square&labelColor=0F172A)
![Hosting](https://img.shields.io/badge/Hosting-GitHub%20Pages-0D9488?style=flat-square&labelColor=0F172A)
![Build](https://img.shields.io/badge/Build-Zero%20Dependencies-0D9488?style=flat-square&labelColor=0F172A)

<img src="img/hero-sleep.jpg" width="420" alt="Weighted plush gift guide hero">

## Overview

A single-page static site (`index.html`) with no build step, hosted on GitHub Pages. It compares weighted plush options across budgets — including microwavable lavender plush and kid-friendly picks — with side-by-side price, weight, and washing details.

## Repository structure

- `index.html` — self-contained static guide page.
- `img/` — editorial photography (`hero-sleep.jpg`, `big-bear.jpg`, `small-bear.jpg`, `sofa-bear.jpg`, `knit-blanket.jpg`, `mug-blanket.jpg`).
- `pins/` — Pinterest pin templates and generation script (`pins/make_pins.py`, `pins/template.html`).
- `sitemap.xml` — search indexing sitemap.

## Local preview

Open `index.html` directly in any browser or serve the directory locally:

```sh
python3 -m http.server 8080
```
