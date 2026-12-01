# Semiconductor Chokepoint Map

Interactive map of the semiconductor supply chain, from resource extraction to finished chip, seen from a U.S. vantage point.

**Try it:** https://paul-schubert.github.io/semiconductor-chokepoint-map/

## Views

- **Flow diagram:** CSET supply chain with country shares and chokepoint flags
- **Network web:** relationships between inputs, companies and raw materials
- **Vulnerability map:** chokepoint risk by dependence and replaceability
- **Ore to chip:** CSET's chain extended upstream through refining and extraction

Open a view directly by adding `#network` or `#ore` to the address.

A print version of the ore-to-chip figure and its sources is in [`figure/`](figure/).

## Data

CSET analysis of TechInsights data (2019–2025); USGS *Mineral Commodity Summaries 2026*; Congressional Research Service IF13171 (2026). See the Sources list in the Ore to chip view.

## How it's built

A single HTML file that draws the map with D3.js. All data is embedded in the page. Built with help from Claude.

## Found a problem?

Please [open an issue](../../issues) describing what you did and what looked wrong.
