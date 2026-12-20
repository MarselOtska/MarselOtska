<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Marsel Otska — Senior Full-Stack Engineer" />

# I build systems that move fast<br>and keep humans in control.

**Real-time systems · Cloud infrastructure · AI developer tools**

[Email](mailto:marselotska@gmail.com) &nbsp; / &nbsp;
[LinkedIn](https://www.linkedin.com/in/marselotska/) &nbsp; / &nbsp;
[Selected work](#selected-open-source) &nbsp; / &nbsp;
[Experience](#engineering-experience) &nbsp; / &nbsp;
[Stack](#engineering-toolkit)

</div>

---

## Hello, I'm Marsel.

I'm a **Senior Full-Stack Engineer with 7+ years of experience**
building software for industrial monitoring, healthcare and security.

I've connected industrial equipment to real-time dashboards at Siemens,
led a five-person engineering team delivering healthcare software across
three European countries, and reduced deployment cycles from hours to
under 15 minutes.

Today, I'm especially interested in a question that will shape the
next generation of software.

> **When AI can take action, how do we make sure humans stay in control?**

I'm exploring that question through three open-source projects,
built with Rust, Go, Python and TypeScript.

**Available immediately** for remote or hybrid opportunities.

🇩🇪 Germany · 🇦🇹 Austria · 🇨🇭 Switzerland · 🇳🇱 Netherlands · 🇸🇪 Sweden · 🇬🇷 Greece

German C1 · English C1 · Greek Native

[Let's build something together →](mailto:marselotska@gmail.com)

---

## Selected open source

Three projects. One engineering philosophy.

**See what happened. Protect what matters. Stay in control.**

<br>

<a href="https://github.com/MarselOtska/melopita-ai">
  <img src="./assets/melopita.svg" width="100%" alt="Melopita — AI coding history and replay" />
</a>

### 01 / Melopita

#### Which prompt changed this file?

You're reviewing a codebase after a long AI coding session.

Dozens of files have changed. Something broke.

Which instruction caused it?

**Melopita makes AI-assisted development traceable.**

It groups Claude Code and Codex edits by prompt and lets developers
replay those changes directly inside VS Code.

[![Melopita — Replay AI-generated changes by prompt](./assets/melopita-preview.webp)](https://marselotska.github.io/melopita-ai/)

**Under the hood**

- Rust CLI for collecting file changes through agent hooks.
- Local TCP communication between the CLI and editor.
- TypeScript-powered VS Code extension.
- Prompt-level grouping and change replay.

`Rust` `TypeScript` `TCP` `VS Code` `Claude Code` `Codex`

[Explore the experience →](https://marselotska.github.io/melopita-ai/) ·
[Source code →](https://github.com/MarselOtska/melopita-ai) ·
[Quick start →](https://github.com/MarselOtska/melopita-ai#quick-start)

<br>

---

<br>

<a href="https://github.com/MarselOtska/cerberus">
  <img src="./assets/cerberus.svg" width="100%" alt="Cerberus — Security checks for AI-assisted development" />
</a>

### 02 / Cerberus

#### Who reviews the instructions your AI follows?

A pull request changes a single line in `AGENTS.md`.

The new instruction tells a coding agent to bypass human review.

Would your existing code review process catch it?

**Cerberus checks pull requests for risky changes to coding
agent instructions and other security-sensitive files.**

It brings agent configuration into the code review process.

**Under the hood**

- Go-based security tooling.
- Agent instruction analysis.
- Pull request inspection.
- Workflow and dependency checks.
- Configurable blocking thresholds.

`Go` `GitHub` `Security` `Static Analysis` `Developer Tools`

<details>
<summary><strong>Inspect the benchmark results and limitations</strong></summary>

<br>

Benchmark conducted on December 6, 2026.

| Test suite | Cases | Detected | Blocked |
| --- | ---: | ---: | ---: |
| Agent configuration | 21 | 21 | 11 |
| Workflows | 15 | 15 | 10 |
| Secrets | 10 | 9 | 9 |
| Dependencies | 5 | 5 | 0 |
| Injection | 42 | 42 | 36 |
| **Total** | **93** | **92** | **66** |

The same run flagged 11 of 15 benign cases and blocked four.

The benchmark used a local database with one advisory and no model.
These results describe this specific test suite only.

Reducing false positives remains an important engineering challenge.

[Original benchmark and methodology →](https://github.com/MarselOtska/cerberus/blob/fba9c65fdc7cf97d3e3451bc3fe85045963a50e0/bench/RESULTS.md)

</details>

<br>

[Explore Cerberus →](https://cerberus-liart.vercel.app/) ·
[Source code →](https://github.com/MarselOtska/cerberus) ·
[Quick start →](https://github.com/MarselOtska/cerberus#quick-start)

<br>

---

<br>

<a href="https://github.com/MarselOtska/hypernous">
  <img src="./assets/hypernous.svg" width="100%" alt="Hypernous — Human-controlled AI for macOS" />
</a>

### 03 / Hypernous · Υπέρνους

#### The most important button in an AI agent is Stop.

"Find the invoice" gives an assistant permission to search.

It doesn't give it permission to reply to a client.

That distinction shaped how I approached Hypernous,
an open-source AI assistant for macOS.

[![Hypernous — Action controls and execution history](./assets/hypernous-preview.webp)](https://marselotska.github.io/hypernous/)

**Three levels of control**

| Mode | What happens |
| --- | --- |
| Guide | AI highlights the next control. You make the click. |
| Dry run | Review the proposed actions before execution. |
| Drive | Allow the assistant to operate the mouse and keyboard. |

Choose a local model through Ollama or connect OpenAI or OpenRouter.

**Under the hood**

- Python and native macOS integration.
- Voice and text interaction.
- Action planning and execution.
- Human-in-the-loop controls.
- Local and hosted model support.

`Python` `macOS` `Ollama` `OpenAI` `OpenRouter` `AI Agents`

[Try the experience →](https://marselotska.github.io/hypernous/) ·
[Source code →](https://github.com/MarselOtska/hypernous) ·
[Control modes →](https://github.com/MarselOtska/hypernous#how-the-native-app-works)

---

## Engineering experience

### Siemens

**Industrial monitoring · Real-time systems · Cloud**

From industrial equipment to the browser.

I connected MQTT and OPC UA equipment feeds to React dashboards
over WebSockets, enabling real-time visualization of industrial data.

I built integrations in .NET Core, FastAPI and Go and deployed
services on AWS.

`React` `TypeScript` `.NET` `Go` `FastAPI` `AWS` `MQTT` `OPC UA` `WebSockets`

---

### TMA Telemedical Application

**Healthcare · Technical leadership · Applied AI**

Healthcare software delivered across **three European countries**.

I led a **five-person engineering team** and built the streaming
interface for a clinical assistant connected to OpenAI through LangChain.

Kafka and RabbitMQ handled asynchronous workloads.

`React` `TypeScript` `OpenAI` `LangChain` `Kafka` `RabbitMQ`

---

### Li-T Security

**Security · Cloud infrastructure · Release engineering**

From deployment cycles measured in hours to **under 15 minutes**.

I automated releases with GitHub Actions and Jenkins, deployed
NestJS and .NET services on Kubernetes, and used Kafka for audit logging.

`NestJS` `.NET` `Kubernetes` `Kafka` `GitHub Actions` `Jenkins`

---

## Engineering toolkit

<img src="./assets/skills.svg" width="100%" alt="Marsel Otska — Engineering toolkit" />

| Discipline | Technologies |
| --- | --- |
| **Frontend** | React, Next.js, TypeScript, JavaScript, Redux, Tailwind CSS, HTML, CSS |
| **Backend** | C#, .NET Core, Node.js, NestJS, Express, Go, Python, FastAPI |
| **Cloud** | AWS, Azure, Google Cloud |
| **Infrastructure** | Docker, Kubernetes, GitHub Actions, Jenkins |
| **Databases** | PostgreSQL, MySQL, MongoDB, Redis |
| **Messaging** | Kafka, RabbitMQ, MQTT |
| **Real-time** | WebSockets, OPC UA, streaming interfaces |
| **AI engineering** | OpenAI, LangChain, Ollama, AI agent integrations |
| **Developer tooling** | Rust CLI development, VS Code extensions, Git, GitHub |
| **Security** | Agent instruction review, pull request checks, audit logging |
| **Observability** | Grafana |
| **Design** | Figma, Photoshop, Illustrator, Adobe XD |

---

## How I approach engineering

**01 — Understand the problem before choosing the stack.**

The most interesting technology isn't always the right technology.

**02 — Design for failure.**

Networks disconnect. Messages arrive twice. Deployments fail.
Good systems account for those conditions.

**03 — Make complex systems understandable.**

A well-designed interface can turn thousands of events into one
clear decision.

**04 — Keep humans in control.**

As software becomes more autonomous, visibility and control become
essential engineering responsibilities.

**05 — Ship and improve.**

Working software, honest benchmarks and real feedback drive my decisions.

---

## Let's work together.

I'm interested in engineering teams working on:

- Distributed systems and cloud infrastructure.
- High-performance backend services.
- Real-time applications and industrial software.
- AI agents and developer productivity.
- Exceptional frontend experiences.
- Platforms where reliability and security matter.

I'm open to **Senior Full-Stack, Backend, Frontend, Cloud and
Applied AI Engineering** opportunities.

**Available immediately · Remote or hybrid**

<br>

<div align="center">

### Have an interesting engineering problem?

**I'd love to hear about it.**

[Email me](mailto:marselotska@gmail.com) &nbsp; / &nbsp;
[LinkedIn](https://www.linkedin.com/in/marselotska/) &nbsp; / &nbsp;
[GitHub](https://github.com/MarselOtska)

<br>

<sub>Marsel Otska · Software Engineering · Greece → Europe</sub>

<img src="./assets/green-calendar-all.png" alt="Calendar art with every day of 2024, 2025 and 2026 in bright green" width="100%">

<sub>Calendar art · 2024–2026</sub>

<br><br>

<sub>Built with curiosity. Engineered with responsibility.</sub>

<br>

[Design notes and asset credits](./DESIGN.md)

</div>
