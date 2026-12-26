# Soil Texture Studio

An interactive, browser-based educational tool for exploring the USDA soil texture triangle and comparing soil samples based on their percentages of sand, silt, and clay. Designed for physical geography, soil science, and related classroom and laboratory activities.

## Features

- Interactive USDA soil texture triangle with all 12 textural classes.
- Enter any two particle-size percentages to calculate the third automatically and classify the soil.
- Plot multiple samples with editable sample IDs and customizable colors.
- Hover over or select a plotted sample to trace its percentages; toggle edge-number gridlines for demonstrations.
- Import and export CSV files, retaining sample IDs, colors, and the automatically calculated field. A downloadable example CSV is included.
- Export a high-resolution PNG of the triangle with the current samples and visible guides.
- Browser-tab session persistence, responsive layout, keyboard-accessible chart controls, and built-in help and references.

## Using the studio

1. Add a sample and enter any two percentages of sand, silt, and clay. The third is calculated so the total is 100%.
2. Explore the plotted point and its soil texture classification. Add more samples to compare them.
3. Choose **Export CSV** to save the sample data or **Export PNG** to save the visualization. CSV files can be imported in future sessions.

## Hosting and development

The application uses plain HTML, CSS, JavaScript, and SVG. No installation, build process, API keys, or backend is required. The Atkinson Hyperlegible Next typeface is served by Google Fonts; a fallback font is used if the service is unavailable. Sample data is processed locally in the browser.

To serve the site locally, run `python -m http.server 8000` in the repository root and open `http://localhost:8000`.

To publish on GitHub Pages, open the repository's **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/(root)** and save. The expected site address is <https://cmkrause.github.io/soil-texture-studio/>.

## Sources and credits

- [USDA NRCS Soil Texture Calculator](https://www.nrcs.usda.gov/resources/education-and-teaching-materials/soil-texture-calculator) — classification reference and inspiration for this independent teaching tool.
- [University of Maryland Extension: Soil Basics](https://extension.umd.edu/resource/soil-basics) and [UC Agriculture and Natural Resources: Soil Water Holding Characteristics](https://ucanr.edu/site/center-landscape-urban-horticulture/soil-water-holding-characteristics) — educational background.
- [ColorBrewer Set1](https://colorbrewer2.org/#type=qualitative&scheme=Set1&n=9) — default sample colors.
- [Atkinson Hyperlegible Next](https://fonts.google.com/specimen/Atkinson+Hyperlegible+Next) — typeface.
