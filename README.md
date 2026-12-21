# Why do some houses need more heating than others?

An interactive, scrolling 3D story that explains — in plain language — what our Quantitative Analysis course project found about the **UCI Energy Efficiency** dataset: 768 simulated houses, and how their design choices relate to the heating they need.

**Live page:** `https://<your-username>.github.io/<repository-name>/` (after GitHub Pages is switched on)

## What it shows

As you scroll, the 3D houses change to match the text:

1. Every house is built from the same 18 blocks of 3.5 m
2. Only eight design choices change
3. The heating score (heating load) and its two groups
4. Finding 1 – tall houses need much more heating
5. Finding 2 – the shape explains almost everything (~95%)
6. Finding 3 – more windows, more heating
7. Which side the windows are on hardly matters
8. Which way the house points makes no real difference
9. How well a regression formula predicts heating (R² = 0.924)
10. Where the formula slips, and why shape matters most

Each step has a "For the report" note with the statistical details (coefficients, p-values, ANOVA).

## How it is built

- A single `index.html` file: HTML, CSS and JavaScript, with the 768 data rows embedded
- 3D with [three.js](https://threejs.org/) r128, loaded from cdnjs
- Charts are drawn in SVG from the same data

No build step: open `index.html` in a browser, or serve the folder with any static host.

## Data and credits

- Data: Tsanas, A. & Xifara, A. (2012). *Energy Efficiency* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51307 — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Introductory paper: Tsanas, A. & Xifara, A. (2012). Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools. *Energy and Buildings, 49*, 560–567.
- The 12 house layouts are reconstructions: each uses 18 cubes of 3.5 m and matches the dataset's wall area, roof area, surface area, relative compactness and height exactly, but the original drawings are not published.
- Statistical analysis: ordinary least squares regression (Model A) and analysis of variance, from our course project report.
