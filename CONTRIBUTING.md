# Contributing

```mermaid
flowchart LR
  F["Fork and branch"] --> C["git commit -s"]
  C --> P["Pull request to main"]
  P --> K{"ci / ci-ok and DCO"}
  K -- red --> C
  K -- green --> R["A maintainer reads the whole diff"]
  R --> M["Squash merge"]
  M --> W["Live site builds from Colorado-Startups/website"]
```

Neuron Basin (formerly Genome Basin) is open to everyone. Corrections, primary sources, organizations, tooling fixes, and good questions all count. You do not need to be an engineer to help.

## Ways to help

[SUPPORT.md](SUPPORT.md) lists where each question, issue form, and security concern goes. A change ready for review arrives as a pull request against `main`.

Feature mini-plans live on [Board #24 ("Neuron Basin")](https://github.com/orgs/Colorado-Startups/projects/24). Bounded bugs and quick fixes go to [GitHub Issues](https://github.com/Colorado-Startups/neuron-basin/issues). For the flagship open-source neurotech project, see [Colorado-Startups/neural-halo](https://github.com/Colorado-Startups/neural-halo).

## Making a pull request

1. Fork `Colorado-Startups/neuron-basin` and clone your fork.
2. Create a branch, make your change, and commit with a DCO sign-off: `git commit -s`.
3. Push to your fork and open a pull request against `main`. Fill in the pull request template.
4. Check `ci / ci-ok` and `DCO`, and fix anything red.

### Sources and read dates

| Rule | Why |
| --- | --- |
| Every factual claim cites a public `https` URL with its publisher | Keep Fitzsimons, CU Anschutz, and regional facts verifiable |
| Record the ISO date (`YYYY-MM-DD`) you read the source | Make stale data easy to spot and refresh |
| Keep any direct quote to 15 words or fewer | Summarizing in plain language keeps data clear and clean |
| Zero em dashes and zero en dashes in prose or config | Enforced by `.github/workflows/ci.yml` |

## Who decides

Paul (`@paul-co-startups`), founder of Colorado Startups, sets the product and the vision. Maintainers review and merge. A pull request merges when `ci / ci-ok` and `DCO` pass and an independent reviewer checks the diff. Disagreement goes to [Discussions](https://github.com/Colorado-Startups/neuron-basin/discussions).
