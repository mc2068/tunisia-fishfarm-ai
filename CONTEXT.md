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

**Guardrail**
A fixed rule that bounds which verdict levels the evidence allows — for example "an oxygen *warn* needs an on-site reading". The supervisor chooses the verdict within the guardrails.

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
