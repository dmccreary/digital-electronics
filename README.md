# Digital Electronics

[![MkDocs](https://img.shields.io/badge/Made%20with-MkDocs-526CFE?logo=materialformkdocs)](https://www.mkdocs.org/)
[![Material for MkDocs](https://img.shields.io/badge/Material%20for%20MkDocs-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![GitHub Pages](https://img.shields.io/badge/View%20on-GitHub%20Pages-blue?logo=github)](https://dmccreary.github.io/digital-electronics)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://claude.ai/code)
[![Claude Skills](https://img.shields.io/badge/Uses-Claude%20Skills-DA7857?logo=anthropic)](https://github.com/dmccreary/ibook-skills)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## View the Live Site

Visit the interactive textbook at: [https://dmccreary.github.io/digital-electronics](https://dmccreary.github.io/digital-electronics)

## Overview

Website content for a college course in digital electronics with MicroSims. All content licensed Creative Commons ShareAlike Attribution Noncommercial

This is an interactive, AI-assisted intelligent textbook built with MkDocs and the Material theme. It also builds with [Zensical](https://zensical.org), the Rust-based successor to MkDocs from the same team. It is organized around a learning graph of **300 concepts** with explicit prerequisite dependencies, so that no chapter relies on a concept that has not yet been introduced. Content is organized into **15 chapters** and uses Bloom's Taxonomy (2001 revision) to target learning outcomes. The book includes **8 interactive MicroSims**, a glossary of 297 terms, 71 FAQ entries, and 150 quiz questions.

## Site Status and Metrics

| Metric | Count |
|--------|-------|
| Concepts in Learning Graph | 300 |
| Chapters | 15 |
| MicroSims | 8 |
| Glossary Terms | 297 |
| FAQ Questions | 71 |
| Quiz Questions | 150 |
| Diagrams | 138 |
| Equations | 775 |
| Total Words | 142,893 |
| Links | 202 |
| Equivalent Pages | 610 |

**Development Stage:** Not specified

Metrics are generated from `docs/learning-graph/book-metrics.json`.

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/dmccreary/digital-electronics.git
cd digital-electronics
```

### Install Dependencies

```bash
pip install mkdocs mkdocs-material   # the established builder
pip install zensical                 # the new one
```

### Build and Serve Locally

```bash
mkdocs build
zensical build -s

mkdocs serve
zensical serve
```

Open your browser to `http://localhost:8000`.

### Deploy to GitHub Pages

Every push to `main` builds and deploys automatically via
[`.github/workflows/docs.yml`](.github/workflows/docs.yml) (GitHub Actions →
GitHub Pages). There is no manual deploy step.

## Repository Structure

```
digital-electronics/
├── docs/                          # MkDocs documentation source
│   ├── chapters/                  # Chapter content (index.md per chapter)
│   ├── sims/                      # Interactive MicroSims (main.html, script.js, index.md)
│   ├── learning-graph/            # Learning graph CSV/JSON and quality reports
│   │   ├── learning-graph.csv     # Concept dependencies
│   │   ├── learning-graph.json    # vis-network format
│   │   └── book-metrics.json      # Canonical book metrics
│   ├── glossary.md                # ISO 11179-style definitions
│   └── faq.md                     # Frequently asked questions
├── mkdocs.yml                     # MkDocs configuration
└── README.md                      # This file
```

## Reporting Issues

Found a bug, typo, or have a suggestion? Please report it at [GitHub Issues](https://github.com/dmccreary/digital-electronics/issues).

Include a description of the problem, steps to reproduce, expected vs. actual behavior, and browser details for MicroSim problems.

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

- **Attribution** — Give appropriate credit with a link to the original
- **NonCommercial** — No commercial use without permission
- **ShareAlike** — Distribute contributions under the same license

## Acknowledgements

- **[MkDocs](https://www.mkdocs.org/)** and **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)** - Static site generator and theme
- **[Zensical](https://zensical.org)** — the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[vis-network](https://visjs.org/)** - Learning graph visualization
- **[Claude AI](https://claude.ai)** by Anthropic - AI-assisted content generation
- **[GitHub Pages](https://pages.github.com/)** - Free hosting

## Contact

**Dan McCreary**

- LinkedIn: [linkedin.com/in/danmccreary](https://www.linkedin.com/in/danmccreary/)
- GitHub: [@dmccreary](https://github.com/dmccreary)

Questions or suggestions? Connect on LinkedIn or open an issue on [GitHub](https://github.com/dmccreary/digital-electronics/issues).


## Additional Notes

The previous README for this repository is preserved below.

# Digital Electronics Course

The website is here:

[https://dmccreary.github.io/digital-electronics/](https://dmccreary.github.io/digital-electronics/)

This GitHub repository contains content and MicroSim for an undergraduate course in digital electronics.  Our goal is to provide resources for teaching some of the most difficult concepts in an introduction to digital electronics course by using generative AI to create lesson plans and simulations.

Please let me know if you have any comments or suggestions for improvements.

Dan McCreary [LinkedIn](https://www.linkedin.com/in/danmccreary/)
