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

## Detection and investigation

**Incident type**
A kind of event an investigation can conclude has happened or is coming: *hypoxia*, *thermal stress*, *harmful algal bloom*, *storm*, *disease risk*, *cold stress*, *freshwater runoff*, or *sensor fault*. A *sensor fault* conclusion always leads to a *benign* verdict about the water.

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
A verdict delivered to a farm manager. A *warn* verdict is sent at once, at any hour, and escalates to the backup contact if not acknowledged; *monitor* verdicts are gathered into the morning digest; *benign* verdicts are recorded but never sent.

**Digest**
One daily message to the farm manager that gathers the past day's *monitor* verdicts.

**Playbook**
The fixed, sourced list of possible actions for each incident type (for example "start aeration", "stop feeding", "call the regional veterinarian"). An alert may suggest only actions from the playbook, each with its source; the farm manager decides.

## People-facing

**Liaison**
The conversational agent the farm manager talks to. It explains past verdicts from their evidence and can start a fresh check on request.

**Digital twin**
A live 3D view of a bay, its farms and cages, driven by the same readings, investigations and alerts as the real system.
