<p align="center">
  <strong>EVRP-ND-BSS</strong><br />
  Benchmark instances for electric vehicle routing with battery swapping stations.
</p>

<p align="center">
  <img alt="Text instances" src="https://img.shields.io/badge/format-text-2f6f4e" />
  <img alt="Instances 60" src="https://img.shields.io/badge/instances-60-444444" />
</p>

<p align="center">
  <code>EVRP</code> | <code>Battery Swapping</code> | <code>Routing</code> | <code>Benchmark Instances</code>
</p>

---

`EVRP-ND-BSS` stores benchmark instances for an electric vehicle routing setting with battery swapping stations. The files describe depots, customers, station nodes, available batteries, coordinates, and a consumption-rate parameter.

The repository is data-only. It does not include a solver, parser, model implementation, or automated validation script.

## Product Surface

| Area | Contract |
| --- | --- |
| Runtime | None; static benchmark files |
| Data format | Plain-text node tables with parameter lines |
| Data path | External solver or parser reads `.txt` files directly |
| Storage | Git-tracked text instances |
| Documentation | This README |
| Distribution | GitHub repository |

## Runtime Shape

```mermaid
flowchart LR
  researcher["Researcher"] --> repo["EVRP-ND-BSS"]:::primary
  repo --> instances["60 text instances"]
  instances --> solver["EVRP or battery-swapping solver"]

  classDef primary fill:#2f6f4e,stroke:#173927,color:#ffffff,stroke-width:2px
```

## Responsibilities

- Store EVRP benchmark instances in a stable flat-file layout.
- Preserve node identifiers, node types, coordinates, and station battery counts.
- Preserve the consumption-rate parameter included in each instance.
- Keep algorithmic interpretation and solver behavior outside the repository.

## How It Is Built

| File | Role |
| --- | --- |
| `*_mt_*.txt` | Benchmark instances named by index, base distribution, customer count, and battery count. |
| `README.md` | Data contract and repository documentation. |

## Platform and Service Dependencies

<table>
  <tr>
    <th>Service / Object</th>
    <th>Provider</th>
    <th>Usage</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td><code>*_mt_*.txt</code></td>
    <td>Repository files</td>
    <td>Consumed by external optimization experiments.</td>
    <td>Provides reproducible electric vehicle routing inputs with battery swapping data.</td>
  </tr>
</table>

## File Structure

Each instance begins with a node table:

| Column | Meaning |
| --- | --- |
| `StringID` | Node identifier. |
| `Type` | Node type, such as depot, station, or customer. |
| `Batteries` | Number of batteries available at the node, when applicable. |
| `x`, `y` | Node coordinates. |

The table is followed by a consumption-rate parameter line.

## Verification

No automated tests are defined. Recommended manual verification is to parse a representative instance and confirm all expected node and parameter sections are present.

## Secret Handling

The repository contains benchmark data only and should not store credentials or private operational datasets.
