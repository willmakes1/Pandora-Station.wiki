<!-- Generated from docs/guide/Swarm.md; run tools/build_wiki.py. -->

# Team review · paired text agents

**Team** sends an approved brief to a paired text worker and optionally compares its reply with a local answer. The tab appears beside Voice when Pandora Station starts with a paired endpoint. [Configure the peer](SWARM_SETUP) first.

![The Team tab shows two answers, their comparison and token counts. The stream shows the handoff and the local model calls.](https://raw.githubusercontent.com/willmakes1/Pandora-Station/main/assets/docs/team-review.png)

<a id="try-it"></a>

## Run a comparison

1. Open **Team** and select **Both agents** and **Extract**.
2. Click **Example**. Read the text before sending it. You can replace it with your own short brief.
3. Optionally select **Show usage**, then click **Send to team**.

> Return only the code of the ready sample. K3 is on hold. R7 is ready. P2 is archived.

Expected answer: **R7**. The local model compares both responses; agreement is not an independent correctness check.

```mermaid
flowchart LR
    A[Approved brief] --> B[Coordinator]
    B --> C[Local answer]
    B -->|Paired SSH| D[Text peer]
    C --> E[Local comparison]
    D -->|Checked reply| E
    E --> F[You review]
```

**Peer only** skips both local calls. **Review** asks for an independent check. **Extract** asks for specific values. A brief can contain up to 2,800 UTF-8 bytes.

## Follow a run

The newest event is at the top. **Team** shows checks, handoffs and status changes. **Peer** identifies the endpoint and its returned answer. **Gen** shows local output. The peer sends its final answer only.

**Show usage** displays each call’s input tokens, output tokens and duration. A dash means the provider gave no count. **Copy usage** exports JSON with the peer job ID, role, outcome, UTC start, total elapsed time, model details and reported calls. It leaves out the brief and answers.

To compare power readings, use the same run window on each machine. Calls overlap, cold starts can include model loading and stopped jobs may finish in the background. Token counts alone can’t tell you how much electricity a machine used.

**Stop** discards late answers. A busy peer may need to finish its current inference before accepting another job. If the link drops, Pandora checks the same job ID. If it cannot confirm the result, wait for the worker to become available before sending another brief.

Only the approved text and job details go to the paired endpoint. This preview gives it no project files, chat history, credentials or tools. It supports one paired text worker. Automatic discovery, third-party orchestrators and autonomous task delegation are outside this preview.

## Call a worker from another agent

You can use the paired text worker without opening Pandora Station. This is a Python example for developers using OpenHands, OpenClaw or a custom coordinator. It calls the worker directly. It cannot start a desktop Harley session, access a project, or run tools.

1. [Pair a worker](SWARM_SETUP) and verify the host key first. Use a trusted copy of the same Pandora Station release on the coordinator, Python 3.11 or newer and the same `PANDORA_TEAM_SSH_CONFIG` setting.
2. Save the following as `peer_review.py` beside `main.py`. Run it from that trusted directory. Keep the SSH configuration, keys and runner outside any project the calling agent can edit.

```python
import os
from threading import Event
from pandora.team_session import PeerLink, TeamError, review

def review_text(approved_brief: str) -> dict:
    peer = PeerLink(os.environ["PANDORA_TEAM_SSH_CONFIG"])
    result = {}

    def collect(event, value, details):
        if event == "run":
            result["job_id"] = value
        elif event == "theirs":
            result["answer"] = value
        elif event == "usage" and value == "Peer":
            result["usage"] = dict(zip(
                ("input_tokens", "output_tokens", "elapsed_ms"), details
            ))

    review(peer, approved_brief, "review", 1, Event(), collect, metrics=True)
    if not result.get("answer"):
        raise TeamError("No verified reply envelope.")
    return result

if __name__ == "__main__":
    print(review_text("Which sample is ready? Reply with its code only. K3 is on hold. R7 is ready. P2 is archived."))
```

Run `python peer_review.py`. Check for an answer of `R7`, a job ID and a usage record. We tested this example with a real paired worker. The platform integrations below are suggestions for connecting it to your own orchestrator. No OpenHands or OpenClaw plugin ships with this release.

### Make it a tool

Expose one operation, `pandora_review(brief_id)`. Let a trusted coordinator look up the approved text for that ID, check the caller’s access and run `review_text` in a background worker. This lets an agent request a review automatically within the scope you approved. Keep the key and destination out of the model’s inputs.

- **OpenHands** — Register a [custom tool](https://docs.openhands.dev/sdk/guides/custom-tools). Use the brief ID as the action input. Pass the returned fields back as an observation.
- **OpenClaw** — Register an [optional agent tool](https://docs.openclaw.ai/plugins/agent-tools) and enable it for the intended agent only. Route the ID to the same trusted coordinator.

Use one outstanding request per peer, with at most 2,800 UTF-8 bytes per brief. A call can block while the model runs. Keep the tool result as data. If delivery is unclear, avoid submitting the same brief again. The client checks the existing job ID on a connection error. Keep private text and credentials out of logs.
