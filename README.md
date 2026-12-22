<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ox24-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ox24-logo-light.svg">
  <img alt="Ox24" src="assets/ox24-logo-light.svg" width="190">
</picture>

# Timur Tasci, PhD

**Bosch Corporate Research · Independent researcher**

At Bosch Corporate Research, I work on software architecture, AI in production and real-time systems. My independent research asks how AI agents can help discover mathematical results and how Lean can check them.

[Website](https://ox24.github.io/) &nbsp; · &nbsp; [Google Scholar](https://scholar.google.com/citations?user=vGpBxbYAAAAJ&hl=en) &nbsp; · &nbsp; [0x24df@gmail.com](mailto:0x24df@gmail.com)

## Independent research

### [Witness Census](https://github.com/Ox24/witness-census) &nbsp; · &nbsp; 2026

**[Certified Solution Counts for Agent Swarms and Sharp Word Lengths on a Directed Cycle](https://ox24.github.io/witness-census/)** · Preprint · [Read PDF](https://ox24.github.io/witness-census/paper.pdf)

If three agents submit fifteen valid answers, how many different solutions have they found? In a 17-state experiment, fifteen words on a directed cycle produced eleven maps and just nine distinct sequences of fixed-point counts. A counting theorem shows that exactly fifteen sequences are possible. The framework constructed the six missing examples, and Lean verified that the catalogue was complete.

[<img src="https://raw.githubusercontent.com/Ox24/witness-census/v1.0.0/paper/figures/swarm.png" alt="The agents found all four profiles in the seven-state trial. They found nine of fifteen in the seventeen-state trial, and the constructor supplied the other six." width="800">](https://github.com/Ox24/witness-census/tree/v1.0.0#the-mathematics)

The paper gives the exact minimum word length for each attainable profile and answers [Wójcik’s questions P4 and P5](https://link.springer.com/article/10.1007/s00233-024-10482-2). The proof determines what the agent framework counts, how it detects omissions and when it can stop.

[Lean 4 proofs](https://github.com/Ox24/witness-census/tree/v1.0.0/lean/Census) · [Run the experiments](https://github.com/Ox24/witness-census/blob/v1.0.0/research/REPRODUCE.md) · [Open the interactive example](https://ox24.github.io/witness-census/explorer.html) · [Offline copy](https://github.com/Ox24/witness-census/releases/download/v1.0.0/explorer.html)

### [Quantifier-Scoped Neural Agents for P versus NP](https://github.com/Ox24/quantifier-scoped-agents) &nbsp; · &nbsp; 2026

Which assumptions can an agent use when it proposes a witness or repairs a proof? This architecture proposal tracks those dependencies across agents. The accompanying study includes a scripted Lean example and a controlled scheduling simulation. It makes no claim to resolve P versus NP.

[Zenodo preprint](https://doi.org/10.5281/zenodo.22723333) · [Code and data](https://github.com/Ox24/quantifier-scoped-agents)

I also contributed Lean work on [read-once circuits](https://github.com/open-goat/pequalnp-proofs/pull/9889) and the [Petersen lower bound](https://github.com/open-goat/pequalnp-proofs/pull/9894) to the community project [pequalnp-proofs](https://github.com/open-goat/pequalnp-proofs).

## Industrial software and real-time control

For my PhD at the University of Stuttgart’s [Institute for Control Engineering of Machine Tools and Manufacturing Units](https://www.isw.uni-stuttgart.de/institut/aktuelles/meldung/Herzlichen-Glueckwunsch-zur-Doktorpruefung-Timur-Tasci/), I studied how to distribute control software across machines while meeting real-time deadlines.

**[Doctoral dissertation](https://www.bookshop.fraunhofer.de/buch/konzeption-einer-echtzeitfaehigen-serviceorientierten-architektur-fuer-verteilte-steuerungssysteme-mittels-container/256570)** · University of Stuttgart, Fraunhofer Verlag, 2026  
*Konzeption einer echtzeitfähigen, serviceorientierten Architektur für verteilte Steuerungssysteme mittels Container-Technologien*

Three papers trace this work from control architecture to execution time.

| Year | Publication | Venue |
| --- | --- | --- |
| 2023 | [Analysis of Real-Time Execution Models for Container-Based Control Applications](https://doi.org/10.1007/978-3-031-27933-1_2) | SCAP 2022, Springer |
| 2020 | [Towards Modular and Distributed Automation Systems – Leveraging Software Containers for Industrial Control](https://doi.org/10.51202/9783181023754-915) | VDI Automation |
| 2018 | [A Container-based Architecture for Real-Time Control Applications](https://doi.org/10.1109/ICE.2018.8436369) | IEEE ICE/ITMC |

<details>
<summary><strong>More publications and technical reports, 2016–2025</strong></summary>

#### 2025

- [Modularisierungsansätze von klassischen Steuerungssystemen durch Containerisierung](https://doi.org/10.1007/978-3-662-70847-7_11) · Springer Vieweg
- [Produktionsmittel als Industrie-4.0-Komponenten](https://doi.org/10.1007/978-3-662-70847-7_4) · Springer Vieweg

#### 2023

- [Edge-Cloud Automation of Manufacturing Machines](https://doi.org/10.1109/CASE56687.2023.10260306) · IEEE CASE
- [Cyber-Physical-Systems for Fluid Manufacturing Systems](https://doi.org/10.15488/13484) · CPSL
- [Integrated Framework for Safety Management and Software-Assisted Safety Assessment in Fluid Production](https://doi.org/10.1007/978-3-031-27933-1_5) · SCAP 2022, Springer

#### 2021

- [Predictable and Real-Time Message-Based Communication in the Context of Control Technology](https://doi.org/10.1007/978-3-662-62962-8_31) · Springer
- [Assets2036 – Lightweight Implementation of the Asset Administration Shell Concept for Practical Use and Easy Adaptation](https://doi.org/10.1007/978-3-662-62962-8_18) · Springer
- [Designing of Smart Logistics Modules as Cyber-physical Systems for Load Carriers](https://doi.org/10.2195/lj_Proc_bozkurt_en_202112_01) · Logistics Journal

#### 2020

- [Modellvernetzung im Advanced Systems Engineering](https://doi.org/10.3139/104.112305) · ZWF
- [MultiCloud-basierte Dienstleistungen für die Produktion](https://doi.org/10.1007/978-3-662-62144-8_10) · Springer Gabler

#### 2019

- [Realization of Data Analytics Projects in Manufacturing Using a Microservice-Based Approach](https://doi.org/10.1109/ICMECH.2019.8722926) · IEEE ICM
- [Datenprozessabbildung über multiple Cloud-Dienstleister](https://doi.org/10.1007/978-3-662-59517-6_18) · Springer Gabler
- [Multicloud-basierte Dienstleistungen für die Produktion](https://www.smart-production.de/fileadmin/dokumente/dfj/dfj_Magazin/Heftarchiv/DFJ_2_2019.pdf#page=61) · Digital Factory Journal

#### 2018

- [From Monolith to Microservices – A Container-Based EN 61131-3 Architecture](https://www.proceedings.com/content/047/047104webtoc.pdf#page=3) · CIE48
- [Towards Real-Time Capable Simulations with a Containerized Simulation Environment](https://doi.org/10.1109/M2VIP.2018.8600827) · IEEE M2VIP
- [A Platform-Independent Communication Framework for the Simplified Development of Shop-Floor Applications as Microservice Components](https://doi.org/10.1109/AMCON.2018.8615044) · IEEE ICAM
- [A Container-Based Architecture for the Flexible Coupling of Communication Protocols](https://doi.org/10.1007/978-3-658-21194-3_63) · 18. Internationales Stuttgarter Symposium
- [A Data Model for Data Gathering from Heterogeneous IoT and Industry 4.0 Applications](https://doi.org/10.1007/978-3-658-21194-3_64) · 18. Internationales Stuttgarter Symposium

#### 2017

- [Microservice-Oriented Master Control for AGV in the Automotive Factory of the Future](https://doi.org/10.1007/978-3-658-16988-6_63) · 17. Internationales Stuttgarter Symposium
- Predictive Control – Die Macht der Daten · with R. Abele, SPS-MAGAZIN

#### 2016

- [Industrie 4.0 Service Architecture – Basic Concepts for Interoperability](https://sites.google.com/site/miriamschleipen/miriamschleipen/publication) · VDI status report

</details>

[Publication and citation record on Google Scholar](https://scholar.google.com/citations?user=vGpBxbYAAAAJ&hl=en)
