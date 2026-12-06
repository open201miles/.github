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

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted</sub>
