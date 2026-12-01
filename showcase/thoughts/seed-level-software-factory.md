---
title: "Seed Level Software Factory"
slug: "seed-level-software-factory"
description: "The smallest agent factory that still works end to end: six building blocks, one container per step on a fresh clone, and GCS artifacts as the handoff."
date: "2026-11-30"
status: "Published"
tags: ["agent-factory", "agentic-workflows", "architecture", "cloud-run", "orchestration"]
---

I've been sketching what a centralized agent factory looks like when you build the whole thing: model gateway, tool and MCP layer, evals, a feedback loop, agents that work inside a sandbox. It's a good picture, and it's also a lot to build before anything useful comes out the other end.

So I asked a smaller question: what is the least we can build and still have a factory? Something that takes a spec, does the work, and hands back a result a person can review. I'm calling that the **seed level**. It's small on purpose, and the name is a reminder that it's meant to grow.

## The shape of it

The workflow is fixed. A person decides the steps and their order, and the agents don't get a vote. Each step runs in its own container (a Cloud Run job, for example) on a freshly cloned repo. Each agent is just a prompt and an LLM. There's no tool layer, no model gateway and no feedback loop. Those come later.

```mermaid
flowchart LR
    U[Spec via API / console] --> CP[Control Plane]
    CP --> SM[(Workflow-Session Store)]
    CP --> ORCH[Step Orchestrator]
    ORCH -->|launch job| S1
    ORCH -->|launch job| S2
    ORCH -->|launch job| S3
    subgraph STEPS["Steps: one container each, fresh clone"]
        S1[Step 1] --- AG1[Agent + LLM]
        S2[Step 2] --- AG2[Agent + LLM]
        S3[Step 3] --- AG3[Agent + LLM]
    end
    S1 & S2 & S3 -->|status + artifact paths| SM
    S1 & S2 & S3 <-->|read / write artifacts| GCS[(GCS Artifact Store)]
    SM --> MON[Monitoring]
    MON --> CP
```

## The Six Blocks

| Block | Job | Notes |
|---|---|---|
| **Control Plane** | API in, status out. Accepts a spec (repo + task), creates a session, handles accounts and roles. | Does not run work. |
| **Pre-defined Workflow** | A fixed, versioned list of steps (YAML or code) and the order they run in. | A change to the workflow is a reviewed change, not something an agent decides. |
| **Step Orchestrator** | Launches each step's job, waits, records the outcome, then launches the next. Handles retries, timeouts and failure. | The only component that moves a session forward. |
| **Workflow-Session Management** | The record of a run: spec, current step, per-step status, artifact pointers, timestamps, token use. | Source of truth for state. Artifact content lives in GCS. Steps are stateless. |
| **Pre-defined Agents + LLM** | Each agent is a fixed prompt, an output contract and a model setting. A step builds the input, calls the LLM, and parses the result. | The step's code, not the model, applies the output to the repo. |
| **Monitoring** | Live step status, durations, failures, logs and cost per session. | Reads from the session store plus job logs. |

## How One Step Works
1. The orchestrator launches the step's container with the session id and step name.
2. The step **clones the repo fresh** at the commit/branch recorded in the session.
3. It downloads the previous steps' **artifacts from GCS** (paths come from the session record).
4. It calls its agent: prompt + context in, structured output out.
5. Deterministic code validates the output and applies it (write files, run tests, run lint).
6. It uploads its **output artifacts to GCS**, records their paths and the step status in the session store, then exits.
7. The orchestrator marks the step done and launches the next.

### Artifacts in GCS
Artifacts are the contract between steps. The session store holds metadata and pointers; GCS holds the content.

```
gs://<bucket>/sessions/<session-id>/<step-name>/attempt-<n>/
    output.json      # structured agent output
    patch.diff       # code changes, if any
    report.md        # test / lint / review results
    logs.txt
```

- **Per-attempt paths:** a retry never overwrites an earlier attempt, so failures stay inspectable.
- **Manifest:** each step records the artifact paths it produced in the session store; the next step reads the manifest, not a guessed path.
- **Immutable once the step succeeds:** later steps read, never modify, earlier outputs.
- **Access:** each step's service account gets read on the session prefix and write only on its own step prefix.
- **Retention:** set a lifecycle rule; artifacts are for debugging and review, not long-term storage.

Because every step starts from a clean clone, a failed step is simply re-run. There is no half-modified workspace to repair.

## Failure Handling
- **Step fails:** orchestrator retries up to a limit, then marks the session failed with the step and error shown in monitoring.
- **Container dies or times out:** same as a failure; the next attempt starts from a clean clone.
- **Orchestrator restarts:** it reads the session store and continues from the last completed step.
- **Bad model output:** the step validates the contract, retries the LLM call a bounded number of times, then fails.

## Wrapping Up
That's the seed level: six blocks, one container per step, and artifacts passed through GCS. I hope it helps you create your own factory. Start small, get one workflow running end to end, and add the rest when you need it.
