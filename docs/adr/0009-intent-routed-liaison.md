# 0009. The liaison classifies intent, and code routes it

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

The **Liaison** (see [`CONTEXT.md`](../../CONTEXT.md)) talks to the farm manager on WhatsApp. It reads Darja in Arabic script, Tunizi and French mixes, and it replies in French ([#5](https://github.com/mc2068/tunisia-fishfarm-ai/issues/5)).

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) defines four intents for a reply to an alert, and a gate for them: intent accuracy of at least 90 %, and **zero actions taken on ambiguous replies**.

| Intent | Example (illustrative) | Effect |
|---|---|---|
| *explain* | "3lech warn?", "pourquoi ?" | Explains the verdict from its evidence |
| *fresh check* | "chouf tawa", "revérifie" | Starts a new investigation |
| *acknowledge* | "ok, cbon", "nchouf" | Records the acknowledgement, which stops escalation to the backup contact |
| *ambiguous* | Anything else | Nothing happens |

Two of these intents have side effects:

- An *acknowledge* stops the escalation of a *warn* to the backup contact ([#11](https://github.com/mc2068/tunisia-fishfarm-ai/issues/11)), so a false *acknowledge* is a safety failure.
- A *fresh check* spends an investigation.

Explanations must cite evidence and suggest only actions from the [playbook](../playbook.md), and they must never diagnose.

## Options considered

1. **A free tool-using agent.** One ReAct agent holds all the liaison tools (read verdict, read evidence, start a check, acknowledge) and decides what to do from the chat. This is the most flexible option. But "no action on an ambiguous reply" would rest on the prompt. It could not be enforced, and it could not be graded separately from reply quality.
2. **Keyword rules.** Fully deterministic, but Darja and Tunizi spelling varies too much ("3lech", "3lach", "عْلاش", "pourquoi"), and mixed-language replies defeat keyword lists.
3. **An intent-routed workflow.** A model classifies each reply into one of the four intents, as structured output, together with the alert it refers to. Code then routes to a fixed handler per intent. Only the *explain* handler uses a model to write text.

## Decision

Option 3.

- **Classify.** One structured-output call on the liaison model ([ADR 0006](0006-provisional-llm-provider-per-role.md)) returns the intent and the alert it refers to. Anything that is not clearly one of the first three intents is *ambiguous*.
- **Route in code:**
  - *explain*: read-only tools over the stored verdict and its evidence. The French answer cites evidence for each claim and names only playbook actions.
  - *fresh check*: starts an investigation through the same path an anomaly uses.
  - *acknowledge*: records the acknowledgement on that alert.
  - *ambiguous*: asks a short question back, in French. **No state changes**, so escalation keeps running.
- **Pseudonymised.** Messages pass through the boundary in [ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md) before classification.
- **Framework.** The liaison is a second, small graph in the framework chosen in [ADR 0008](0008-langgraph-investigation-orchestration.md).

## Consequences

- The safety-critical guarantee, that nothing happens on an ambiguous reply, holds in code whatever the model says. Only the classifier's accuracy is left to the model, and the Darja intent set measures it directly ([#37](https://github.com/mc2068/tunisia-fishfarm-ai/issues/37)).
- Intent accuracy and explanation quality are graded separately, matching #29's two liaison checks.
- Free conversation outside the four intents is not supported in the MVP. A new intent needs a handler and labelled examples.
- [#15](https://github.com/mc2068/tunisia-fishfarm-ai/issues/15) may add a WhatsApp quick-reply button for acknowledgement. A button press is deterministic and would bypass the classifier.

## In brief

The liaison's dangerous moments are the side effects: stopping an escalation or spending an investigation. So the model only decides *what the person meant*, and code decides *what happens*. Anything uncertain is treated as ambiguous and changes nothing. That makes the safety rule enforceable, and lets the Darja test set measure the one thing the model is trusted with.
