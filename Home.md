<!-- Generated from docs/guide/Home.md; run tools/build_wiki.py. -->

# Pandora Station guide

Pandora Station integrates local inference, persistent memory, sandbox tools and editable workflows. **HarleyQwen** is the default agent; rename it in **Persona Lab** or create a separate profile.

[**Install on Windows**](Installation) · [**Install on Mac**](macOS) · [First session](Getting-Started) · [What's new in 2.2.0](Release-v2.2.0)

![Main workspace with Prompt on the left and the full-height model stream on the right](https://raw.githubusercontent.com/willmakes1/Pandora-Station/main/assets/docs/station.png)

## Start here

| You want to | Open |
| --- | --- |
| Give the agent a task and find its files | [First task](Getting-Started) · [Everyday controls](Using-Pandora) |
| Choose a Qwen4 download or tune memory use | [Model and runtime settings](Qwen4-Tuning) |
| Configure Dory loops, thinking or LoopDraft | [Dory 2.0 CUDA engine](Dory2-Engine) |
| Set reasoning effort and read limits | [Effort modes](Qwen4-Tuning#choose-reasoning-effort) · [Limits and context](Limits-and-Context) |
| Watch an agent code, then play a build | [Mothlight and live previews](Code-Workspace) · [Visual tour](Feature-Showcase) |
| Import an offline example | [Orbit Garden](Orbit-Garden) |
| Plan a research, design or coding project | [Workflows](Workflows) · [Three examples](Project-Examples) |
| Give the agent access to a site or email | [Connections and credentials](Connections) |
| Compare answers across two machines | [Swarm preview](Swarm) · [Pair a worker](SWARM_SETUP) |
| Follow a project or change its workflow | [Kanban and the Harness](Harness-Quickstart) |
| Share a workflow or a project | [Export and import](Sharing) |
| Save a private backup or switch profiles | [Manage agents](Agent-Profiles) |
| Compare vision models on interactive tasks | [ARC benchmarks](ARC-Benchmarks) |

## Tasks, workflows and agents

A **task** describes an outcome and tracks progress. A **workflow** is a set of steps you can run again. An **agent profile** holds its own settings, memory and work. A new profile can reuse installed models while starting with a clean history.

## How the pieces fit

The **harness** is the part of Pandora Station that connects the model to tools, memory and your instructions.

![Agent loop from a request and saved context to the model, checked tool calls, observed results and a decision to revise, pause or finish](https://raw.githubusercontent.com/willmakes1/Pandora-Station/main/assets/docs/harness.svg)

The model proposes an action. Pandora validates its arguments, permissions and relevant revisions, executes the tool and returns the result. Saved files, observations and compact working memory support the next decision. Execution success and task completion are tracked separately.

Open **Kanban** to see the current task. The **Core map** shows how the built-in stages connect. For repeatable work, use the workflow editor to connect supported operations.

[Harness reference](Harness) · [Development guide](Agent-Guide) · [Release history](Release-v2.2.0#release-history)

## Dory 2.0 on CUDA

v2.2.0 adds a **Windows x64 / NVIDIA CUDA** engine with configurable loop depth, independent thinking controls and **LoopDraft (Experimental)**. The Windows installer includes the runtime; model weights are a separate download. macOS/Linux support for this custom engine is TBD. [Settings and measured performance](Dory2-Engine).
