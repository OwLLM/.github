<div align="center">

<img src="https://raw.githubusercontent.com/OwLLM/owllm/main/assets/OWLLM_Hero.png" alt="OWLLM" width="360" />

# OwLLM · Build your own AI team

**OWLLM means Orchestrated Workflow for Large Language Models.**

**Run a model on your GPU. Put agents to work on your laptop. Check the result before you ship.**

OwLLM is a free, local-first AI workstation for Windows, macOS and Linux. Mix local GGUF models, cloud APIs and supported subscriptions on one team. Give each agent a role, a set of tools and a project it can remember.

[**Try the guided demo**](https://owllm.app/#tour) · [**★ Star OwLLM on GitHub**](https://github.com/OwLLM/owllm) · [**MCP trial results**](https://github.com/OwLLM/owllm#mcp-trial)

[![Latest release](https://img.shields.io/github/v/release/OwLLM/owllm?display_name=tag&sort=semver&style=for-the-badge&label=Latest&color=3ec5d8)](https://github.com/OwLLM/owllm/releases/latest)
[![Windows, Linux, macOS](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-shipping-2ea043?style=for-the-badge)](#download-owllm)
[![Local + cloud + subscriptions](https://img.shields.io/badge/models-local%20%2B%20cloud%20%2B%20subscriptions-8957e5?style=for-the-badge)](#bring-the-model-that-fits-the-job)
[![License](https://img.shields.io/badge/license-proprietary-f0883e?style=for-the-badge)](#license)

[**Download**](#download-owllm) ·
[**Meet your companion**](#meet-your-companion) ·
[**See the workstation**](#see-the-workstation) ·
[**Why it is different**](#the-killer-idea-place-each-part-where-it-belongs) ·
[**Compare**](#owllm-vs-vs-code-vs-openclaw)

</div>

---

## Download OWLLM

<!-- owllm:downloads -->
<!-- Generated from owllm-desktop/scripts/download-targets.mjs by
     owllm-desktop/scripts/sync-readme-downloads.mjs. Edit that table, not this block. -->

<table align="center">
<tr>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.exe"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/windows-card.svg?v=5" width="200" alt="Download OwLLM for Windows" /></a>
<br />
<sub><b><code>OwLLM.Desktop.Setup.exe</code></b><br />Installer (.exe) · Intel / AMD 64-bit · updates itself</sub>
</td>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.AppImage"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/linux-card.svg?v=5" width="200" alt="Download OwLLM for Linux" /></a>
<br />
<sub><b><code>OwLLM.Desktop.AppImage</code></b><br />AppImage · Intel / AMD 64-bit · updates itself</sub>
</td>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.dmg"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/macos-card.svg?v=5" width="200" alt="Download OwLLM for macOS" /></a>
<br />
<sub><b><code>OwLLM.Desktop.Setup.dmg</code></b><br />Disk image (.dmg) · Apple Silicon + Intel · updates itself</sub>
</td>
</tr>
</table>

<div align="center">

**Linux on ARM64** — NVIDIA Jetson / Thor, Raspberry Pi, ARM servers: [OwLLM.Desktop.aarch64.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.AppImage)

</div>

<details>
<summary><b>⬇️ All 9 downloads</b> — every OS, both architectures, <code>.deb</code> / <code>.rpm</code> / portable Windows (6 more than the cards above)</summary>

**Windows**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Windows 10 / 11 — Intel or AMD 64-bit ⭐ | Installer (.exe) | [OwLLM.Desktop.Setup.exe](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.exe) | yes |
| Windows — portable, no installation | Portable (.exe) | [OwLLM-Desktop-portable-x86_64-pc-windows-msvc.exe](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM-Desktop-portable-x86_64-pc-windows-msvc.exe) | no — reinstall to update |

**macOS**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| macOS — Apple Silicon and Intel ⭐ | Disk image (.dmg) | [OwLLM.Desktop.Setup.dmg](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.dmg) | yes |

**Linux — Intel / AMD 64-bit**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Any Linux — Intel or AMD 64-bit ⭐ | AppImage | [OwLLM.Desktop.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.AppImage) | yes |
| Ubuntu / Debian — Intel or AMD 64-bit | Package (.deb) | [OwLLM.Desktop.deb](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.deb) | no — reinstall to update |
| Fedora / RHEL / openSUSE — Intel or AMD 64-bit | Package (.rpm) | [OwLLM.Desktop.x86_64.rpm](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.x86_64.rpm) | no — reinstall to update |

**Linux — ARM64**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Any Linux on ARM64 — NVIDIA Jetson / Thor, Raspberry Pi, ARM servers ⭐ | AppImage | [OwLLM.Desktop.aarch64.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.AppImage) | yes |
| Ubuntu / Debian on ARM64 | Package (.deb) | [OwLLM.Desktop.arm64.deb](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.arm64.deb) | no — reinstall to update |
| Fedora / RHEL on ARM64 | Package (.rpm) | [OwLLM.Desktop.aarch64.rpm](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.rpm) | no — reinstall to update |

⭐ = pick this one if you are unsure. On Linux the **AppImage** is starred because it is the only
Linux package the in-app updater can replace by itself; `.deb` and `.rpm` installs have to be
re-downloaded to update.

</details>

<div align="center">

**Same list as a page:** [DOWNLOAD.md](https://github.com/OwLLM/owllm/blob/main/DOWNLOAD.md) · [Linux install guide](https://github.com/OwLLM/owllm/blob/main/INSTALL_LINUX.md) · [release notes and checksums](https://github.com/OwLLM/owllm/releases/latest)

Every link above is permanent — it resolves to the newest release at the moment you click it, so it never needs updating when a release ships.

</div>

<!-- /owllm:downloads -->

The installer is the workstation shell. Runtime modules are selected for the
machine instead of bundling every engine into every download. Windows x64,
Linux x86-64 and ARM64, and a universal macOS build (Apple Silicon + Intel)
have stable release packages; Lima isolation on macOS and bubblewrap isolation
on Linux remain **beta**.

---

## From a click to a checked change

Select a control in a supported React project with **GUI Builder**. Ask your agent to make it wider. Adjust the layout by hand, inspect the diff and run your project’s tests. Save the control to your personal library for the next project.

[![A GPU workstation serves a local model to agents running on a laptop](https://raw.githubusercontent.com/OwLLM/owllm/main/assets/owllm-workflow.svg)](https://owllm.app/solutions/local-llm-app/)

### What we measured with one local model

In a **development trial** on Gemma 4 E4B, a read-only script with a prompt hint found the longest of 12 synthetic files in **2 model rounds instead of 13**. Total prompt tokens fell from 181,900 to 20,082. A separate MCP discovery test reduced the first prompt from 15,882 to 9,520 tokens while increasing average rounds from 1.1 to 2.4. That test used real tool definitions and simulated replies.

[See the setup, limits and results](https://github.com/OwLLM/owllm#mcp-trial) · [Download the trial data](https://raw.githubusercontent.com/OwLLM/owllm/main/assets/mcp-trial.json)

<a id="meet-your-companion"></a>

## 🦉 Meet your companion — your front door to OwLLM

**Pick a face. Choose a voice. Put your AI to work.**

Your companion brings conversation and action together: type a request, dictate it
with the microphone, hear a reply, and stay close to the project you are working on.
Choose a bundled character, model and voice, adjust sound and motion, and keep the
resizable companion beside your work.

With a supported model/provider path, the companion can navigate the app, create
and update projects, and start an agent run. It can explain the workspace and
summarize project replies aloud. Attach documents, audio or images; image
understanding depends on the selected model.

Connect **Telegram, WhatsApp, Discord, Slack, Email or LINE** and let your chosen
companion answer through the bridges you enable. One familiar character, across
your desktop and connected conversations.

### 🎨 Build your own companion — planned

**Your character. Your personality. Your way of working.**

Today you can choose from the bundled companions and customize their model,
voice and behaviour settings. The next step is a creator workflow for making
your own companion and sharing it through the marketplace. **Custom character
creation and companion publishing are planned; they are not available in the
current character picker.**

## 🎮 Play — give your work a world

Watch agent activity come alive in an animated workspace: agents move, speak
and react to the same events that drive real runs. Completed runs populate a
quest board and earn XP. Explore themed rooms, or try the labelled demo to
see the world in motion.

The **World Map** adds fleet presence, community conversation and a Solar-System
explorer. These playful surfaces are experimental; the standalone character
editor and model arena remain planned. The working projects, models and agents
are the same ones you use elsewhere in OwLLM.

## Why OWLLM exists

The AI landscape is split into excellent but separate products:

- Editors help a coding agent change a repository.
- Self-hosted gateways put an assistant in chat applications.
- Local-model tools download and serve models.
- Training tools adapt models.
- Remote-control tools operate other computers.

OWLLM is the connective tissue. It treats the **model**, **agent runtime**,
**tools**, **project memory**, **verification**, and **machines** as parts of one
system. A local model and a cloud subscription can sit in the same team. A GPU
workstation can serve the model while a safer machine runs the agents. A
browser specialist can test the site while a critic checks the implementation
and a rule-based publisher refuses to ship a failing build.

This is not “chat with more buttons.” It is a desktop control plane for doing
work with models.

---

## The killer idea: place each part where it belongs

Most AI applications assume the model, agent, tools, and files all live in the
same place. OWLLM separates them deliberately.

| Layer | Put it where it makes sense |
|---|---|
| **Model** | A local GGUF on this computer, an API, a supported CLI subscription, an OpenAI-compatible server, or a model offered by another paired OWLLM device. |
| **Agent** | One focused coding page, a private worktree, a coordinated team, an OS-level sandbox, or another machine. |
| **Tools** | Files, Git, terminal, MCP servers, the OWLLM browser, messaging bridges, paired devices, or approved KVM hardware. |
| **Control** | Project rules, role-specific permissions, live steering, Notebook steps, memory, and explicit approval boundaries. |
| **Proof** | A real verification command, a critic verdict, visible diffs, and a deterministic publisher. |

### Split the brains from the GPU

Run native GPU inference on the strongest machine and run tool-using agents
somewhere safer. OWLLM can expose its inference server over an
OpenAI-compatible endpoint and let another installation use that model. Network
serving is opt-in and key-protected; because the transport is plain HTTP, it is
for a trusted LAN, VPN, or tunnel—not the open internet.

### One project, different models

Each role can use the model appropriate to its job: a fast local GGUF for
routine work, a reasoning API for architecture, a CLI subscription for coding,
or a remote GPU for a larger model. Local and cloud models are peers in the
same picker and run view; selecting a cloud model is the point at which that
provider receives the prompt.

### The tools follow the agent

Local GGUF agents use native structured tool calling. API agents and supported
subscription CLIs share the same project surface. OWLLM-only capabilities such
as the browser are exposed through its authenticated, loopback MCP gateway
where the provider path supports it.

---

## See the workstation

### Coding is a command center, not a chat sidebar

<img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-coding.png?v=1" alt="OWLLM Coding command center with GitHub projects, local actions, and persistent conversations" width="100%" />

Open or import a repository, create parallel pages, keep each active task in its
own branch and worktree, and bring project rules, Notebook steps, memory,
terminal, files, browser, diffs, and verification into the same workspace.
“Normal chat” is still available when no project is needed.

### Build the team visually

<table>
<tr>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-team-studio.png?v=1" alt="OWLLM Team Studio with Code Operator, Research Lab, and Chief of Staff workflows" width="100%" />
</td>
<td width="50%" valign="top">
<img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-model-workshop.png?v=1" alt="OWLLM local model workshop with hardware-aware model fit ratings" width="100%" />
</td>
</tr>
<tr>
<td valign="top">
<strong>Team Studio.</strong> Start from job-shaped workflows such as Code
Operator, Research Lab, and Chief of Staff. Inspect the roles, handoffs, skills,
and required MCP packs before a run.
</td>
<td valign="top">
<strong>Model Workshop.</strong> Browse models with fit ratings based on the
selected hardware, download compatible artifacts, build datasets, train
adapters, and export practical GGUF variants.
</td>
</tr>
</table>

These are captures of the shipping desktop application, not design mockups.

---

## Coding: from request to verified change

OWLLM’s Coding surface is designed for long-running, tool-using work:

1. **Start from a project.** Create a repository, open a local folder, or choose
   from the repositories of the connected GitHub account.
2. **Isolate the task.** Each coding page can work in a private Git worktree and
   branch. Parallel pages do not have to edit the same checkout.
3. **Give the agent durable context.** Project rules define the non-negotiable
   constraints. Memory stores reusable facts separately from the recent
   worklog. The Notebook turns rough notes into feedable next steps.
4. **Watch real work.** Files, terminal output, tool calls, plans, diffs, and
   browser activity remain inspectable. Mid-run messages steer the active job
   instead of disappearing into the next turn.
5. **Add independent pressure.** A second agent can work beside the coder, or
   Solo-Loop can move through **Coder → Critic → Publisher**.
6. **Define “done.”** The Verification Gate executes the repository’s actual
   command. A model saying “tests pass” is not a pass.
7. **Ship deterministically.** With project release settings configured, the
   Publisher can synchronize, version, build, sign, publish, and verify the
   updater from rule-based host code.

The editor remains yours. Use OWLLM beside VS Code, JetBrains, or another editor
when you want a dedicated agent control plane around the repository rather than
another editor window.

---

## Agent teams that show their work

An OWLLM team is not a group chat with role names. It is an execution graph:
roles have tool scopes, skills, memory, model assignments, and allowed
handoffs. The orchestrator can delegate to specialists in parallel, then
integrate their results. The run view shows which agent acted, what it called,
what it wrote, and what verdict it reached.

Built-in starting points cover software, research, personal operations, data,
content, and web automation. Teams can be edited or assembled from a brief.
Personal agent profiles and rule cards let the user carry a preferred role,
constraints, and workflow between projects without mixing private project
memory into the exported profile.

For smaller jobs, Solo-Loop keeps the control structure but removes the team
ceremony: one implementer, one critic, and one publisher.

---

## The model workshop is part of the product

OWLLM does not merely connect to a local server. It owns the practical model
lifecycle:

- **Discover:** Hugging Face search, curated recommendations, and hardware-aware
  fit ratings.
- **Run:** GGUF inference through `llama.cpp`, automatic server lifecycle,
  context sizing, and compatible vision projectors.
- **Compare:** local, API, and subscription models in a multi-column
  playground before assigning them to agents.
- **Build data:** turn PDF, DOCX, URL, and text sources into instruction JSONL.
- **Fine-tuning:** train LoRA/QLoRA adapters with visible progress and resumable
  workflows where the selected hardware and model format support it.
- **Deliver:** convert supported Transformers models and export GGUF
  quantizations.
- **Research:** model-safety and refusal-direction tooling is available as an
  explicit advanced workflow, not silently applied to downloaded models.

Model compatibility still matters. “Local model” does not mean every file on
Hugging Face can train, use vision, or call tools. OWLLM surfaces format and
hardware constraints instead of promising universal support.

---

## Browser, messages, and machines

### Native agent browser — both the human and agent can see it

OWLLM owns a persistent multi-tab browser window. The user can log in and watch;
approved agents can navigate, inspect indexed elements, click, fill, select,
press keys, and test desktop, phone, and tablet layouts. It can open localhost
previews and live sites without requiring a separate Playwright installation.
Consequential actions such as sending, publishing, or deleting remain subject
to the project’s approval rules.

### Messaging bridges bring a project into the conversation

Telegram, WhatsApp, Discord, Slack, LINE, and email bridges can route a
conversation into a selected OWLLM project and model. OpenClaw has a much wider
channel and plugin ecosystem; OWLLM’s distinction is that its bridges enter the
same visual project, team, memory, model, and verification environment used on
the desktop.

### Your computers become a small AI fleet

Pair OWLLM installations to offer models, run approved commands, open an
interactive remote shell, or synchronize a project. Pairing uses per-device
cryptographic identity and target approval; a matching account helps discovery
but does not grant control. Project synchronization uses three-way merge logic
and refuses to silently choose a side of a real conflict.

For machines below the operating system, an explicitly enabled NanoKVM or
PiKVM tool can provide screenshots and approved keyboard, mouse, power, boot,
or media actions. Fleet Control and KVM control ship off by default.

---

## OWLLM vs VS Code vs OpenClaw

These products overlap, but they begin from different jobs. The useful question
is not “which has agents?” It is “what is the center of the system?”

| | **OWLLM** | **VS Code agents** | **OpenClaw** |
|---|---|---|---|
| **Center of gravity** | A desktop AI workstation spanning models, projects, teams, tools, verification, and machines. | A code editor with local, background, cloud, and third-party agent sessions. | A self-hosted gateway connecting an always-available assistant to messaging channels, tools, plugins, and nodes. |
| **Coding** | Dedicated Coding pages, project rules, Notebook, memory, private worktrees, second agent, Solo-Loop, browser, gate, and publisher. | The strongest human editing/debugging/extension environment of the three; parallel agent sessions and worktree isolation are integrated with the editor. | Runs embedded or external coding harnesses and tools; coding is reached from the gateway/session model rather than a desktop repository workstation. |
| **Agent organization** | Visual team templates, explicit role graph and handoffs, per-role model/tools/skills, shared project Notebook, critic, and publisher. | Built-in and custom agents; sessions can run locally, in Copilot CLI, in GitHub cloud infrastructure, or through supported third parties. | Multi-agent routing, subagents, swarm coordination, and ACP-backed external harnesses. |
| **Local models** | Finds, rates, downloads, serves, compares, fine-tunes, converts, and quantizes supported local models. | BYOK can connect chat and agents to local providers such as Ollama; it is not a model training or quantization workstation. | Connects to llama.cpp, Ollama, LM Studio, and other self-hosted providers; its published center is the gateway, not model production. |
| **Browser** | Persistent visible OWLLM browser shared by user and agent, including localhost and device emulation. | Browser capabilities can be added through its tool, MCP, and extension ecosystem. | Built-in browser automation and browser-control tooling. |
| **Isolation** | Private Git worktrees plus WSL2 folder-sealed agent isolation on Windows; Lima and bubblewrap paths are beta. | Permission levels plus worktree or folder isolation for supported background sessions. | Per-agent sandboxing, tool policy, approvals, and controlled elevated execution. |
| **Messaging / personal automation** | Six bridges tied directly to OWLLM projects and teams. | Not the product’s primary control surface. | The clear specialist: a broad channel/plugin ecosystem, mobile nodes, cron, heartbeat, and an always-on gateway. |
| **Release proof** | First-class Verification Gate and deterministic Publisher around the project’s own command and release recipe. | Tests, SCM, hooks, terminals, and PR flows are available to agents inside the editor ecosystem. | Tools, skills, and workflow pipelines can build project-specific automation. |
| **Best fit** | You want one visual workstation for model ownership, coding/team control, verification, and your own hardware fleet. | You live in the editor and want AI woven into editing, debugging, extensions, and GitHub collaboration. | You want an open, extensible personal assistant reachable from many chat apps and running as a service. |

The comparison is based on the products’ current first-party documentation:
[VS Code agent overview](https://code.visualstudio.com/docs/agents/overview),
[VS Code Copilot CLI and worktree isolation](https://code.visualstudio.com/docs/agents/agent-types/copilot-cli),
[VS Code BYOK and local models](https://code.visualstudio.com/docs/agent-customization/language-models),
[OpenClaw overview](https://docs.openclaw.ai/),
[OpenClaw features](https://docs.openclaw.ai/concepts/features), and
[OpenClaw tools and coordination](https://docs.openclaw.ai/tools).

### The honest positioning

- OWLLM does **not** replace VS Code’s editor, debugger, or extension ecosystem.
  It can sit beside them and own the agent/model/release control plane.
- OWLLM does **not** claim OpenClaw’s breadth of channels, plugins, mobile
  surfaces, or always-on automation. It goes deeper into the desktop model and
  verified project lifecycle.
- VS Code now supports parallel agents, worktrees, BYOK, and fully local chat.
  Saying otherwise would be outdated.
- OpenClaw supports local providers, browser automation, sandboxing,
  multi-agent coordination, and external coding harnesses. Calling it “just a
  WhatsApp bot” would be equally outdated.

---

## Safety is architecture, not a slogan

OWLLM combines several boundaries because no single guard is enough:

- **Model boundary:** local prompts stay local when a local model is selected.
  API and subscription prompts go to the provider the user chose.
- **Workspace boundary:** parallel coding pages use branches and worktrees.
  Worktrees prevent accidental overlap; they are not a security sandbox.
- **OS boundary:** tool execution can be folder-sealed inside WSL2 on Windows.
  Lima on macOS and bubblewrap on Linux are available as beta paths.
- **Tool boundary:** roles receive scoped tools. Dangerous commands and
  consequential browser actions meet explicit guards or approval rules.
- **Network boundary:** inference serving and remote control are opt-in.
  Remote devices require pairing, permissions, and target-side approval for
  dangerous actions.
- **Credential boundary:** secrets live in per-user runtime storage and are
  excluded from repositories and release artifacts. Browser-vault secrets are
  encrypted at rest; credentials are not included in exported agent profiles.
- **Proof boundary:** verification means a command and exit code, not a model’s
  confidence.

No autonomous tool runner is risk-free. Keep isolation enabled, grant the
smallest useful tool set, review third-party skills and MCP servers, and use a
trusted network or encrypted tunnel for remote inference.

---

## Bring the model that fits the job

| Source | How it fits |
|---|---|
| **Local GGUF** | Private/offline inference through the managed `llama.cpp` runtime when the model, template, and hardware are compatible. |
| **Cloud API** | Built-in providers and compatible custom endpoints, using the user’s own account and billing. |
| **CLI subscription** | Supported Claude Code, Codex, Gemini, and Kimi subscriptions can run in the same project view after their official CLI login is connected. |
| **Paired OWLLM device** | Use a model hosted by another approved installation, allowing the GPU and agent machine to be different computers. |

Provider capabilities differ. Tool use, vision, context size, rate limits,
offline operation, and sandbox behavior are checked per route instead of being
assumed from a model name.

---

## What is shipping, beta, and experimental

| Status | Meaning in OWLLM |
|---|---|
| **Shipping** | Windows x64, Linux x86-64 and ARM64 AppImage/`.deb`/`.rpm`, and a universal macOS `.dmg` (Apple Silicon + Intel); Coding, teams, Studio, local inference modules, browser, Notebook/memory, verification, model workshop, bridges, and opt-in Fleet Control are present in the released application. |
| **Beta** | Lima isolation on macOS and bubblewrap isolation on Linux require more hardening than the proven Windows/WSL2 path. Platform-specific provider CLIs and model formats may also impose their own limits. |
| **Planned** | Build your own companion and publish custom companions to the marketplace. The current picker offers bundled characters. |
| **Experimental** | Gamify and the agent-driven world surfaces explore a more visual way to operate the same dispatch system. They are not presented as production release infrastructure. |

The [latest release](https://github.com/OwLLM/owllm/releases/latest) is the
source of truth for current packages. The page intentionally avoids hardcoded
package sizes and version numbers so the next release does not make the first
screen false again.

---

## Start in five minutes

1. [Download OWLLM for your operating system](#download-owllm).
2. Let onboarding inspect the hardware and install only the runtime modules
   needed on that machine.
3. Download a compatible local model, add an API, connect a supported
   subscription CLI, or pair another OWLLM device.
4. Open **Coding** for a focused repository, **Agents** for a coordinated team,
   **Studio** to shape the workflow, or **Fine Tuning** to work on the model.
5. Keep isolation enabled for tool-using projects and set the project’s real
   verification command before publishing.

---

## Learn, discuss, and report

- [Repository and technical overview](https://github.com/OwLLM/owllm#readme)
- [Latest release and changelog](https://github.com/OwLLM/owllm/releases/latest)
- [Discussions](https://github.com/OwLLM/owllm/discussions)
- [Issues](https://github.com/OwLLM/owllm/issues)

## License

OWLLM is proprietary software owned by **Far island Corporation Ltd.**
Official unmodified executables may be used free of charge; the source is not
licensed for copying, modification, redistribution, sublicensing, or sale.
See the complete [OWLLM license](https://github.com/OwLLM/owllm/blob/main/LICENSE).

---

<div align="center">

### Your models. Your agents. Your machines. One workstation.

</div>
