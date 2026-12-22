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

**[Sharp Word Lengths on Cycles and Tournaments with Certified Solution Counts for Agent Swarms](https://ox24.github.io/witness-census/)** · Preprint · [Read PDF](https://ox24.github.io/witness-census/paper.pdf)

Put one token at each corner of a pentagon. A move sends every token at one corner one or two steps clockwise. Can you reach the target `[4, 1, 1, 4, 4]` in five moves? [Try it in the browser](https://ox24.github.io/witness-census/explorer.html#routes). Six moves are necessary, and Lean checks that exactly **23** shortest solutions exist.

[<img src="https://raw.githubusercontent.com/Ox24/witness-census/v1.1.0/paper/figures/tournament.png" alt="One six-move route on five sites. Of the 300 targets with two destinations, 50 require six moves." width="800">](https://ox24.github.io/witness-census/explorer.html#routes)

For every odd $n\ge 5$, consider all strongly connected tournaments on $n$ sites. Which one minimizes the worst-case number of moves for targets with two destinations? The circulant tournament attains the minimum of **$n+1$**. This proves the rank-two case of [Conjecture 4.2 of Cameron and coauthors](https://link.springer.com/article/10.1007/s10801-016-0703-9#Sec4) in that range. The proof reduces the exceptional cases to three small routing problems. Three agents supplied valid endings. An independent search found another set. [Lean checks both](https://github.com/Ox24/witness-census/blob/v1.1.0/lean/Census/RankTwo.lean).

On directed cycles the paper answers [Wójcik’s questions P2, P4 and P5](https://link.springer.com/article/10.1007/s00233-024-10482-2). You can [change a target map](https://ox24.github.io/witness-census/explorer.html#maps) or [replay the 17-site trial](https://ox24.github.io/witness-census/explorer.html#profiles) to see why fifteen valid submissions covered only nine of the fifteen possible fixed-point profiles.

[Download the CLI](https://github.com/Ox24/witness-census/releases/download/v1.1.0/witness-census.pyz) · [Give it a Lean goal](https://github.com/Ox24/witness-census/blob/v1.1.0/research/GOALS.md) · [Reproduce the results](https://github.com/Ox24/witness-census/blob/v1.1.0/research/REPRODUCE.md) · [Release 1.1.0](https://github.com/Ox24/witness-census/releases/tag/v1.1.0)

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
