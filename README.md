# Neuron Basin

*Formerly **Genome Basin** (`Colorado-Startups/genome-basin` redirects here). `genomebasin.co` and `data/*.json` `"region": "genome-basin"` remain active until the coordinated Brand/Website cutover PR lands.*

<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/genome-basin-512.png" alt="Neuron Basin crest (transitioning from Genome Basin)" width="72">

The [Colorado Startups](https://coloradostartups.org) region spanning Fitzsimons Innovation Community and CU Anschutz in central Aurora west toward Denver. Core cities are **Aurora**, **Glendale**, and **Cherry Hills Village**, with **Sheridan** and **Commerce City** nearby.

[![Map of Neuron Basin](https://coloradostartups.org/maps/genome-basin.svg)](https://coloradostartups.org/regions/genome-basin/)

## Flagship open-source community project: Neural Halo

- **Repository:** [Colorado-Startups/neural-halo](https://github.com/Colorado-Startups/neural-halo) (strictly non-invasive optical and quantum brain-body interface across Halo Band, Halo Crown, and Halo Rig + Open Neural Simulator)
- **Project Board:** [Board #68 ("Neural Halo")](https://github.com/orgs/Colorado-Startups/projects/68) (14 session-sized mini-plans)
- **Discussions:** [#7 Welcome](https://github.com/Colorado-Startups/neural-halo/discussions/7) | [#8 Form Factors](https://github.com/Colorado-Startups/neural-halo/discussions/8) | [#9 Research Watch](https://github.com/Colorado-Startups/neural-halo/discussions/9) | [#10 Showcase](https://github.com/Colorado-Startups/neural-halo/discussions/10)
- **Issues:** [Issues #11 to #14](https://github.com/Colorado-Startups/neural-halo/issues) (bounded bugs, fact checks, and quick fixes)

## Overview

| Metric | Value |
| --- | --- |
| Active site (transition) | [genomebasin.co](https://genomebasin.co) (`biosciencebasin.co` 301-redirects here; `neuronbasin.co` planned in Brand/Website cutover) |
| Site runtime | Built from [Colorado-Startups/website](https://github.com/Colorado-Startups/website/tree/main/sites/genome-basin) (`@cs/region`) |
| MCP endpoint | [`genomebasin.co/mcp`](https://genomebasin.co/mcp) |
| Brand & Hero Agents | Pinned to [`Colorado-Startups/brand@v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0) (Decision 147). Colorado Startups keepers and Colympus teammates are Hero Agents powered by AI and run by Colorado Startups, with human review. |
| Project board | [Board #24 ("Neuron Basin")](https://github.com/orgs/Colorado-Startups/projects/24) |
| Discussions | [#22 Welcome](https://github.com/Colorado-Startups/neuron-basin/discussions/22) | [#23 Roadmap](https://github.com/Colorado-Startups/neuron-basin/discussions/23) | [#24 Q&A](https://github.com/Colorado-Startups/neuron-basin/discussions/24) |
| Wiki | [wiki/Home.md](wiki/Home.md) (manual mirror via `.github/workflows/wiki.yml` until 1-click GitHub Wiki Home page creation) |
| Region directory | [coloradostartups.org/regions/genome-basin/](https://coloradostartups.org/regions/genome-basin/) |
| Footprint | 95 sq mi / 1x Silicon Valley |
| Core cities | Aurora, Glendale, Cherry Hills Village (nearby: Sheridan, Commerce City) |
| Anchor corridor | Fitzsimons Innovation Community / CU Anschutz west toward central Denver |
| License | [CC0-1.0](LICENSE) |

## Data and publishing flow

```mermaid
flowchart LR
  Repo["Colorado-Startups/neuron-basin<br/>Doctrine, wiki/ &amp; data/"] --> Web["Colorado-Startups/website<br/>region/ + sites/genome-basin/"]
  Hubs["6 Data Hubs + D1"] --> Web
  Web --> Site["genomebasin.co + /mcp"]
  Repo --> Halo["Colorado-Startups/neural-halo<br/>Flagship Open-Source Project"]
```

## Contributing and governance

| File | Purpose |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Branching, `git commit -s` sign-off, source rules, and PR review |
| [SUPPORT.md](SUPPORT.md) | Where to send questions, ideas, corrections, and site bugs |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting and repository security posture |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 3.0 community standards |
| [AGENTS.md](AGENTS.md) | Instructions for coding agents working in this repository |

## License

Everything written by Colorado Startups in this repository is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). `CODE_OF_CONDUCT.md` is adapted from [Contributor Covenant 3.0](https://www.contributor-covenant.org/version/3/0/) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
