<p align="center">
  <img src="assets/open201miles-org_v2.png" width="100%" alt="open201miles banner: nautical chart with mile lines 12, 200, 201 and 14 module buoys">
</p>

# open201miles

**open201miles is an ecosystem for personal assistance by LLMs — provider-agnostic, with native handling of local models.**

*[Deutsch](#deutsch)*

> **Ecosystem home (formerly `ellmos`).** On 2026-12-06 the public repositories consolidated
> under `open201miles` (with [open201miles.github.io](https://open201miles.github.io) live and the
> legacy core joining last as `mile200`).

---

## Built from bundles

open201miles is not one monolithic program. The assistant it builds, **mile201**, is put together
from **bundles**: recipes that say which modules, skills and agent access form a working unit,
what each part provides and needs, and which alternatives were weighed. The installer reads the
recipes, checks every component against a SHA-256 pin, and places it in a local installation that
can be rolled back exactly.

On 2026-12-06 the public recipe catalogue held **13 bundles with 60 component slots** in two rings:

| Ring | Bundles | What it adds |
|---|---|---|
| **1 — Functional core** | Working Memory · Memory & Human Context · Agents · Coordination Choice · Knowledge | The smallest set that adds up to a working assistant: short- and long-term memory, access to agents, selection knowledge, and a way to acquire knowledge. |
| **2 — Breadth** | Document Handler · Media Production · Daily Life · Voice & Media Assist · Health Assist · Finance Assist · Briefing · Knowledge Search Choice | Subject areas and everyday help on top of the core. |

**Local models are part of the core, not an add-on.** The Agents bundle covers local companions
as well as commercial providers, subscriptions and API access, and the
[resource layer](https://github.com/open201miles/201miles-resources) distributes memory and
schedules local model runtimes on the machine they run on.

## Install a stage

| Stage | What you get | How | Status |
|---|---|---|---|
| **Core** | Ring 1 | `--ring 1` | Runs end to end on the maintainers' machines; no tagged release yet |
| **Breadth** | Rings 1 and 2 | `--ring all` | as above |
| **marker** | The recommended stage, as a single bundle for the installer | — | In preparation |
| **Guided installers** | Setup for Windows, macOS and Linux | — | Planned |

Nothing is written unless you pass `--apply`. A hash mismatch stops the run before the first
write, and every change is logged so that it can be undone in reverse order.

```bash
git clone https://github.com/open201miles/201miles-adaptive-installer.git
git clone https://github.com/open201miles/201miles-bundles.git
cd 201miles-adaptive-installer && pip install -e .

python tools/ocean_dev.py --bundles-root ../201miles-bundles --ring 1           # plan only, writes nothing
python tools/ocean_dev.py --bundles-root ../201miles-bundles --ring 1 --apply   # install into a sandboxed workspace
python tools/ocean_dev.py --rollback <workspace>/ocean-dev.activation-log.json
```

## Tailored stacks for each use

A **stack** is the core plus the bundles one purpose needs. The installer takes it as one complete
composition (`--system-manifest`).

| Use | Stack |
|---|---|
| Producing, cleaning, anonymising and filing documents | Core + Document Handler |
| Media editing and production | Core + Media Production |
| Household and everyday orientation | Core + Daily Life |
| Speaking instead of typing, personal media shelf | Core + Voice & Media Assist |
| Appointments, documents and records around health | Core + Health Assist |
| Personal overview of money and insurance | Core + Finance Assist |
| Preparing for a conversation, an appointment or a decision | Core + Briefing |
| Research and knowledge work | Core + Knowledge Search Choice |

## Repositories

| | Role |
|---|---|
| [mile201](https://github.com/open201miles/mile201) | Ecosystem entry point and architecture overview |
| [Recipes](https://github.com/open201miles/201miles-bundles) | Bundle manifests, catalogue and composition knowledge |
| [Installer](https://github.com/open201miles/201miles-adaptive-installer) | Resolve, verify, fetch, place, activate, roll back |
| [Resources](https://github.com/open201miles/201miles-resources) | Memory distribution and runtime scheduling for local models |
| [System GUI](https://github.com/open201miles/201miles-universal-gui) | One shared interface for the assistant |
| [Tray](https://github.com/open201miles/201miles-tray) | Pluggable system tray and desktop control client |
| [Skills](https://github.com/open201miles/skills) | Portable `SKILL.md` library for agent workflows |
| [Task Master](https://github.com/open201miles/task-master) | Deterministic backlog & task selector for LLM agents |
| [Ecosystem Maps](https://open201miles.github.io) | Live interactive maps (`open201miles.github.io`) |

## All public repositories

<details>
<summary>82 repositories, as of 2026-12-28</summary>

| Repository | What it does |
|---|---|
| [201miles-adaptive-installer](https://github.com/open201miles/201miles-adaptive-installer) | Puts together your own stack from building blocks and installs it. |
| [201miles-agent-bridge](https://github.com/open201miles/201miles-agent-bridge) | Connects AI assistants from different providers. |
| [201miles-bundles](https://github.com/open201miles/201miles-bundles) | Blueprints: which building blocks together fulfil a task. |
| [201miles-chat](https://github.com/open201miles/201miles-chat) | Chats with different AI models. |
| [201miles-delegation-authority](https://github.com/open201miles/201miles-delegation-authority) | Governs who is allowed to pass tasks on (experimental). |
| [201miles-homecontrol](https://github.com/open201miles/201miles-homecontrol) | Controls a FritzBox. Home Assistant, Matter and MQTT are only prepared so far. |
| [201miles-operator-console](https://github.com/open201miles/201miles-operator-console) | Control panel for the 201miles system. |
| [201miles-plugins](https://github.com/open201miles/201miles-plugins) | Extensions for Claude Code. |
| [201miles-resources](https://github.com/open201miles/201miles-resources) | Allocates RAM to AI models. |
| [201miles-robotics](https://github.com/open201miles/201miles-robotics) | Safety framework for controlling robots, so far in simulation only. |
| [201miles-roshambo](https://github.com/open201miles/201miles-roshambo) | Makes sure that several AI assistants don't get in each other's way: each task goes to exactly one. |
| [201miles-scheduler](https://github.com/open201miles/201miles-scheduler) | Runs tasks on a schedule. |
| [201miles-sensation](https://github.com/open201miles/201miles-sensation) | Permission rules for camera and microphone use. It does not record anything itself. |
| [201miles-stack](https://github.com/open201miles/201miles-stack) | Your own AI server for home or business. |
| [201miles-talk](https://github.com/open201miles/201miles-talk) | Conversation logic for a voice assistant. No audio input or output yet. |
| [201miles-tests](https://github.com/open201miles/201miles-tests) | Tests AI systems. |
| [201miles-tray](https://github.com/open201miles/201miles-tray) | Notification area icon for the 201miles system. |
| [201miles-universal-gui](https://github.com/open201miles/201miles-universal-gui) | Shared user interface for the 201miles system. |
| [201miles-voice-io](https://github.com/open201miles/201miles-voice-io) | Voice input, voice output and wake word. |
| [accounts-core](https://github.com/open201miles/accounts-core) | Calculation core for bank accounts and balances. |
| [agent-launcher](https://github.com/open201miles/agent-launcher) | Starts and controls AI assistants from different providers. |
| [agent-ops-stack](https://github.com/open201miles/agent-ops-stack) | Fetches a set of operational building blocks for AI assistants. |
| [agents-heart](https://github.com/open201miles/agents-heart) | Roles and task allocation for AI assistants. |
| [ai-media-editor](https://github.com/open201miles/ai-media-editor) | Edits videos and podcasts based on the spoken text. |
| [anonymizer](https://github.com/open201miles/anonymizer) | Replaces names and personal details in documents with placeholders. |
| [assistant-core](https://github.com/open201miles/assistant-core) | Jobs and notifications for assistance systems. |
| [blender-use-mcp](https://github.com/open201miles/blender-use-mcp) | Checks 3D models in Blender automatically. |
| [build-your-users-mind](https://github.com/open201miles/build-your-users-mind) | Learns from earlier conversations how someone decides and what they prefer. |
| [clatcher-mcp](https://github.com/open201miles/clatcher-mcp) | Repairs damaged files, character encodings and formats for AI assistants. |
| [claude-bridge](https://github.com/open201miles/claude-bridge) | Controls Claude Code from within programs (unofficial). |
| [clip-storyboard-director](https://github.com/open201miles/clip-storyboard-director) | Plans scenes for AI videos. |
| [clirec](https://github.com/open201miles/clirec) | Records user interface workflows in a readable form. |
| [clutch](https://github.com/open201miles/clutch) | Chooses the right AI model for each task. |
| [codecommander-mcp](https://github.com/open201miles/codecommander-mcp) | Helps AI assistants edit Python code. |
| [coma](https://github.com/open201miles/coma) | Starts AI assistants and logs their runs. |
| [compare-race](https://github.com/open201miles/compare-race) | Puts the same question to several AI models and compares the answers. |
| [condition-gates](https://github.com/open201miles/condition-gates) | Blocks a step until there is proof that its condition is met. |
| [connectors](https://github.com/open201miles/connectors) | Connects AI assistants with Telegram, WhatsApp and other services. |
| [controlcenter-mcp](https://github.com/open201miles/controlcenter-mcp) | Control centre for the tools of AI assistants. |
| [decision-clicker](https://github.com/open201miles/decision-clicker) | Make decisions step by step, record them and take them back. |
| [direct-beam](https://github.com/open201miles/direct-beam) | Sends messages between computers. |
| [doc-keeper](https://github.com/open201miles/doc-keeper) | Automated documentation upkeep: compares instructions with the program and shows what no longer matches. |
| [doc-services](https://github.com/open201miles/doc-services) | Extracts text from documents, with text recognition and a data protection check. |
| [file-collect-sort-action](https://github.com/open201miles/file-collect-sort-action) | Collects and sorts files according to fixed rules. |
| [filecommander-mcp](https://github.com/open201miles/filecommander-mcp) | Gives AI assistants access to files. In safe mode, deleted items end up in the bin. |
| [gardener](https://github.com/open201miles/gardener) | Finds knowledge again that is spread across many sources. |
| [grounding-seed](https://github.com/open201miles/grounding-seed) | Template for standalone building blocks. |
| [homebase-mcp](https://github.com/open201miles/homebase-mcp) | Memory and administration for AI assistants. |
| [hook-master](https://github.com/open201miles/hook-master) | Manages triggers for AI assistants. |
| [lock-master](https://github.com/open201miles/lock-master) | Lets AI assistants signal which files they are working on. |
| [marblerun](https://github.com/open201miles/marblerun) | Runs AI tasks one after another. |
| [memoryhooker](https://github.com/open201miles/memoryhooker) | Reminds AI assistants of earlier knowledge at the right moment. |
| [mile201](https://github.com/open201miles/mile201) | The main project of open201miles: organises AI assistants on your own computer. |
| [n8n-manager-mcp](https://github.com/open201miles/n8n-manager-mcp) | Manages automated workflows in n8n through an AI assistant. |
| [n8n-workflow-manager](https://github.com/open201miles/n8n-workflow-manager) | Manages automated workflows in n8n and keeps earlier versions. |
| [open-compute](https://github.com/open201miles/open-compute) | Lets AI models operate a computer: read the screen, click, type. |
| [open-compute-mcp](https://github.com/open201miles/open-compute-mcp) | Connects open-compute to AI programs. |
| [open201miles.github.io](https://github.com/open201miles/open201miles.github.io) | Interactive map of all building blocks, with stack generator. |
| [pasta-press](https://github.com/open201miles/pasta-press) | Revises and translates texts with AI on your own computer. |
| [policy-registry](https://github.com/open201miles/policy-registry) | Directory for rules and decisions. |
| [project-docs-template](https://github.com/open201miles/project-docs-template) | Template for project documents that people and AI understand. |
| [prompt-evidence-collector](https://github.com/open201miles/prompt-evidence-collector) | Stores prompts and workflow evidence locally and hands out only hash receipts. |
| [prompt-listener](https://github.com/open201miles/prompt-listener) | Analyses conversations with AI. |
| [rechtsabteilung](https://github.com/open201miles/rechtsabteilung) | Picks out legal provisions relevant to a question, with their source. Does not replace legal advice. |
| [report-forge](https://github.com/open201miles/report-forge) | Builds reports from source documents into a Word template. |
| [servercommander-mcp](https://github.com/open201miles/servercommander-mcp) | Checks servers and analyses logs. |
| [session-checkpoint](https://github.com/open201miles/session-checkpoint) | Saves intermediate states. |
| [skills](https://github.com/open201miles/skills) | Collection of work instructions that AI assistants use to carry out recurring tasks. |
| [source-resolver](https://github.com/open201miles/source-resolver) | Finds the right source for rules. |
| [sqlite-transit-sync](https://github.com/open201miles/sqlite-transit-sync) | Synchronises SQLite databases between computers. |
| [stacks](https://github.com/open201miles/stacks) | Overview of the combinations. |
| [steuer-assistent](https://github.com/open201miles/steuer-assistent) | Collection sheet for receipts and work-related expenses. Does not replace tax advice. |
| [swarm_ai](https://github.com/open201miles/swarm_ai) | Lets several AI assistants work together. |
| [system-auditor](https://github.com/open201miles/system-auditor) | Checks computers and summarises the findings. |
| [system-explorer](https://github.com/open201miles/system-explorer) | Draws maps of software systems. |
| [system-gap-master](https://github.com/open201miles/system-gap-master) | Synchronises several computers with AI assistants. |
| [task-master](https://github.com/open201miles/task-master) | Records open tasks and picks the next one. |
| [ticket-master](https://github.com/open201miles/ticket-master) | Takes in requests and bugs and hands them out as tasks. |
| [usmc](https://github.com/open201miles/usmc) | Shared memory for several AI assistants. |
| [web-scraper](https://github.com/open201miles/web-scraper) | Reads the content of web pages. |
| [workflowhooker](https://github.com/open201miles/workflowhooker) | Checks work steps before an AI assistant finishes a task. |
| [worksheet-generator](https://github.com/open201miles/worksheet-generator) | Creates adapted worksheets for teaching and therapy. |

</details>

## Sister organisations

- **[13upto200](https://github.com/13upto200):** standalone file, document, and developer utilities by the same developer, usable alongside `open201miles` without depending on the assistant core.
- **[within12miles](https://github.com/within12miles):** commercial & proprietary software products (private repositories only).

---

## Deutsch

**open201miles ist ein Ökosystem für persönliche Assistenz von LLMs, anbieterübergreifend, mit
nativem Umgang mit lokalen Modellen.**

Der Assistent **mile201** entsteht aus **Bundles**: Rezepten, die festlegen, welche Module,
Skills und Agentenzugänge zusammen eine Einheit bilden. Der Installer prüft jede Komponente gegen
einen SHA-256-Pin, installiert lokal und kann jede Änderung exakt zurückrollen. Installiert wird in
**Ausbaustufen**: Kern (Ring 1), Breite (Ring 1 und 2) und künftig die empfohlene Stufe
**marker**. Für einzelne Einsatzzwecke gibt es **maßgeschneiderte Stacks**, also den Kern plus die
Bundles, die der Zweck braucht. Der Kernbestand liegt seit dem 2026-12-06 hier in `open201miles`
(ehemals `ellmos`, interaktive Übersicht unter [open201miles.github.io](https://open201miles.github.io));
der ältere Kern folgt als `mile200`. Eigenständige Datei-, Dokument- und Entwicklerwerkzeuge liegen
nebenan unter [13upto200](https://github.com/13upto200), kommerzielle Produkte privat unter
[within12miles](https://github.com/within12miles).

Die Liste aller 82 öffentlichen Projekte steht auf Englisch weiter oben unter
[All public repositories](#all-public-repositories).

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>
