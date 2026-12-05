# Domain glossary

The shared language of the project. Use these terms — exactly — in code, docs and issues. This file defines concepts only; implementation choices live in [`docs/adr/`](docs/adr/).

## Farm and water

**Farm**
A licensed sea-cage aquaculture site on the Tunisian coast raising sea bream (*Sparus aurata*) and/or sea bass (*Dicentrarchus labrax*). A farm has one or more cages and one responsible farm manager.

**Cage**
A single floating net enclosure within a farm. The cage is the smallest unit the system watches and reports on.

**Farm manager**
The person responsible for a farm's daily operations and the recipient of alerts. They decide what to do; the system informs, it never acts on the farm.

**Reading**
One value of one water or weather parameter, at one place and one time — for example dissolved oxygen at cage 3 at 02:15. A reading comes either from a cage sensor or from a public data source (forecast, satellite or weather).

## Detection and investigation

**Anomaly**
A reading, or a forecast, that breaks a rule for its parameter (for example oxygen below a threshold, or a temperature rise faster than a rate). An anomaly is a *suspicion*, not a conclusion.

**Investigation**
One run of the supervisor on one anomaly: it plans, dispatches specialists, weighs their evidence and records a verdict. Every investigation ends in exactly one verdict.

**Specialist**
A focused agent that answers one line of enquiry during an investigation (for example "what does the ocean forecast say?") and returns evidence. Specialists run in parallel and do not talk to the farm manager.

**Evidence**
A sourced, timestamped finding a specialist returns: what was checked, what was found, and where it came from.

**Verdict**
The outcome of an investigation: **benign** (nothing to do), **monitor** (watch closely) or **warn** (act now), with a confidence and the evidence it rests on.

**Alert**
A verdict delivered to a farm manager. Not every verdict becomes an alert; a *benign* verdict is recorded but usually not sent.

## People-facing

**Liaison**
The conversational agent the farm manager talks to. It explains past verdicts from their evidence and can start a fresh check on request.

**Digital twin**
A live 3D view of a bay, its farms and cages, driven by the same readings, investigations and alerts as the real system.
