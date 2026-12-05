# Black Hat SEO Terminal

A research archive on search and AI manipulation, presented as an interactive terminal. It documents how black hat SEO and AI-search manipulation tactics work, what the evidence does and doesn't support, how search engines detect them, and how to defend against them.

**Live demo:** https://jourdanrombough.github.io/blackhat-seo-terminal/
**Published on:** https://optimizationtheory.com/blackhat-terminal/

> This project is defensive and educational. It separates documented tactics from theory and leaks, cites sources, and focuses on detection and defense. It is not a how-to for manipulating search results.

## See it in action

<p align="center">
  <a href="https://optimizationtheory.com/blackhat-terminal/"><img src="assets/screenshots/boot-and-home.gif" alt="Black Hat SEO Terminal boot sequence and home page with the animated ASCII banner and live system feed" width="100%"></a>
  <br><sub><b>Boot sequence and home.</b> The CRT-style shell boots, then drops you into the archive with live status feeds.</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://optimizationtheory.com/blackhat-terminal/oracle.html"><img src="assets/screenshots/black-hat-oracle.gif" alt="Black Hat Oracle analyzing a domain and generating a simulated strategy report"></a>
      <br><sub><b>Black Hat Oracle.</b> Enter a domain and watch the simulated analysis build a strategy report.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://optimizationtheory.com/blackhat-terminal/link-juice-sim.html"><img src="assets/screenshots/link-juice-simulator.gif" alt="Link Juice Simulator showing PageRank flowing through a PBN and a SpamBrain sweep flagging nodes"></a>
      <br><sub><b>Link Juice Simulator.</b> PageRank flows through a PBN as particles, then a footprint sweep flags the network.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://optimizationtheory.com/blackhat-terminal/spintax-machine.html"><img src="assets/screenshots/spintax-machine.gif" alt="Spintax Machine exploding a sentence into spintax, spinning 50 versions and running duplicate detectors"></a>
      <br><sub><b>Spintax Machine.</b> Explode a sentence into spintax, pull the lever for 50 versions, then watch the detectors catch them.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://optimizationtheory.com/blackhat-terminal/"><img src="assets/screenshots/search-and-shell.gif" alt="Full-text archive search opened with the slash key, then the built-in shell running help and ls"></a>
      <br><sub><b>Search and shell.</b> Press <kbd>/</kbd> to grep the whole archive, or <kbd>:</kbd> to open the built-in shell.</sub>
    </td>
  </tr>
</table>

## What's inside

- **37 pages** covering PBNs, parasite SEO, expired domain abuse, scaled content abuse, SEO poisoning, CTR and NavBoost, prompt injection and AI/GEO manipulation, the Google API leak, restricted verticals, and detection and defense
- **Interactive tools:** a link juice simulator, a spintax machine and a research "oracle"
- **Case database, timeline, glossary and bibliography** with an evidence framework for every claim
- **Offline labs** (`/labs`): small Python and JSON studies you can run locally, including an offline defense lab, an archive search study and a schema provenance study

## Version history

The live site is always the newest build. Earlier versions are archived in [`/versions`](versions/) so you can see how the project evolved:

| Version | Date | What changed |
|---|---|---|
| **Current (v9.4+)** | Oct 2026 | Live build: research archive, interactive tools, offline labs |
| [v9.3 "Oracle"](versions/v9.3-oracle/) | Sep 2026 | Introduced the Oracle research tool. |
| [v9.2 "Restricted Verticals"](versions/v9.2-restricted-verticals/) | Sep 2026 | Added the restricted verticals chapters (pharma, adult, alcohol/DTC). |
| [v9.1](versions/v9.1/) | Sep 2026 | Multi-page research archive release. |
| [2025 Original](versions/2025-original/) | Nov 2025 | The original single-page knowledge base. |

Browse them all at https://jourdanrombough.github.io/blackhat-seo-terminal/versions/

## Built with

Static HTML, CSS and vanilla JavaScript with a client-side search index. No frameworks and no build step. Open `index.html` to browse locally.

## Author

Built by **Jourdan Rombough**, SEO and AI search strategist at [Optimization Theory](https://optimizationtheory.com).
[LinkedIn](https://www.linkedin.com/in/jourdanrombough) · [optimizationtheory.com](https://optimizationtheory.com)

© Jourdan Rombough / Optimization Theory. All rights reserved.
