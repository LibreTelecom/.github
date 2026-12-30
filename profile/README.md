<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="LibreTelecom — Developing Cellular Network Infrastructure" src="./assets/banner-dark.svg" width="100%">
  </picture>
</div>

<p align="center">
  <strong>Developing cellular network infrastructure, core network software, and radio access systems.</strong>
</p>

<p align="center">
  <img alt="Core Networks" src="https://img.shields.io/badge/Focus-Core%20Networks-0284c7?style=flat-square">
  <img alt="Radio Access" src="https://img.shields.io/badge/Focus-Radio%20Access-0d9488?style=flat-square">
  <img alt="Protocols" src="https://img.shields.io/badge/Focus-Protocols%20%26%20Signaling-334155?style=flat-square">
  <img alt="Open Source" src="https://img.shields.io/badge/Model-Open%20Source-1e293b?style=flat-square">
</p>

---

## About

**LibreTelecom** is an independent, open-source engineering organization developing **cellular network infrastructure** from the ground up. Our work focuses on designing, implementing, and verifying telecommunication systems—including core network software, radio access architectures, signaling protocols, and packet-forwarding infrastructure.

## Focus Areas

- **Core Network Infrastructure** — Designing and building modular control-plane and user-plane core network components from first principles.
- **Radio Access Systems** — Developing and researching software-defined radio access architectures, baseband processing, and open radio interfaces.
- **Protocols & Signaling** — Implementing, testing, and documenting telecommunication protocols, session management, mobility procedures, and data-plane transport.
- **Validation & Tooling** — Building reproducible simulation environments, conformance tests, diagnostics, and controlled laboratory testbeds.

## High-Level Architecture

```mermaid
flowchart LR
    UE["User Equipment<br/>(UE)"] <-->|"Radio Interface"| RAN["Radio Access Network<br/>(RAN)"]

    subgraph Core["Core Network Infrastructure"]
        CP["Control Plane<br/>(Signaling · Mobility · Policy)"]
        UP["User Plane<br/>(Packet Forwarding · Routing)"]
    end

    RAN <-->|"Control Plane"| CP
    RAN <-->|"User Plane"| UP
    CP <-->|"Session Control"| UP
    UP <-->|"Interconnect"| DN["External Networks"]
```

## Scope

| Domain | Focus |
| :--- | :--- |
| **Core Network** | Control-plane and user-plane separation, service orchestration, subscriber & session management |
| **Radio Access** | Software-defined radio systems, baseband stacks, and open network interfaces |
| **Protocols & Data Plane** | Signaling implementations, encapsulation, routing, and low-latency packet forwarding |
| **Testing & Infrastructure** | Simulations, interoperability validation, observability, and reproducible lab environments |

## Repositories

Projects, specifications, and implementations are published under **[github.com/LibreTelecom](https://github.com/orgs/LibreTelecom/repositories)**. Follow the organization for updates as repositories become public.

> [!NOTE]
> Any over-the-air radio experimentation must comply with applicable spectrum licensing requirements and local RF regulations, or be conducted within cabled or shielded test environments.
