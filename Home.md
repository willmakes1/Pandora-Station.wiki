# Pandora Station

**A desktop workbench for configurable local AI agents.** Pandora Station brings conversation, memory, tools and visible task progress together in a Python/Qt application for Windows and macOS.

**Pandora Station is the platform; HarleyQwen is the starter template**, shown as **Harley** in the app. Change the agent's name, persona and supported models to suit your work. Agents run within Pandora's Harness; arbitrary third-party agent frameworks are not supported as drop-in replacements.

![Pandora Station workspace with demonstration data](https://raw.githubusercontent.com/willmakes1/Pandora-Station/main/assets/docs/workspace.png)

*Actual application UI with demonstration data. No model or tools were running for this capture.*

## Why explore Pandora Station

- **A visible, editable Harness:** inspect the agent's stages and tune supported workflows, instructions and structured tool contracts from the desktop.
- **Persistent knowledge and skills:** local Kuzu memory supports retrieval across sessions, with reusable skills and project context.
- **Portable agent behavior:** share Harness configurations without replacing someone else's persona, projects, memories or models.
- **Evidence and experiments:** inspect execution receipts, checkpoints and prediction/outcome reviews; compare recorded visual trials with their configuration attached.

The combination is the focus. Model quality and speed depend on the selected backend and hardware; these features are not a claim of better benchmark performance than another agent platform.

## Start with your task

| I want to… | Start here |
| --- | --- |
| Install the app, choose models or repair setup | [Installation](https://github.com/willmakes1/Pandora-Station/wiki/Installation) |
| Install on Apple Silicon or Intel Mac | [macOS guide](https://github.com/willmakes1/Pandora-Station/wiki/macOS) |
| Complete a first task and find my files | [Using Pandora Station](https://github.com/willmakes1/Pandora-Station/wiki/Using-Pandora) |
| Track work or edit workflows, prompts and schemas | [Harness](https://github.com/willmakes1/Pandora-Station/wiki/Harness) |
| Run visual experiments and compare recorded outcomes | [ARC Benchmarks](https://github.com/willmakes1/Pandora-Station/wiki/ARC-Benchmarks) |
| Maintain or extend the application with a coding agent | [Coding-agent guide](https://github.com/willmakes1/Pandora-Station/wiki/Agent-Guide) |

Download the [v0.2.1 Mac package](https://github.com/willmakes1/Pandora-Station/releases/download/v0.2.1/Pandora-Station-macOS-v0.2.1.zip), or use the existing [v0.2.0 Windows installer](https://github.com/willmakes1/Pandora-Station/releases/tag/v0.2.0). Windows download links are unchanged. The project remains under active development.

Mac setup uses native Python/Qt and llama.cpp or Ollama, with an optional Lima Linux workspace for isolated Python, Blender and document tools. Mac support does not yet include Windows Strata/CUDA packages, image/mesh-generation runtimes, stock speech installers, host desktop control or Windows email credentials. See the [platform matrix](https://github.com/willmakes1/Pandora-Station/wiki/macOS#supported-paths-and-current-limits) and release notes before choosing your setup.

## What you can build and inspect

Use local agents for code, documents, spreadsheets, slides, images and Blender/CAD work, with the required software and models installed. Follow tasks in Kanban, inspect outputs in VM Files, and adjust reusable workflows and instructions in the visual Harness. Optional speech and a character avatar share the workspace.

The Trials window adds local visual experiments, offline rehearsal and an optional online competition protocol. Its reports record configuration, outcomes, cost and failures; this wiki publishes no benchmark scores or completed-project claims.

## What a fresh release contains

Public packages provide the application, approved assets, setup recipes and license notices with a clean starting configuration. They exclude the developer's local projects, generated files and images, conversations, memories, trial histories, credentials, model weights and private Python environments. Optional software and model downloads require the user's approval.

Preparing a clean release does not mean wiping an existing working installation. Your local data stays separate from the distributable baseline. Use Repair for an existing installation and back up important work before intentional cleanup.

Review generated files and their verification evidence before using them. Original code, assets and third-party components have separate license scopes; consult the [repository README](https://github.com/willmakes1/Pandora-Station#data-status-and-licenses) and the included license notices.
