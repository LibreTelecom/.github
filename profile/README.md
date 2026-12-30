<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="LibreTelecom — Open5GS, srsRAN, Private 5G/LTE, Private Telecommunication Systems" src="./assets/banner-dark.svg" width="100%">
  </picture>
</div>

<p align="center">
  <strong>Open-source private 5G/LTE networks, cellular core &amp; RAN engineering, and self-hosted telecommunication systems.</strong>
</p>

<p align="center">
  <a href="https://github.com/open5gs/open5gs"><img alt="Open5GS" src="https://img.shields.io/badge/Core-Open5GS-0284c7?style=flat-square"></a>
  <a href="https://github.com/srsran/srsRAN_Project"><img alt="srsRAN Project" src="https://img.shields.io/badge/RAN-srsRAN-0d9488?style=flat-square"></a>
  <img alt="5G SA and LTE/EPC" src="https://img.shields.io/badge/Networks-5G%20SA%20%7C%20LTE%2FEPC-334155?style=flat-square">
  <img alt="Private Telecom" src="https://img.shields.io/badge/Focus-Private%20Telecom-1e293b?style=flat-square">
</p>

---

## About

**LibreTelecom** focuses on building, documenting, and experimenting with open-source **private 5G and LTE telecommunication systems**. Our work centers on bringing together production-grade open-source core networks, software-defined radio access networks, and reproducible infrastructure for labs, research, and private deployments.

## Focus Areas

- **Core Network (5GC / EPC)** — Configuring, operating, and scaling [Open5GS](https://github.com/open5gs/open5gs) for 5G Standalone and LTE/EPC deployments, including subscriber provisioning, network slicing, and control/user plane separation.
- **Radio Access Network (RAN)** — Working with [srsRAN Project](https://github.com/srsran/srsRAN_Project) (5G CU/DU) and [srsRAN 4G](https://github.com/srsran/srsRAN_4G) (LTE eNB/UE), SDR front-ends, synchronization, and RF tuning.
- **Private 5G / LTE Systems** — Designing end-to-end private cellular architectures with clean IP routing, UPF integration, NAT/tunneling, and reliable interconnectivity to local or upstream data networks.
- **Automation & Reproducibility** — Structuring configurations, deployment workflows, diagnostics, and repeatable lab environments so cellular stacks are easier to build, inspect, and maintain.

## Reference Architecture

A typical open-source **5G Standalone (SA)** private network stack built with srsRAN and Open5GS:

```mermaid
flowchart LR
    UE["UE<br/>(Device / Modem)"] <-->|"Uu (NR Radio)"| gNB["gNB<br/>(srsRAN Project)"]

    subgraph Core["Open5GS · 5G Core (5GC)"]
        AMF["AMF"]
        SMF["SMF"]
        UPF["UPF"]
        NF["Control Plane NFs<br/>AUSF · UDM · UDR<br/>PCF · NRF · NSSF · BSF"]
    end

    gNB <-->|"N2 / NGAP"| AMF
    gNB <-->|"N3 / GTP-U"| UPF
    AMF <-->|"N11 / SBI"| SMF
    SMF <-->|"N4 / PFCP"| UPF
    AMF <-->|"SBI (HTTP/2)"| NF
    SMF <-->|"SBI (HTTP/2)"| NF
    UPF <-->|"N6"| DN["Data Network<br/>(LAN / Internet)"]
```

## Core Ecosystem

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Core Network** | [open5gs/open5gs](https://github.com/open5gs/open5gs) | C-language open-source 5G Core (5GC) and EPC implementation (Release-19) |
| **5G RAN** | [srsran/srsRAN_Project](https://github.com/srsran/srsRAN_Project) | Open-source O-RAN 5G CU/DU software solution |
| **4G RAN / UE** | [srsran/srsRAN_4G](https://github.com/srsran/srsRAN_4G) | Open-source SDR 4G software suite |
| **Protocols** | 3GPP 5G SA / LTE | `Uu`, `NGAP` (`N2`), `GTP-U` (`N3`), `PFCP` (`N4`), `S1AP`, `Diameter`, `HTTP/2 SBI` |

## Repositories & Getting Started

Repositories are being organized and published under **[github.com/LibreTelecom](https://github.com/orgs/LibreTelecom/repositories)**. Follow the organization to stay updated as projects, configurations, and documentation go live.

> [!NOTE]
> When operating SDR hardware or running over-the-air private 5G/LTE tests, always comply with local spectrum licensing requirements and RF regulations (or use shielded enclosures / cabled RF setups where appropriate).
