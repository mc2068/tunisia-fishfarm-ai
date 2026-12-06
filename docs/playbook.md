# Incident playbook

> **Status: Not yet validated by a farm.** Every action below comes from a published source, but no farm manager in the Bay of Monastir has reviewed this file yet. Actions, wording and conditions are expected to change after that review.

Ticket: [#30](https://github.com/mc2068/tunisia-fishfarm-ai/issues/30). Sources are numbered in brackets, for example [1], and listed at the end.

## How alerts use this file

- The **playbook** is the only place an **alert** may take a suggested action from. Each alert suggests 2–3 actions from the entry for its **incident type**, picked by the *When it applies* column, and shows each action's source.
- The system informs and suggests. The **farm manager** decides and acts; the system never acts on the farm, never diagnoses and never decides.
- An action marked *(if fitted)* applies only where the farm has the equipment. Whether a farm has it is farm configuration, not something the system guesses.
- Action IDs (for example `HYP-1`) are stable, so verdicts, alerts and evaluations can refer to them. Retired IDs are not reused.
- A *sensor fault* leads to a *benign* **verdict** about the water. Its actions are maintenance notes for the **digest**, never a *warn* alert.

## Never suggest

No alert, digest or **liaison** answer may suggest any of the following, for any incident type:

1. **Diagnosis.** Naming a disease, pathogen or toxin as present or as the cause of a problem. The system may say that conditions match a published risk window; deciding what is wrong is the veterinary chain's job. On Tunisian farms, regional veterinarians (CRDA) take samples, INSTM laboratories analyse them, and DGSV is the competent authority [5]. FAO places "diagnosis and cure" after a pathological inspection [1, p. 97].
2. **Treatment.** Any medicine, antibiotic, vaccine, bath, feed additive, disinfectant, or chemical or clay added to the water. Antifouling treatment of nets is also out of scope.
3. **Harvest or slaughter.** Including emergency or pre-emptive harvest and culling. For fish farms, pre-emptive harvest ahead of a bloom "is rarely a useful option" [2, §9.2], and the decision is commercial and veterinary, not the system's.
4. **Moving fish.** Transfers between cages or farms, or releasing fish. DGSV authorises transfers [5].
5. **Moving cages.** Towing, relocating or re-mooring cages. The review on Mediterranean farm diseases calls moving cages to the open sea "not really a feasible control" for a parasite infection [7, §4.2.1], and cage positions are set by the farm's licence and moorings.
6. **Unsafe work.** Sending divers or crews onto the water while a storm *warn* is in force. FAO advises against heavy work when bad weather is probable [1, p. 127].
7. **Acting on the farm's behalf.** The system does not contact authorities, suppliers or staff for the farm. It may remind the farm manager of a duty to notify (see `DIS-2`); the farm manager makes the call.
8. **Ignoring an official notice.** No suggestion may contradict an **official notice** in force for the bay.
9. **Anything not in this file.**

## 1. Hypoxia

Low dissolved oxygen at a cage, most often before dawn, after a bloom collapses, or where fouled nets slow water exchange [1, pp. 6, 76]. A *warn* needs an on-site reading (ADR 0001).

| ID | Action | When it applies | Source |
|---|---|---|---|
| `HYP-1` | Start aeration or oxygenation at the affected cages *(if fitted)*. Avoid oxygen supersaturation. | *warn*: on-site oxygen below the danger level, or forecast to cross it before sunrise. | Aeration or oxygenation is widely used on fish farms to offset low dissolved oxygen, and some systems start automatically below a species threshold; supersaturation must be avoided [2, §9.4]. |
| `HYP-2` | Stop or reduce feeding at the affected cages until oxygen recovers. | *warn* or *monitor*: oxygen low or falling. | Feeding rates should be adjusted to dissolved oxygen levels [1, p. 104]. Fish oxygen demand rises significantly during and after feeding [2, §9.3]. Moderate hypoxia (42–43% saturation) reduced feed intake and growth in sea bream [8]. |
| `HYP-3` | Take a manual oxygen and temperature reading at the cage to confirm the sensor. | Any hypoxia verdict, above all one that rests on a single sensor. | Oxygen saturation should be measured at the same time and place as temperature, and monitored frequently when the risk of an oxygen drop is high [6, p. 12]. FAO lists a hand-held oxygen meter with a thermometer as standard equipment [1, p. 100]. |
| `HYP-4` | Have the nets of the affected cages checked for fouling, and clean or change them once conditions allow. | *monitor*: repeated low oxygen at the same cage; after the event. | Excessive biofouling depletes oxygen in the cage, up to the loss of a whole cohort [1, p. 76]. The corrective action for fouled nets is to change or clean them [1, p. 85, Table 33]. |
| `HYP-5` | Remove, count and record dead fish; if mortality rises, notify the regional veterinarian (see `DIS-2`). | After any hypoxia *warn*. | Dead fish must be removed and counted, and a change in mortality should lead to a pathological inspection [1, p. 97]. A rise in mortality must be notified immediately [4, slide 26]. |

## 2. Thermal stress / marine heatwave

Sustained high water temperature at cage depth. Sea bream show stress above 20–22 °C and sea bass prefer 18–24 °C (`docs/research/fish-threats.md`). A *warn* may rest on forecasts or official notices (ADR 0001).

| ID | Action | When it applies | Source |
|---|---|---|---|
| `HEAT-1` | Reduce the daily ration in line with the feeding table and the fish's appetite. | *monitor* or *warn*: temperature above the species' preferred range. | FAO's sea bream feeding table lowers the daily rate as water warms past about 25 °C, and rations should be adjusted to fish appetite [1, p. 104]. |
| `HEAT-2` | Check oxygen more often, especially before dawn. | Any thermal-stress verdict. | Oxygen should be monitored frequently when the risk of a drop is high, including at high temperatures [6, p. 12]. The limiting oxygen saturation of sea bream rises with temperature (17% at 12 °C, 36% at 20 °C) [6, p. 12]. |
| `HEAT-3` | Postpone non-urgent handling (grading, net changes, transfers) until temperatures fall. | *warn*, or a heatwave forecast to last ≥ 5 days. | Disease outbreaks are linked to multiple stressors, including high temperatures, and reducing stress and overcrowding is recommended to limit disease risk [7, §§4.1.1, 6]. Postponing handling is this playbook's application of that advice. |
| `HEAT-4` | Lower the nets towards cooler water *(if fitted: submersible cages only)*. | *warn*: a heatwave forecast or in progress. | Submerging pens to about 20 m (sea bream) and 15 m (sea bass) is proposed to keep fish below welfare thermal thresholds, though it may not be feasible in shallow areas [9]. Most Monastir cages are surface gravity cages, so this action is off by default. |
| `HEAT-5` | Watch the stock for signs of disease and report any rise in mortality (see `DIS-2`). | Water inside a disease temperature window (see `DIS`). | High temperatures are among the stressors linked to disease outbreaks [7, §4.1.1]. |

## 3. Harmful algal bloom

A toxic bloom, or a dense bloom that depletes oxygen when it collapses [1, p. 6]. Satellite chlorophyll alone allows at most *monitor*; an official notice may justify *warn* (ADR 0001).

| ID | Action | When it applies | Source |
|---|---|---|---|
| `HAB-1` | Stop feeding while the bloom is at or near the farm. | *warn*, or *monitor* with falling oxygen. | Fish feeding cessation during HAB events "is recommended in most cases" [2, §9.3]. |
| `HAB-2` | Run aeration or oxygenation at the affected cages *(if fitted)*, as a supplement only. | *warn*, above all at night or when oxygen is falling. | Aeration may help against blooms that cause hypoxia, but neither aeration nor oxygenation alone typically prevents lethal effects [2, §9.4]. |
| `HAB-3` | Run airlift upwelling *(if fitted)* only after checking that deeper water is free of the bloom and not low in oxygen. | *warn*: a surface bloom at the farm. | Airlift upwelling is widely used, but needs deep water with less bloom and adequate oxygen; otherwise it pumps bloom cells into the cage [2, §9.5]. |
| `HAB-4` | Read and follow the official notice for the bay. | An official HAB or fishing-ban notice in force. | INSTM runs the REPHY toxic-phytoplankton network, and DGSV is the competent authority [5, slides 19, 21]. |
| `HAB-5` | Remove, count and record dead fish, and notify the regional veterinarian of any rise in mortality (see `DIS-2`). | During and after a bloom. | [1, p. 97]; mandatory notification of a rise in mortality [4, slide 26]. |

## 4. Storm

Strong wind, waves or currents forecast or in progress. A *warn* may rest on forecasts or an official notice (ADR 0001). Storm Harry in January 2026 is reported to have broken cages on the Tunisian coast (`docs/research/fish-threats.md`).

| ID | Action | When it applies | Source |
|---|---|---|---|
| `STM-1` | Reschedule net changes, mooring maintenance, diving and other heavy work away from the storm window. | *monitor* or *warn*: storm forecast within 48 h. | Daily tasks should be planned according to the sea-state forecast, avoiding heavy work such as net changes and mooring maintenance when bad weather is probable [1, p. 127]. |
| `STM-2` | Reduce or suspend feeding while the sea is rough. | *warn*: storm in progress. | Feeding should be adjusted to sea condition [1, p. 104]. |
| `STM-3` | Once it is safe, have moorings inspected. | After any storm *warn*. | Mooring inspections are due every six months "and also after intense weather and wave events" [1, p. 84]. |
| `STM-4` | Once it is safe, have every cage's nets, collar and sinker system checked for damage and escapes. | After any storm *warn*. | Every cage must be checked every day, above all its nets, and damaged nets lead to escapes [1, p. 85]. During storms the base net is the weak point [1, p. 74]. |

## 5. Sensor fault

A cage sensor reports a wrong value while the water is fine: drift, a stuck value, a gap or an impossible jump. The verdict about the water is always *benign*; the actions below go to the digest as a maintenance note.

| ID | Action | When it applies | Source |
|---|---|---|---|
| `SNS-1` | Check the reading at the cage with a hand-held oxygen and temperature meter. | Any suspected fault on an oxygen or temperature sensor. | Oxygen should be measured at the same time and place as temperature [6, p. 12]; a hand-held oxygen meter with a thermometer is standard equipment [1, p. 100]. |
| `SNS-2` | Clean and service the probe, or have it recalibrated. | Drift or a slowly diverging value. | Because probes are in direct contact with water, their maintenance is a common challenge for aquaculture sensor systems [10]. |
| `SNS-3` | Check the sensor's power and data link. | Gaps, or a stuck value. | Data loss from device or network errors is a recognised class of problem in aquaculture sensor systems [10]. |

## 6. Disease risk

Water conditions match a temperature window in which a known pathogen of sea bream or sea bass has caused outbreaks, or Tunisian farms' high-risk seasons (spring and autumn) [5, slides 28–29]. Disease risk alone allows at most *monitor*, and the system never diagnoses (ADR 0001).

| ID | Action | When it applies | Source |
|---|---|---|---|
| `DIS-1` | Remove, count and record dead fish every day, and record appetite and behaviour at feeding. | *monitor*: inside a disease window. | Dead fish must be periodically removed and counted; a change in the mortality pattern could indicate an outbreak [1, p. 97]. Feeding records should include appetite and behaviour [1, p. 105]. |
| `DIS-2` | If mortality rises or disease is suspected, notify the regional veterinarian (CRDA) at once. The CRDA takes samples, INSTM analyses them and DGSV is the competent authority. | Any rise in mortality, on any incident type. | Under the order of 31 July 2017 (Art. 26), a rise in mortality or a suspected regulated disease must be notified immediately to the competent authority; this applies to the owner and to anyone in charge of the animals [4, slide 26]. Roles in the chain: [5, slide 19]. |
| `DIS-3` | Adjust feeding to the fish's appetite. | *monitor*: inside a disease window. | Feeding rates should be adjusted for diseases and fish appetite [1, p. 104]. |
| `DIS-4` | Avoid adding stress: postpone non-urgent handling and avoid crowding. | *monitor*: inside a disease window. | Reducing stress and overcrowding is recommended to limit disease risk [7, §6]. |

## 7. Cold stress

Low water temperature. In sea bream, low temperature is linked to "winter syndrome", which causes low but constant mortality in winter, and *Pseudomonas anguilliseptica* outbreaks were seen below 16 °C [7, §§3.1.2, 4.1.2].

| ID | Action | When it applies | Source |
|---|---|---|---|
| `CLD-1` | Reduce the daily ration in line with the feeding table and the fish's appetite. | *monitor* or *warn*: temperature at the cold end of the range. | FAO's sea bream feeding table gives much lower daily rates at 13 °C than at 19–25 °C [1, p. 104]. |
| `CLD-2` | Remove, count and record dead fish, and notify the regional veterinarian of any rise in mortality (see `DIS-2`). | Any cold-stress verdict. | [1, p. 97]; [4, slide 26]; winter mortality pattern [7, §3.1.2]. |
| `CLD-3` | Avoid adding stress: postpone non-urgent handling. | *monitor* or *warn*. | Winter syndrome is linked to immunosuppression and a stress response [7, §3.1.2]; reducing stress is recommended to limit disease risk [7, §6]. |

## 8. Freshwater runoff

A drop in salinity, or a rise in turbidity, after heavy rain on the coast near the farm.

| ID | Action | When it applies | Source |
|---|---|---|---|
| `RUN-1` | Take salinity, temperature and oxygen readings at cage depth. | *monitor*: heavy rain or a salinity drop near the farm. | Significant salinity variations add stress and can make fish more susceptible to disease; freshwater inflow also changes coastal water temperature [1, p. 7]. |
| `RUN-2` | Reduce feeding while the water is turbid. | *monitor*: turbid water at the cages. | Some fish do not feed adequately in turbid water, and turbidity is most likely caused by runoff from land [1, p. 8]. |
| `RUN-3` | Have nets checked for damage from floating debris. | After a flood or heavy runoff. | Rivers may carry debris that can damage nets [1, p. 7]; nets must be inspected daily [1, p. 85]. |
| `RUN-4` | Have nets checked for fouling in the following weeks. | After heavy or repeated turbid runoff. | Silt deposited on nets serves as a substrate for fouling organisms and speeds up fouling [1, p. 8]; fouled nets lower oxygen in the cage [1, p. 76]. |

## Open questions

- **Equipment on Monastir farms.** No source says which farms have aeration, oxygenation, airlift or submersible cages. `HYP-1`, `HAB-2`, `HAB-3` and `HEAT-4` stay off until a farm says otherwise.
- **Who to call.** The CRDA → INSTM → DGSV chain and the duty to notify are sourced [4][5], but the CRDA's out-of-hours contact for Monastir is not. It belongs in farm configuration.
- **Runoff and blooms.** No source read for this file links runoff to later blooms in the bay, so the playbook suggests no bloom action after runoff. A bloom is handled by its own entry once signals show it.
- **The order of 31 July 2017** is cited from the DGSV presentation [4, slide 26]. The order's own text has not been read.
- **Farm review.** All of the above needs a farm manager's review before it drives real alerts.

## Sources

1. Cardia, F., Lovatelli, A. (2015). *Aquaculture operations in floating HDPE cages: a field handbook*. FAO Fisheries and Aquaculture Technical Paper 593. https://www.fao.org/4/i4508e/i4508e.pdf. Page numbers are the printed page numbers.
2. Hallegraeff, G. M., Anderson, D. M., Davidson, K., Gianella, F., Hansen, P. J., Hégaret, H., Iwataki, M., Larsen, T. O., Mardones, J., MacKenzie, L., Rensel, J. E. (2023). *Fish-killing marine algal blooms: causative organisms, ichthyotoxic mechanisms, impacts and mitigation*. IOC Manuals and Guides 93, UNESCO. https://doi.org/10.25607/OBP-1964. Copy read: https://backend.orbit.dtu.dk/ws/files/348821976/387393eng.pdf. Chapter 9, pp. 57–58.
3. ADR 0001, *Fixed dispatch and guardrail-bounded verdicts* — [`docs/adr/0001-fixed-dispatch-and-guardrail-bounded-verdicts.md`](adr/0001-fixed-dispatch-and-guardrail-bounded-verdicts.md). Cited in the text as "ADR 0001".
4. Tliba, I., Chérif, A. (DGSV, Ministry of Agriculture) (2023). *Contrôle vétérinaire officiel zoosanitaire des élevages aquacoles* (slides; listed in `docs/research/fish-threats.md` as *Gouvernance & gestion de la santé des animaux aquatiques en Tunisie*). WOAH North Africa Regional Aquatic Animal Health Network, Tunis. https://rr-africa.woah.org/app/uploads/2023/05/14-tliba.pdf
5. Chérif, N. (INSTM) (2023). *INSTM's contribution as a national laboratory for diagnosis of aquatic animal diseases and food security* (slides). WOAH Africa. https://rr-africa.woah.org/app/uploads/2023/12/22-cherif.pdf
6. Noble, C. et al. (2026). Welfare indicators for aquaculture research: toolboxes for five farmed European fish species. *Reviews in Aquaculture* 18: e70109. https://doi.org/10.1111/raq.70109. Open-access copy read: https://www.stir.ac.uk/research/hub/file/2208844. Page number is the PDF page.
7. Cascarano, M. C., Stavrakidis-Zachou, O., Mladineo, I., Thompson, K. D., Papandroulakis, N., Katharios, P. (2021). Mediterranean aquaculture in a changing climate: temperature effects on pathogens and diseases of three farmed fish species. *Pathogens* 10(9): 1205. https://pmc.ncbi.nlm.nih.gov/articles/PMC8466566/
8. Martos-Sitcha, J. A., Simó-Mirabet, P., de las Heras, V., Calduch-Giner, J. À., Pérez-Sánchez, J. (2019). Tissue-specific orchestration of gilthead sea bream resilience to hypoxia and high stocking density. *Frontiers in Physiology* 10: 840. https://doi.org/10.3389/fphys.2019.00840 (abstract).
9. Atalah, J., Ibañez, S., Aixalà, L., Barber, X., Sánchez-Jerez, P. (2024). Marine heatwaves in the western Mediterranean: considerations for coastal aquaculture adaptation. *Aquaculture* 588: 740917. https://doi.org/10.1016/j.aquaculture.2024.740917 (abstract).
10. Rastegari, H. et al. (2023). Internet of Things in aquaculture: a review of the challenges and potential solutions based on current and future trends. *Smart Agricultural Technology* 4: 100187. https://doi.org/10.1016/j.atech.2023.100187 (abstract).
