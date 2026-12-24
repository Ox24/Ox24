<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ox24-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ox24-logo-light.svg">
  <img alt="Ox24" src="assets/ox24-logo-light.svg" width="190">
</picture>

# Timur Tasci, PhD

**Bosch Corporate Research · Independent researcher**

At Bosch Corporate Research, I work on software architecture, AI in production and real-time systems. In my independent research I study how controllers meet timing contracts, how AI agents choose tools and how Lean can check mathematical discoveries.

[Website](https://ox24.github.io/) &nbsp; · &nbsp; [Google Scholar](https://scholar.google.com/citations?user=vGpBxbYAAAAJ&hl=en) &nbsp; · &nbsp; [0x24df@gmail.com](mailto:0x24df@gmail.com)

## Independent research

### [Clockwing](https://ox24.github.io/clockwing/) &nbsp; · &nbsp; 2026

<a href="https://ox24.github.io/clockwing/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ox24.github.io/clockwing/brand/banner-dark.svg">
    <img src="https://ox24.github.io/clockwing/brand/banner.svg" width="100%" alt="Clockwing — A language for real-time tasks">
  </picture>
</a>

**Can a controller finish on time and still act on an old sample?** I built Clockwing to check the deadline and the age of the data together. Write a periodic task, declare its fallback outputs and try it against a trace. The compiler emits Rust, WebAssembly and proof obligations for Lean and Z3. [Stop the sender](https://ox24.github.io/clockwing/#guard) to see how a separate clocked output guard handles a missing result.

In the two-source example, the task has **106 µs of deadline slack**. Yet a sensor message can still be in flight if the scan starts at 100 µs, and at 300 µs a sample can already be too old. The model admits starts from **115 to 291 µs**. These bounds depend on the assumed host and network timing.

[Follow a temperature reading](https://ox24.github.io/clockwing/route.html) from a probe through a filter to a fan. The filter averages two readings. One can be **922 µs** old at handoff, the other **1,922 µs**. [Which Sample Reaches the Fan?](https://ox24.github.io/clockwing/clockwing-routes.pdf) explains the difference.

[Move the first reading by 1 µs](https://ox24.github.io/clockwing/timer.html) to make a 2 ms timer wait an extra cycle. [Has Enough Time Passed?](https://ox24.github.io/clockwing/clockwing-timer.pdf) derives the latest handoff and a schedule that reaches it.

[Give a filter an older reading](https://ox24.github.io/clockwing/#wasm). One extra microsecond turns a result of **350** into **0** and costs an extra instruction. [Which Scan Costs More?](https://ox24.github.io/clockwing/clockwing-refinement.pdf) shows how Lean checks the WebAssembly file and counts the instructions on each path.

[Change the phase](https://ox24.github.io/clockwing/#timing) · [Run a program](https://ox24.github.io/clockwing/lab.html) · [How Much Code Still Fits?](https://ox24.github.io/clockwing/clockwing.pdf) · [Inspect the proofs](https://github.com/Ox24/clockwing/tree/main/proofs) · [Source](https://github.com/Ox24/clockwing) · [Get the offline kit](https://github.com/Ox24/clockwing/releases/latest)

### [EGRET](https://ox24.github.io/egret/) &nbsp; · &nbsp; 2026

<a href="https://ox24.github.io/egret/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ox24.github.io/egret/banner-dark.svg">
    <img src="https://ox24.github.io/egret/banner.svg" width="100%" alt="EGRET — Evidence-Guided Routing and Execution of Tools">
  </picture>
</a>

**Which tool, which arguments?** I built EGRET for agents that need several tools to answer one question. It reads service schemas, shows a compact directory in Microsoft Freehand and checks what crossed each service boundary. A result from one call can supply the next call’s inputs without a hand-written field map.

On 396 paired requests across eight workloads, the index used **16.5% fewer model replies** and 17.5% fewer gross tokens. Freehand completed 239 requests and the index completed 249. Service calls went from 1,803 to 1,879. These are subscription usage counts. In 24 separate paid pairs, cost per completion rose 3.64%. With the index, Luna finished 18 more requests, Sol finished 7 fewer and Terra finished 1 fewer. With no rejected or unnecessary reads, completions went from 154 to 155.

For recurring work, two approved examples per series let EGRET fetch fresh records without another model request on 20 of 24 follow-ups.

[Which service has the data?](https://ox24.github.io/egret/#owners) I moved two tables between services without changing the tool descriptions. Freehand cited both records on 16 of 24 requests. With the index and two automatic listings it did so on all 24. Service calls rose from 88 to 99. All eight additional pairs came from one model. [Inspect both placements](https://ox24.github.io/egret/#owner-runs).

[Compare workloads and models](https://ox24.github.io/egret/#results) · [Inspect calls and inputs](https://ox24.github.io/egret/sequences.html) · [Architecture](https://ox24.github.io/egret/#architecture) · [Get the launcher](https://ox24.github.io/egret/egret-launcher-0.7.0.zip) · [Connect a catalog](https://ox24.github.io/egret/readers.html) · [Integrate EGRET](https://ox24.github.io/egret/interfaces.html)

**[Which Tool, Which Arguments?](https://ox24.github.io/egret/#paper)** · EGRET and the Cost of Tool Use When Interfaces Change · [Paper](https://ox24.github.io/egret/egret.pdf) · [Source and offline checks](https://ox24.github.io/egret/egret-evidence-0.7.0.zip)

### [QUAIL](https://github.com/Ox24/quail-lean) &nbsp; · &nbsp; 2026

<a href="https://ox24.github.io/quail/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ox24/quail-lean/v1.2.0/brand/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/Ox24/quail-lean/v1.2.0/brand/banner.svg" width="100%" alt="QUAIL — Quantifying Unique Answers in Lean">
  </picture>
</a>

**If three agents each find five solutions, how many different answers do we have?** QUAIL is my open-source framework for comparing agent proposals and verifying solution counts in Lean 4. In a [17-site experiment](https://ox24.github.io/quail/explorer.html?length=60&a=2&q=3#profiles), the 15 submissions produced **11 distinct maps**. Grouping the maps by the fixed-point counts of all their positive powers gave **9 of the 15 possible profiles**. QUAIL constructed the six missing profiles and [Lean checked the full list](https://github.com/Ox24/quail-lean/blob/v1.2.0/data/stress.lean).

[Try the five-site puzzle](https://ox24.github.io/quail/explorer.html?target=41144&source=worker#routes) · [Change a cycle map](https://ox24.github.io/quail/explorer.html#maps) · [Give QUAIL a Lean goal](https://github.com/Ox24/quail-lean/blob/v1.2.0/research/GOALS.md) · [Download the CLI](https://github.com/Ox24/quail-lean/releases/download/v1.2.0/quail.pyz)

**[Sharp Word Lengths on Cycles and Tournaments with Certified Solution Counts for Agent Swarms](https://ox24.github.io/quail/)** · Preprint · [Read PDF](https://ox24.github.io/quail/paper.pdf)

Place tokens 0 to 4 on the matching corners of a pentagon. A move sends all tokens at one corner one or two steps clockwise. Getting tokens 0, 3 and 4 to corner 4 and the other two to corner 1 takes six moves. [Lean verifies that exactly 23 shortest sequences work](https://github.com/Ox24/quail-lean/blob/v1.2.0/data/goals/Shortest.lean).

The paper proves the **rank-two case** of [Cameron and coauthors’ Conjecture 4.2](https://link.springer.com/article/10.1007/s10801-016-0703-9#Sec4) for every odd $n\ge 5$. Among strongly connected tournaments on $n$ sites, the circulant tournament minimizes the worst-case number of moves for targets with two destinations. The minimum is **$n+1$**. The proof reduces the exceptional cases to three finite routing problems. Three agents supplied valid endings, and an independent search found another set. [Lean checks both proofs](https://github.com/Ox24/quail-lean/blob/v1.2.0/lean/Census/RankTwo.lean).

For directed cycles, the paper answers [Wójcik’s questions P2, P4 and P5](https://link.springer.com/article/10.1007/s00233-024-10482-2).

[Check the theorems in Lean](https://github.com/Ox24/quail-lean/blob/v1.2.0/examples/VerifyQuail.lean) · [Reproduce the experiments](https://github.com/Ox24/quail-lean/blob/v1.2.0/research/REPRODUCE.md) · [Release 1.2.0](https://github.com/Ox24/quail-lean/releases/tag/v1.2.0)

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
