<p align="center"><img src="images/hero.svg" alt="envora" width="720"></p>

# envora: samples

<p align="center"><b>The envora samples lane: 3 of 3 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-3_of_3-845EF7" alt="bundles: 3 of 3"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_3-845EF7" alt="measured: 0 of 3"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/grandfathered--advisory-3-845EF7" alt="grandfathered-advisory: 3"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

The public sample of this corpus: at most 3 Harbor task bundles, anchors first, then in seal order.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 3 of 3 |
| Sealed | 0 of 3 |
| Registrations | adopted (3) |
| Audit verdicts | none (3) |
| Harbor schema | 1.4 (3) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 366c001e-3d60-58ba-a985-96418f6e2289 | not yet measured | - | - | - | - |
| 954943fb-3f55-54c4-8f36-1d72defcce86 | not yet measured | - | - | - | - |
| 96a0c708-442c-57ca-a015-73a1b357c119 | not yet measured | - | - | - | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
xychart-beta
    x-axis ["crossrepo", "go", "read-across-edit-one", "source-level", "kvproto", "bubbletea", "pingcap", "tikv", "ultraviolet"]
    y-axis 0 --> 3
    bar [3, 3, 3, 3, 2, 1, 1, 1, 1]
```

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 366c001e-3d60-58ba-a985-96418f6e2289 | none | absent | none |
| 954943fb-3f55-54c4-8f36-1d72defcce86 | none | absent | none |
| 96a0c708-442c-57ca-a015-73a1b357c119 | none | absent | none |

| Keyword | Bundles |
| --- | --- |
| crossrepo | 3 |
| go | 3 |
| read-across-edit-one | 3 |
| source-level | 3 |
| kvproto | 2 |
| bubbletea | 1 |
| pingcap | 1 |
| tikv | 1 |
| ultraviolet | 1 |

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`366c001e-3d60-58ba-a985-96418f6e2289`](366c001e-3d60-58ba-a985-96418f6e2289/) | `ethara/envora-tidb-session-variable` | crossrepo, go, kvproto, pingcap, read-across-edit-one, source-level | adopted | unsealed |
| [`954943fb-3f55-54c4-8f36-1d72defcce86`](954943fb-3f55-54c4-8f36-1d72defcce86/) | `ethara/envora-pd-keyspace-error` | crossrepo, go, kvproto, read-across-edit-one, source-level, tikv | adopted | unsealed |
| [`96a0c708-442c-57ca-a015-73a1b357c119`](96a0c708-442c-57ca-a015-73a1b357c119/) | `ethara/envora-bubbletea-synchronized-output` | bubbletea, crossrepo, go, read-across-edit-one, source-level, ultraviolet | adopted | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |
| `trajectories/` | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
    bundle --> n5["trajectories/"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
