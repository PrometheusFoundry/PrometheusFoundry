<div align="center">

<img src="assets/prometheus-foundry.svg" alt="PrometheusFoundry forge emblem" width="176">

# PROMETHEUSFOUNDRY

### Mubeen Ahmed · AV Technical Director · Independent Software Builder

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=900&color=55D6BE&center=true&vCenter=true&width=820&lines=Engineering+for+the+real+world.;Live+Production+%C2%B7+Software+%C2%B7+AI;Turning+complex+workflows+into+useful+systems.;Discover.+Engineer.+Build.+Repeat." alt="Animated engineering tagline">

[![GitHub followers](https://img.shields.io/github/followers/PrometheusFoundry?style=for-the-badge&logo=github&label=FOLLOWERS&color=151B2B)](https://github.com/PrometheusFoundry?tab=followers)
[![Open source](https://img.shields.io/badge/OPEN_SOURCE-BUILDING_IN_PUBLIC-55D6BE?style=for-the-badge&logo=github&logoColor=111827)](https://github.com/PrometheusFoundry?tab=repositories)
[![Profile views](https://komarev.com/ghpvc/?username=PrometheusFoundry&style=for-the-badge&color=151B2B&label=PROFILE+VIEWS)](https://github.com/PrometheusFoundry)

[The ecosystem](#the-prometheusfoundry-ecosystem) · [Core projects](#meet-the-core-projects) · [Choose a starting point](#choose-your-entry-point) · [How I build](#the-engineering-philosophy) · [Connect](#find-me)

</div>

---

## The idea behind PrometheusFoundry

I'm **Mubeen**. My professional world is live audiovisual production; my workshop is software engineering.

Working in live production teaches you to think in systems. Equipment, signal paths, people, timing, logistics, and contingency plans all have to work together. A tool is only useful when it holds up under real conditions and makes the operator's job easier.

That perspective shapes what I build: practical desktop software, production-focused tools, automation, and intelligent systems. I am interested in the space where complex workflows meet thoughtful engineering.

> **Build technology around the work. Make the system understandable. Keep the human in control.**

## At a glance

| Discipline | What it means in my work |
| :--- | :--- |
| **Live production & AV** | Technical direction, production workflows, cable infrastructure, signal flow, show operations |
| **Software engineering** | Desktop applications, system architecture, practical tools, operator-focused interfaces |
| **AI & agentic systems** | Agent orchestration, model routing, task planning, verification, human oversight |
| **Automation** | Removing repetitive work and making processes more consistent, measurable, and repeatable |
| **Engineering mindset** | Explainable results, clear boundaries, resilient workflows, honest project maturity |

## The PrometheusFoundry ecosystem

**One workshop. Connected areas of engineering.**

I see production technology, software, and intelligent systems as parts of the same problem-solving practice. Each project explores a different part of that landscape.

```mermaid
flowchart TD
    PF(["PROMETHEUSFOUNDRY"])
    PF --> LP["Live Production"]
    PF --> SE["Software Engineering"]
    PF --> IS["Intelligent Systems"]

    LP --> AV["AV Workflows & Operations"]
    SE --> DESK["Desktop Applications"]
    SE --> AUTO["Automation & Tooling"]
    IS --> AGENT["AI Agents & Orchestration"]
    IS --> HUMAN["Human Oversight & Verification"]

    AV --> STAGE["StageBay"]
    DESK --> STAGE
    AUTO --> STAGE
    AGENT --> GIDEON["Gideon"]
    HUMAN --> GIDEON

    classDef forge fill:#111827,stroke:#55D6BE,color:#F9FAFB,stroke-width:2px
    classDef discipline fill:#172033,stroke:#64748b,color:#F9FAFB
    classDef project fill:#123B43,stroke:#55D6BE,color:#FFFFFF,stroke-width:2px
    class PF forge
    class LP,SE,IS,AV,DESK,AUTO,AGENT,HUMAN discipline
    class STAGE,GIDEON project
```

The connections show the direction of the work, not a claim that every capability is already integrated. Each project has its own scope, roadmap, and level of maturity.

## Meet the core projects

<table>
<tr>
<td width="50%" valign="top">

<div align="center">

### [StageBay](https://github.com/PrometheusFoundry/Codename-Waypoint-StageBay-AV)

**AV production, engineered.**

</div>

StageBay is a growing desktop toolkit for audiovisual professionals. At its core is **CablePath**, focused on turning AV drawings and production information into practical, reviewable cable takeoffs.

The engineering priorities are measured routes, traceable calculations, pull-sheet reconciliation, and workflows that make sense in the field.

**Guiding principle:** every result should be explainable, and uncertainty should stay visible.

<sub>RUST · TAURI 2 · LEPTOS · SQLITE · OFFLINE-FIRST</sub>

[Explore StageBay →](https://github.com/PrometheusFoundry/Codename-Waypoint-StageBay-AV)

</td>
<td width="50%" valign="top">

<div align="center">

### [Gideon](https://github.com/PrometheusFoundry/Codename-Gideon)

**An AI command center.**

</div>

Gideon explores a more structured way to work with AI-assisted software development: plan the work, coordinate specialist agents, manage model choices, and keep review and handoffs visible.

The goal is not simply to run more agents. It is to make complex AI-assisted work easier to direct, understand, and verify.

**Guiding principle:** automation should increase capability without removing meaningful human control.

<sub>TAURI 2 · RUST · TYPESCRIPT · AGENTIC SYSTEMS</sub>

[Explore Gideon →](https://github.com/PrometheusFoundry/Codename-Gideon)

</td>
</tr>
</table>

### The wider workshop

The public repositories are the evolving record of experiments, tools, and ideas. Not every repository is a finished product; the code and documentation are the best place to understand the current state of each project.

[Browse all public repositories](https://github.com/PrometheusFoundry?tab=repositories)

## Choose your entry point

| If you're interested in… | Start here | Explore |
| :--- | :--- | :--- |
| **AV production workflows** | [StageBay](https://github.com/PrometheusFoundry/Codename-Waypoint-StageBay-AV) | Cable takeoffs, production tooling, desktop workflows |
| **AI-assisted engineering** | [Gideon](https://github.com/PrometheusFoundry/Codename-Gideon) | Orchestration, planning, model routing, review, handoffs |
| **The engineering approach** | [PrometheusFoundry repositories](https://github.com/PrometheusFoundry?tab=repositories) | Architecture, experiments, implementation notes |
| **The person behind the projects** | [GitHub profile](https://github.com/PrometheusFoundry) | Background, current work, and public activity |

## The engineering philosophy

The principles are straightforward:

- **Start with the real problem.** Understand the workflow, the people using it, and the constraints before choosing a technology.
- **Design for the operator.** A good interface reduces friction and makes the next action clear.
- **Make results traceable.** Show where information came from and how an output was produced.
- **Build for real conditions.** Reliability, offline capability, and predictable behavior matter when the work cannot simply stop.
- **Keep automation accountable.** Make permissions, decisions, and review points visible.
- **Respect project maturity.** Distinguish working features from experiments, prototypes, and roadmap ideas.
- **Build in public.** Learn from the open-source community, acknowledge the work of others, and share useful engineering.

## Tools and technologies

<div align="center">

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=for-the-badge&logo=tauri&logoColor=111827)](https://tauri.app/)
[![Leptos](https://img.shields.io/badge/Leptos-EF3939?style=for-the-badge)](https://leptos.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/apps-script)

</div>

*The toolset changes with the problem. The engineering principles stay consistent.*

## Current direction

I'm building toward a collection of practical, focused software: tools that improve technical production workflows, desktop applications that feel at home on an engineer's machine, and intelligent systems that make complicated work easier to coordinate.

PrometheusFoundry is my personal engineering workshop and public portfolio. It is where ideas become prototypes, prototypes become tools, and useful work gets shared.

## Find me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-PrometheusFoundry-181717?style=for-the-badge&logo=github)](https://github.com/PrometheusFoundry)

**Interested in practical engineering, AV technology, desktop software, or AI systems?**

Explore the projects, follow the work, or open a discussion.

---

### DISCOVER · ENGINEER · BUILD · REPEAT

*Build things that make the real work better.*

</div>
