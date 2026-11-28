<div align="center">

# Veron Awesome Apps

**A curated, categorized index of every open-source project the Select-Technology-US org has forked, plus external collections we track.**

One place to find the agent frameworks, coding-agent tooling, skills, infra and productivity apps we build on top of.

**[🚀 Quick start](#-quick-start)** · **[📂 Browse the index](#-browse-the-index)** · **[➕ Add a repo](CONTRIBUTING.md)**

<table>
<tr>
<td align="center" width="25%"><b>20</b><br/><sub>org forks</sub></td>
<td align="center" width="25%"><b>13</b><br/><sub>external repos tracked</sub></td>
<td align="center" width="25%"><b>9</b><br/><sub>categories</sub></td>
<td align="center" width="25%"><a href="repos.yaml"><b>repos.yaml</b></a><br/><sub>machine-readable index</sub></td>
</tr>
</table>

</div>

---

## 🚀 Quick start

Clone any indexed fork straight from the org:

```bash
git clone https://github.com/Select-Technology-US/<repo>.git
```

Keep a fork in sync with its upstream:

```bash
gh repo sync Select-Technology-US/<repo> --source <upstream-owner>/<repo>
```

> **Legend:** each entry links to **our fork** first; `↗ upstream` points to the original project. Entries tagged `↗ external` are tracked but **not forked** into the org yet.

---

## 📂 Browse the index

- [🤖 AI Agent Frameworks & Harnesses](#-ai-agent-frameworks--harnesses)
- [🧑‍💻 AI Coding Agents & Dev Workflow](#-ai-coding-agents--dev-workflow)
- [🧩 Agent Skills & Plugins](#-agent-skills--plugins)
- [📈 LLM Observability & AI Data](#-llm-observability--ai-data)
- [📋 Project Management & Knowledge Base](#-project-management--knowledge-base)
- [📝 Forms & Schema-driven UI](#-forms--schema-driven-ui)
- [🏗️ Infrastructure, Storage & Ops](#️-infrastructure-storage--ops)
- [🎨 Creative Tools — storytold / ArtCraft](#-creative-tools--storytold--artcraft)
- [🛠️ Creative Tools — Libraries & Launchers](#️-creative-tools--libraries--launchers)

### 🤖 AI Agent Frameworks & Harnesses

*Runtimes and harnesses for building, hosting and governing autonomous agents.*

*   [🧠 deepagents](https://github.com/Select-Technology-US/deepagents) <sub>↗ [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents)</sub> - Batteries-included agent harness (Python) with planning, sub-agents and a virtual filesystem. `Python` `MIT`
*   [🧠 deepagentsjs](https://github.com/Select-Technology-US/deepagentsjs) <sub>↗ [langchain-ai/deepagentsjs](https://github.com/langchain-ai/deepagentsjs)</sub> - The same batteries-included agent harness for TypeScript/JS. `TypeScript` `MIT`
*   [🦀 goclaw](https://github.com/Select-Technology-US/goclaw) <sub>↗ [nextlevelbuilder/goclaw](https://github.com/nextlevelbuilder/goclaw)</sub> - OpenClaw rebuilt in Go with multi-tenant isolation, 5-layer security and native concurrency — deploy agent teams at scale. `Go`
*   [🖥️ OpenBot](https://github.com/Select-Technology-US/OpenBot) <sub>↗ [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)</sub> - Open-source AI coworkers, each with its own browser, files and tools; every action is approved before and recorded after. Bring any AG-UI agent. `TypeScript` `MIT`
*   [🧬 gbrain](https://github.com/Select-Technology-US/gbrain) <sub>↗ [garrytan/gbrain](https://github.com/garrytan/gbrain)</sub> - Opinionated "brain" (memory + context layer) for OpenClaw / Hermes agents. `TypeScript` `MIT`

### 🧑‍💻 AI Coding Agents & Dev Workflow

*Tools that orchestrate coding agents and bring structure to AI-assisted software delivery.*

*   [🐋 orca](https://github.com/Select-Technology-US/orca) <sub>↗ [stablyai/orca](https://github.com/stablyai/orca)</sub> - Run a fleet of coding agents (Claude Code, Codex, …) on your own subscription across desktop, mobile and remote runtimes. `TypeScript` `MIT`
*   [🎛️ ai-devkit](https://github.com/Select-Technology-US/ai-devkit) <sub>↗ [codeaholicguy/ai-devkit](https://github.com/codeaholicguy/ai-devkit)</sub> - Control plane for AI coding agents. `TypeScript` `Apache-2.0`
*   [⚡ superpowers](https://github.com/Select-Technology-US/superpowers) <sub>↗ [obra/superpowers](https://github.com/obra/superpowers)</sub> - Agentic skills framework and software-development methodology for coding agents. `Shell` `MIT`
*   [📐 OpenSpec](https://github.com/Select-Technology-US/OpenSpec) <sub>↗ [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)</sub> - Spec-driven development for AI coding assistants. `TypeScript` `MIT`
*   [💡 openidea](https://github.com/Select-Technology-US/openidea) <sub>↗ [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)</sub> - "The IDE you know, rebuilt in Rust" — IntelliJ-style keymap, tool windows and search-everywhere, with debugging, Git, terminal, DB and HTTP client for 60+ languages. `Apache-2.0`

### 🧩 Agent Skills & Plugins

*Drop-in skills, commands and plugins that give agents domain expertise.*

*   [🎨 ui-ux-pro-max-skill](https://github.com/Select-Technology-US/ui-ux-pro-max-skill) <sub>↗ [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)</sub> - AI skill providing design intelligence for professional UI/UX across platforms. `Python` `MIT`
*   [📦 pm-skills](https://github.com/Select-Technology-US/pm-skills) <sub>↗ [phuryn/pm-skills](https://github.com/phuryn/pm-skills)</sub> - Marketplace of 100+ agentic skills, commands and plugins for product management, from discovery to growth. `MIT`

### 📈 LLM Observability & AI Data

*Tracing, evals and natural-language access to data.*

*   [🔭 langfuse](https://github.com/Select-Technology-US/langfuse) <sub>↗ [langfuse/langfuse](https://github.com/langfuse/langfuse)</sub> - Open-source AI engineering platform: gateway, agent observability, evals and prompt management on OpenTelemetry. `TypeScript`
*   [🐘 pg-jev](https://github.com/Select-Technology-US/pg-jev) <sub>↗ [realZachi/pg-jev](https://github.com/realZachi/pg-jev)</sub> - PostgreSQL extension to ask your tables questions in plain language. `Shell`

### 📋 Project Management & Knowledge Base

*Self-hostable alternatives to Jira, Linear, Confluence and Notion.*

*   [✈️ plane](https://github.com/Select-Technology-US/plane) <sub>↗ [makeplane/plane](https://github.com/makeplane/plane)</sub> - Open-source project management — tasks, sprints, docs and triage; alternative to Jira, Linear, Monday and ClickUp. `TypeScript` `AGPL-3.0`
*   [📚 docmost](https://github.com/Select-Technology-US/docmost) <sub>↗ [docmost/docmost](https://github.com/docmost/docmost)</sub> - Collaborative wiki and documentation software; alternative to Confluence and Notion. `TypeScript` `AGPL-3.0`

### 📝 Forms & Schema-driven UI

*Build and render forms from JSON definitions — used across our admin/TTHC workflows.*

*   [🧾 react-jsonschema-form](https://github.com/Select-Technology-US/react-jsonschema-form) <sub>↗ [rjsf-team/react-jsonschema-form](https://github.com/rjsf-team/react-jsonschema-form)</sub> - React component for building web forms from JSON Schema. `TypeScript` `Apache-2.0`
*   [🗂️ form-js](https://github.com/Select-Technology-US/form-js) <sub>↗ [bpmn-io/form-js](https://github.com/bpmn-io/form-js)</sub> - View and visually edit JSON-based forms (bpmn.io). `JavaScript`

### 🏗️ Infrastructure, Storage & Ops

*Storage backends and server management.*

*   [🌿 seaweedfs](https://github.com/Select-Technology-US/seaweedfs) <sub>↗ [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs)</sub> - Distributed storage: S3 object store, filer/FUSE, Iceberg table buckets and Lance vector buckets. `Go` `Apache-2.0`
*   [🖧 aaPanel](https://github.com/Select-Technology-US/aaPanel) <sub>↗ [aaPanel/aaPanel](https://github.com/aaPanel/aaPanel)</sub> - Simple but powerful web-based server control panel. `JavaScript`

### 🎨 Creative Tools — storytold / ArtCraft

*[storytold](https://github.com/storytold) — open-source tools and models for makers, builders and creatives, written from scratch in Rust. Tracked externally, not forked.*

*   [🖌️ artcraft](https://github.com/storytold/artcraft) <sub>↗ external</sub> - Crafting engine for artists, designers and filmmakers. `Rust`
*   [📷 photocraft](https://github.com/storytold/photocraft) <sub>↗ external</sub> - Open-source photo editor written from scratch in pure Rust. `Rust`
*   [🌅 lightcraft](https://github.com/storytold/lightcraft) <sub>↗ external</sub> - Non-destructive photo editor in pure Rust. `Rust`
*   [🎬 filmcraft](https://github.com/storytold/filmcraft) <sub>↗ external</sub> - Nonlinear video editor in pure Rust. `Rust`
*   [✨ effectcraft](https://github.com/storytold/effectcraft) <sub>↗ external</sub> - Motion graphics and compositing tool in pure Rust. `Rust`
*   [✒️ vectorcraft](https://github.com/storytold/vectorcraft) <sub>↗ external</sub> - Vector art tool written from scratch in pure Rust. `Rust`
*   [🧱 texturecraft](https://github.com/storytold/texturecraft) <sub>↗ external</sub> - 3D texture painting workflow in pure Rust. `Rust`
*   [📐 figcraft](https://github.com/storytold/figcraft) <sub>↗ external</sub> - Interface design and prototyping; clean-room reimplementation of collaborative design workflows. `Rust`

### 🛠️ Creative Tools — Libraries & Launchers

*Shared plumbing, services and learning material behind the Craft apps.*

*   [📖 craft-anything](https://github.com/storytold/craft-anything) <sub>↗ external</sub> - Learn how software works and craft your own. `Rust`
*   [🧰 craft-libs](https://github.com/storytold/craft-libs) <sub>↗ external</sub> - Rust libraries shared by the Craft apps. `Rust`
*   [🚀 craft-launcher](https://github.com/storytold/craft-launcher) <sub>↗ external</sub> - The Craft app launcher. `Rust`
*   [🌐 artcraft-services](https://github.com/storytold/artcraft-services) <sub>↗ external</sub> - ArtCraft backend and web frontend. `Rust`
*   [🤖 autocraft](https://github.com/storytold/autocraft) <sub>↗ external</sub> - TypeScript project in the Craft family (no upstream description yet). `TypeScript`

---

<div align="center">

**Found something worth tracking? [Add it](CONTRIBUTING.md) — fork into the org, then add one line here and one entry in [`repos.yaml`](repos.yaml).**

<sub>Index content is CC0. Each linked project keeps its own license — check upstream before reuse.</sub>

</div>
