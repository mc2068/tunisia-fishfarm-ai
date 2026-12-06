# Domain glossary

The shared language of the project. Use these terms — exactly — in code, docs and issues. This file defines concepts only; implementation choices live in [`docs/adr/`](docs/adr/).

## Farm and water

**Bay**
A stretch of coast that holds one or more farms and shares the same water and weather conditions — for example the Bay of Monastir. Public data is read per bay; the digital twin shows one bay.

**Farm**
A licensed sea-cage aquaculture site on the Tunisian coast raising sea bream (*Sparus aurata*) and/or sea bass (*Dicentrarchus labrax*). A farm lies in one bay, has one or more cages, one farm manager and one backup contact.

**Cage**
A single floating net enclosure within a farm. The cage is the smallest unit the system watches and reports on.

**Farm manager**
The farm's site manager (*responsable de site*): the person on call who decides what to do when the water turns dangerous, and the first recipient of every alert. The system informs and suggests; it never acts on the farm.
_Avoid_: owner, operator, user.

**Backup contact**
The second person on a farm's alert list — typically the foreman. A *warn* alert goes to the backup contact when the farm manager has not acknowledged it in time.

**Reading**
One value of one water or weather parameter, at one place and one time — for example dissolved oxygen at cage 3 at 02:15. A reading comes either from a cage sensor or from a public data source (forecast, satellite or weather).

**Official notice**
A warning or ban issued by a public authority for a bay or governorate — for example an INM storm warning, or a ministry harmful-algal-bloom or fishing-ban notice — with its issuer and time. An official notice is not a reading, but it can raise an anomaly and serve as evidence.

**Authority**
How directly a reading describes the water at a cage: **on-site** (a cage sensor) or **regional** (public data describing the water mass around the bay). On-site readings outrank regional ones for the water at the cage now.

## Detection and investigation

**Incident type**
A kind of event an investigation can conclude has happened or is coming: *hypoxia*, *thermal stress*, *harmful algal bloom*, *storm*, *disease risk*, *cold stress*, *freshwater runoff*, or *sensor fault*. A *sensor fault* — a cage sensor reporting a wrong value while the water is fine (drift, stuck value, gap or impossible jump) — always leads to a *benign* verdict about the water, and is reported in the digest as a maintenance note.

**Anomaly**
A reading, or a forecast, that breaks a rule for its parameter (for example oxygen below a threshold, or a temperature rise faster than a rate). Each anomaly has a scope: one cage, or the whole bay. An anomaly is a *suspicion*, not a conclusion.

**Investigation**
One run of the supervisor on one anomaly, joined by any related anomalies on the same farm while it runs: it dispatches specialists, weighs their evidence and records a verdict. Every investigation ends in exactly one verdict.

**Specialist**
A focused agent that answers one line of enquiry during an investigation, over one family of data, and returns evidence. There are six: *cage sensors*, *ocean forecast*, *satellite*, *weather and sea state*, *farm history* and *disease risk*. Specialists run in parallel and do not talk to the farm manager.

**Evidence**
A sourced, timestamped finding a specialist returns: what was checked, what was found, where it came from and with what authority, the time the data describes, and whether each incident type is supported, contradicted or untouched by it. Evidence may also record that the data was unavailable.

**Verdict**
The outcome of an investigation: **benign** (nothing to do), **monitor** (watch closely) or **warn** (act now), with a confidence and the evidence it rests on.

**Confidence**
The probability that a verdict's level is right, computed from its evidence — how much of the dispatched evidence arrived, how far it agrees, and with what authority — never stated by the supervisor itself. The farm manager sees it as **low**, **medium** or **high**.

**Guardrail**
A fixed rule that bounds which verdict levels the evidence allows — for example "an oxygen *warn* needs an on-site reading". The supervisor chooses the verdict within the guardrails.

**Fallback verdict**
A verdict recorded by the guardrails alone, when no model can be reached to weigh the evidence. It takes the highest level the guardrails allow, always has *low* confidence, and is marked as an automated check wherever the farm manager sees it. A fallback verdict is still a verdict: a *warn* is sent and escalated like any other.

**Alert**
A verdict delivered to a farm manager. A *warn* verdict is sent at once, at any hour, and escalates to the backup contact if not acknowledged; *monitor* verdicts are gathered into the morning digest; *benign* verdicts are recorded but never sent.

**Digest**
One daily message to the farm manager that gathers the past day's *monitor* verdicts and sensor-fault maintenance notes.

**Playbook**
The fixed, sourced list of possible actions for each incident type (for example "start aeration", "stop feeding", "call the regional veterinarian"). An alert may suggest only actions from the playbook, each with its source; the farm manager decides.

## People-facing

**Liaison**
The conversational agent the farm manager talks to. It explains past verdicts from their evidence and can start a fresh check on request.

**Digital twin**
A live 3D view of a bay, its farms and cages, driven by the same readings, investigations and alerts as the real system.

## Evaluation

**Scenario**
A fixed, replayable account of what happens in a bay over a stretch of time — cage readings and sensor faults, the public data for a real date, and any official notices — together with its expected outcome. A scenario plays out an incident, a look-alike or a quiet day, and drives both evaluation runs and the digital twin.

**Scenario run**
One play of a scenario through the system: its readings, anomalies, investigations, verdicts and alerts are kept apart from live operation, and its alerts are recorded as "would have sent" but never delivered. Evaluation runs and demonstrations on the digital twin are scenario runs.

**Playback**
Showing a recorded scenario run again, event by event, without running any agent or calling any model.
_Avoid_: replay (the public-data sources' *replay mode* is a different thing: frozen data served to a scenario run).

**Expected outcome**
A scenario's answer key, written before any run and never changed to match one: the expected verdict level (and, for an honestly borderline case, one other acceptable level), the incident type, the affected cages, the onset, and the key evidence a correct verdict must cite.

**Look-alike**
A scenario whose readings resemble an incident while the water is fine — for example a normal pre-dawn oxygen dip that stays above the danger level. Its expected verdict is *benign* or *monitor*, never *warn*.

**Onset**
The moment an incident begins to harm fish — for example oxygen crossing the danger level, or a storm reaching the bay.

**Lead time**
How long before the onset a verdict reached the farm manager.
