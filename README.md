<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ox24-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ox24-logo-light.svg">
  <img alt="Ox24" src="assets/ox24-logo-light.svg" width="190">
</picture>

# Timur Tasci, PhD

**Bosch Corporate Research · Independent researcher**

At Bosch Corporate Research, I work on software architecture, AI in production and real-time systems. In my independent research I study how to design and verify real-time programs, how AI agents choose tools and how Lean can check mathematical discoveries.

[Website](https://ox24.github.io/) &nbsp; · &nbsp; [Google Scholar](https://scholar.google.com/citations?user=vGpBxbYAAAAJ&hl=en) &nbsp; · &nbsp; [0x24df@gmail.com](mailto:0x24df@gmail.com)

## Independent research

### [Clockwing](https://ox24.github.io/clockwing/) &nbsp; · &nbsp; 2026

<a href="https://ox24.github.io/clockwing/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ox24.github.io/clockwing/brand/banner-dark.svg">
    <img src="https://ox24.github.io/clockwing/brand/banner.svg" width="100%" alt="Clockwing — A programming language for hard real-time systems">
  </picture>
</a>

**A programming language for hard real-time systems.** Clockwing has typed functions, records, arrays, bounded loops, optional results and persistent state. Add an entry point when you need a deadline for a call, periodic job or event handler.

```text
fn maximum(xs: [i16; 4]) -> i16
    ensures { all x in xs { x <= result } }
    ensures { any x in xs { x == result } }
{
    var best = xs[0];
    for x in xs {
        if x > best { best = x; }
    }
    return best;
}

entry maximum deadline 120us fallback 0;
```

The first clause says the result bounds every element. The second requires it to occur in the array. Together they determine exactly one answer. Change the program or remove a clause in the [browser editor](https://ox24.github.io/clockwing/editor.html?example=maximum&panel=contract) to check the difference.

The compiler emits WebAssembly directly. Lean checks the source, the delivered module and a proof that every response reaches the host by the deadline under explicit worst-case assumptions. The example uses hypothetical costs. A deployment needs independent timing evidence for the target.

In [0.8.8](https://github.com/Ox24/clockwing/releases/tag/v0.8.8), [verify projects together](https://ox24.github.io/clockwing/proofs.html) and inspect which definitions can share a proof. [Edit a function](https://ox24.github.io/clockwing/editor.html?example=pixel), [prove a state invariant](https://ox24.github.io/clockwing/invariants.html) or [verify a deadline miss on a shared processor](https://ox24.github.io/clockwing/mixed.html?case=miss).

**Research preview.** Use simulated I/O only. [Code execution, warranty and liability](https://ox24.github.io/clockwing/#caution)

[Learn the language](https://ox24.github.io/clockwing/) · [Run this example](https://ox24.github.io/clockwing/editor.html?example=maximum) · [Verify the program](https://ox24.github.io/clockwing/#proof) · [Roadmap](https://ox24.github.io/clockwing/roadmap.html) · [Source](https://github.com/Ox24/clockwing) · [Download](https://github.com/Ox24/clockwing/releases/latest) · [Read paper](https://ox24.github.io/clockwing/clockwing-language.pdf) · [Supporting studies](https://ox24.github.io/clockwing/#paper)

### [EGRET](https://ox24.github.io/egret/) &nbsp; · &nbsp; 2026

<a href="https://ox24.github.io/egret/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ox24.github.io/egret/banner-dark.svg">
    <img src="https://ox24.github.io/egret/banner.svg" width="100%" alt="EGRET — Evidence-Guided Routing and Execution of Tools">
  </picture>
</a>

**Two functions for hundreds of tools.** I built EGRET for questions that take several calls across different services. Its standalone agent, Focus, can search a catalog and read a result. The host checks each input against the service schema and records what came back. [Follow one request](https://ox24.github.io/egret/receipts.html#mixed/0009/freehand/focus) from a Git patch to a timetable and a time-zone conversion.

**67.9% lower inference cost per verified answer.** On the same 300 requests, hosted Freehand completed 156 and Focus completed 190. Keeping Freehand’s Bash loop and adding the Focus directory completed 176. The comparison includes failed attempts. It used five model routes and generated records. Mistral completed two fewer requests with Focus. One model produced no verified answers with any interface.

In a separate [test of long results](https://ox24.github.io/egret/#long-results), Focus with result search and Freehand each found all 18 references. Search cost 71.8% less. When the task required comparing all 64 records, search solved four of nine requests. Freehand with the directory solved all nine.

[Compare models and workloads](https://ox24.github.io/egret/#results) · [Run the offline example](https://ox24.github.io/egret/#start) · [Build on the code](https://ox24.github.io/egret/focus.html#build-on-the-code) · [Download EGRET](https://ox24.github.io/egret/#downloads)

**[Two Functions, Hundreds of Tools](https://ox24.github.io/egret/egret.pdf)** · EGRET and the Cost of Completing Agent Tasks · [Paper source, data and offline checks](https://ox24.github.io/egret/egret-cost-0.8.1.zip)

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
