<img src="./assets/hero.svg" width="100%" alt="Marsel Otska · Senior Full-Stack Engineer" />

I’m **Marsel Otska**, a senior full-stack engineer with **7+ years** in industrial monitoring, healthcare and security. I build real-time applications with React, TypeScript, .NET and Node.js, and work with AWS and Azure.

**Available immediately** for remote or hybrid roles in Germany, Austria, Switzerland, the Netherlands, Sweden and Greece.

[Email me](mailto:marselotska@gmail.com) · [LinkedIn](https://www.linkedin.com/in/marselotska/) · German and English (C1) · Greek (native)

[Experience](#career) · [Open source](#projects) · [Technical skills](#skills)

<a id="career"></a>

## Engineering experience

**Siemens · Industrial monitoring**<br>
I connected MQTT and OPC UA equipment feeds to React dashboards over WebSockets. I built the integrations in .NET Core, FastAPI and Go and deployed services on AWS.

**TMA Telemedical Application · Healthcare**<br>
I led a **five-person team** delivering a platform across **three EU countries**. I built the clinical assistant’s streaming interface and connected it to OpenAI through LangChain. Kafka and RabbitMQ handled asynchronous work.

**Li-T Security · Release engineering**<br>
I cut deployment cycles from hours to **under 15 minutes** by automating releases with GitHub Actions and Jenkins. I deployed NestJS and .NET services on Kubernetes and used Kafka for audit logging.

<a id="projects"></a>

## Selected open source

I build tools that let developers see what an AI agent changed and decide what it can do next.

<a href="https://github.com/MarselOtska/melopita-ai"><img src="./assets/melopita.svg" width="100%" alt="Melopita · Rust and TypeScript" /></a>

**Melopita** answers “Which prompt changed this file?” It groups Claude Code and Codex edits by prompt for replay in VS Code. A Rust CLI collects edits through agent hooks and sends them over a local TCP connection to the TypeScript extension.

[![Melopita project page showing a code change grouped by prompt](./assets/melopita-preview.webp)](https://marselotska.github.io/melopita-ai/)

[Explore Melopita](https://marselotska.github.io/melopita-ai/) · [Source and setup](https://github.com/MarselOtska/melopita-ai#quick-start)

<a href="https://github.com/MarselOtska/cerberus"><img src="./assets/cerberus.svg" width="100%" alt="Cerberus · Go" /></a>

**Cerberus** checks pull requests for risky changes to coding agent instructions. For example, it flags a change to `AGENTS.md` that tells an agent to bypass review.

In the December 6, 2026 benchmark, the rules and scanners detected all **21 agent configuration cases**. At the default threshold, 11 triggered a block.

<details>
<summary>Benchmark results and limitations</summary>

| Test suite | Cases | Detected | Blocked |
| --- | ---: | ---: | ---: |
| Agent configuration | 21 | 21 | 11 |
| Workflows | 15 | 15 | 10 |
| Secrets | 10 | 9 | 9 |
| Dependencies | 5 | 5 | 0 |
| Injection | 42 | 42 | 36 |

The same run flagged 11 of 15 benign cases and blocked four. It used a local database with one advisory and no model. These results describe the test suite only.

[Inspect the original run and methodology](https://github.com/MarselOtska/cerberus/blob/fba9c65fdc7cf97d3e3451bc3fe85045963a50e0/bench/RESULTS.md)

</details>

[Explore Cerberus](https://cerberus-liart.vercel.app/) · [Source and setup](https://github.com/MarselOtska/cerberus#quick-start)

<a href="https://github.com/MarselOtska/hypernous"><img src="./assets/hypernous.svg" width="100%" alt="Hypernous · Python and macOS" /></a>

**Hypernous** lets you control your Mac by voice or text. Guide mode highlights the next control. Dry-run mode previews a plan without clicking. Drive mode takes over the mouse and keyboard when enabled. Choose a local model through Ollama or connect OpenAI or OpenRouter.

[![Hypernous controls alongside the action history for a Finder search](./assets/hypernous-preview.webp)](https://marselotska.github.io/hypernous/)

[Explore Hypernous](https://marselotska.github.io/hypernous/) · [Source and control modes](https://github.com/MarselOtska/hypernous#how-the-native-app-works)

<a id="skills"></a>

## Engineering toolkit

<img src="./assets/skills.svg" width="100%" alt="React, TypeScript, Node.js, .NET, Go, Rust, Kubernetes and Git" />

| Area | Technologies and practices |
| --- | --- |
| Frontend | React, Next.js, TypeScript, JavaScript, Redux, HTML, CSS, Tailwind CSS |
| Backend | C# and .NET Core, Node.js, Express, NestJS, Go, Python, FastAPI |
| Cloud and delivery | AWS, Azure, Google Cloud, Docker, Kubernetes, GitHub Actions, Jenkins, Grafana |
| Data and messaging | PostgreSQL, MySQL, MongoDB, Redis, Kafka, RabbitMQ |
| Real-time systems | WebSockets, MQTT, OPC UA, streaming interfaces |
| Security engineering | Pull request checks, agent instruction review, audit logging |
| AI and developer tools | OpenAI, LangChain, Ollama, Rust CLI development, VS Code extensions |
| Design and collaboration | Figma, Photoshop, Illustrator, Adobe XD, Postman, Git, GitHub |

## Work with me

I’m interested in senior full-stack, frontend, backend and cloud engineering roles. [Email me about your team](mailto:marselotska@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/marselotska/).

[Design notes and official logo sources](./DESIGN.md)
