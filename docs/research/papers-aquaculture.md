# Papers: AI for aquaculture water quality

Ticket: [#9](https://github.com/mc2068/tunisia-fishfarm-ai/issues/9)

## Question

Which research papers on AI for aquaculture water quality should inform this project, and what does each one give us?

## Summary

Fifteen papers, each checked against its DOI record (title, authors, venue, year). They fall into six groups: framing reviews, dissolved-oxygen forecasting, anomaly detection on sensor streams, harmful-algal-bloom detection, sea bream and sea bass stress in relation to water conditions, and digital-twin / IoT architectures.

The most directly reusable results are:

- **Cage-level hypoxia forecasting works with oxygen history alone.** A single gradient-boosted model over 112 net-pen cages forecasts hypoxia 1–24 h ahead and converts the forecast into an event probability (Cerqueira et al., 2024).
- **Sea bream welfare degrades well above zero oxygen.** At 25–27 °C, 42–43 % O2 saturation (3.0 mg/L) cuts feed intake and growth and raises cortisol, more so at high stocking density (Martos-Sitcha et al., 2019).
- **Western Mediterranean cages now sit above the welfare thermal threshold in summer.** Marine heatwaves are three times more frequent than in the 1980s, so temperature rules must be depth-aware (Atalah et al., 2024).
- **LSTM autoencoders are a sound baseline for univariate temperature and oxygen anomaly detection** (Petkovski & Shehu, 2023).
- **Sentinel-3 OLCI reflectances plus an SVM detect a toxic diatom bloom with AUC 0.80**, and the bloom signal correlates poorly with chlorophyll-a, so chlorophyll alone is a weak HAB proxy (González Vilas et al., 2024).

No peer-reviewed paper was found that applies machine learning to water quality at Tunisian cage farms. The only Tunisian cage-water study in the list is a 2017 environmental assessment of Monastir Bay.

## Findings

### 1. Framing: precision fish farming and AI reviews

**Føre, M., Frank, K., Norton, T., Svendsen, E., Alfredsen, J. A., Dempster, T., Eguiraun, H., Watson, W., Stahl, A., Sunde, L. M., Schellewald, C., Skøien, K. R., Alver, M. O., & Berckmans, D. (2018).** Precision fish farming: A new framework to improve production in aquaculture. *Biosystems Engineering*, 173, 176–193.
Link: https://doi.org/10.1016/j.biosystemseng.2017.10.014

Introduces Precision Fish Farming (PFF): applying control-engineering principles from precision livestock farming to sea-cage production so that farms move from experience-based to knowledge-based operation. The paper reviews candidate sensing technologies and works through four case studies (biomass, feeding, parasites, crowding). It predates 2019 but is the standard framing reference for the field.

**What we borrow:** the PFF loop of *observe → interpret → decide → act*, with the farm manager closing the loop. This matches our split, where the system observes and interprets, issues a verdict, and the farm manager decides and acts. It also justifies the "inform, never actuate" boundary in `CONTEXT.md`.

**Yang, X., Zhang, S., Liu, J., Gao, Q., Dong, S., & Zhou, C. (2021).** Deep learning for smart fish farming: applications, opportunities and challenges. *Reviews in Aquaculture*, 13(1), 66–90.
Link: https://doi.org/10.1111/raq.12464

Reviews deep-learning applications in aquaculture, including fish identification, behaviour analysis, feeding decisions, biomass estimation and water-quality prediction. It concludes that automatic feature extraction is the main gain. The main bottleneck is the need for large labelled datasets.

**What we borrow:** the labelled-data constraint. We have no labelled anomaly history for Tunisian cages, so detection must start with rules plus unsupervised models. Supervised deep models should wait until verdicts accumulate as labels.

### 2. Dissolved-oxygen and temperature forecasting

**Liu, Y., Zhang, Q., Song, L., & Chen, Y. (2019).** Attention-based recurrent neural networks for accurate short-term and long-term dissolved oxygen prediction. *Computers and Electronics in Agriculture*, 165, 104964.
Link: https://doi.org/10.1016/j.compag.2019.104964

Compares five attention-based RNNs (input, temporal, DARNN, GeoMAN and spatio-temporal attention) with five baselines for dissolved-oxygen (DO) prediction at horizons from about 1 h to 48 h on a real aquaculture dataset. Attention models were more accurate at both short and long horizons. Most earlier work had reported good results only for short horizons.

**What we borrow:** the horizon set (1 h, 2 h, 8 h, 24 h, 48 h) as the evaluation grid for any DO forecaster, and spatio-temporal attention as the upgrade path once several cages per farm produce correlated series.

**Cerqueira, V., Pimentel, J., Korus, J., Bravo, F., Amorim, J., Oliveira, M., Swanson, A., Filgueira, R., Grant, J., & Torgo, L. (2024).** Forecasting ocean hypoxia in salmonid fish farms. *Frontiers in Aquaculture*, 3, 1365123.
Link: https://doi.org/10.3389/faquc.2024.1365123

Uses DO logs from 14 marine net-pen farms (112 cages, 2017–2023, sampled every 1–3 min and aggregated to hourly medians) to forecast DO 1–24 h ahead. A single global LightGBM model uses 24 hourly lags. The forecast is converted to a hypoxia probability with a Normal CDF, using each cage's historical spread. Hypoxia is defined as DO < 7 mg/L, a salmon-specific value. Wind, air temperature, solar radiation and upwelling inputs did not improve accuracy. On the farms with frequent events, recall was roughly 60–85 %, with 5–8 h average lead time.

**What we borrow:** the overall design for our first forecaster: one global model across cages, hourly aggregation, oxygen lags only, and a forecast converted to an exceedance probability rather than a hard class. We also borrow the event-level metrics (recall, false-alarm rate per 100 days, anticipation time) for scoring anomalies. The 7 mg/L threshold must not be copied; sea bream and sea bass need their own (see section 5).

**Wang, Y., Song, J., Li, X., & Zhong, G. (2025).** Deep Learning-Based Rolling Forecasting of Dissolved Oxygen in Shandong Peninsula Coastal Waters. *Water*, 17(21), 3102.
Link: https://doi.org/10.3390/w17213102

Compares AutoARIMA, XGBoost, LSTM, GRU, TCN, Transformer and an ensemble on hourly DO from three coastal buoys in marine-ranching areas, using multi-step rolling forecasts. The ensemble was the most robust, with MAPE below 4 % on all three buoys. It was deployed as an end-to-end early-warning system covering data acquisition, prediction, hypoxia-risk flagging and alert dissemination, with 1–3 day forecasts.

**What we borrow:** a published model shortlist and a precedent for a deployed buoy-to-alert pipeline, which is the same shape as ours. The ensemble result argues for keeping several cheap forecasters and combining them, not betting on one architecture.

### 3. Anomaly detection on sensor streams

**Petkovski, A., & Shehu, V. (2023).** Anomaly Detection on Univariate Sensing Time Series Data for Smart Aquaculture Using Deep Learning. *SEEU Review*, 18(1), 1–16.
Link: https://doi.org/10.2478/seeur-2023-0030

Compares an autoencoder, a variational autoencoder, an LSTM autoencoder and a spectral-residual CNN (SR-CNN) on real IoT aquaculture sensor series for temperature, dissolved oxygen and pH. The LSTM autoencoder performed best on temperature and DO; SR-CNN performed best on pH.

**What we borrow:** the LSTM autoencoder as the learned anomaly detector for temperature and DO streams, layered beside the rule-based thresholds in our definition of **Anomaly**. SR-CNN is a candidate if pH is added. It also suggests evaluating one model per parameter before attempting a multivariate model.

### 4. Harmful-algal-bloom detection and forecasting

**Cruz, R. C., Reis Costa, P., Vinga, S., Krippahl, L., & Lopes, M. B. (2021).** A Review of Recent Machine Learning Advances for Forecasting Harmful Algal Blooms and Shellfish Contamination. *Journal of Marine Science and Engineering*, 9(3), 283.
Link: https://doi.org/10.3390/jmse9030283

Reviews ML methods for forecasting HABs and shellfish biotoxin contamination, covering autoregressive models, SVMs, random forests, probabilistic graphical models and neural networks. Models have grown more complex as multi-source data (in situ, satellite, meteorological) became available, with neural networks now at the forefront.

**What we borrow:** the model families a HAB specialist could use, ordered by data requirement. Autoregressive and random-forest baselines fit our data volume; neural networks become an option later. The review also supports treating HAB risk as a forecast from several inputs, not a single satellite threshold.

**González Vilas, L., Spyrakos, E., Pazos, Y., & Torres Palenzuela, J. M. (2024).** A New Algorithm Using Support Vector Machines to Detect and Monitor Bloom-Forming *Pseudo-nitzschia* from OLCI Data. *Remote Sensing*, 16(2), 298.
Link: https://doi.org/10.3390/rs16020298

Trains an SVM (PNOI) on Sentinel-3 OLCI reflectances from 260 images and 4,607 in situ match-ups on the Galician coast. On an independent test set, the bloom/no-bloom model reached AUC 0.80, sensitivity 0.72 and specificity 0.79. PNOI correlates only weakly with in situ chlorophyll-a. The authors use it to monitor bloom evolution between weekly ground samples.

**What we borrow:** two points. First, OLCI band reflectances, not only the chlorophyll-a product, should be available to the HAB specialist. Second, a high-chlorophyll reading alone is weak evidence of a toxic bloom, so a chlorophyll anomaly should lead to a *monitor* verdict, not a *warn*, unless other evidence agrees. The study area is Atlantic, so the SVM itself is not transferable to the Gulf of Hammamet without local match-ups.

### 5. Sea bream and sea bass stress and mortality versus water conditions

**Martos-Sitcha, J. A., Simó-Mirabet, P., de las Heras, V., Calduch-Giner, J. À., & Pérez-Sánchez, J. (2019).** Tissue-Specific Orchestration of Gilthead Sea Bream Resilience to Hypoxia and High Stocking Density. *Frontiers in Physiology*, 10, 840.
Link: https://doi.org/10.3389/fphys.2019.00840

A 3-week trial on *Sparus aurata* at 25–27 °C crossing normoxia (> 85 % O2 saturation, > 5.5 mg/L) with moderate hypoxia (42–43 % saturation, 3.0 mg/L) and two stocking densities (9.5 and 19 kg/m³). Moderate hypoxia reduced feed intake and growth, and high density amplified the effect. Plasma cortisol was highest in the high-density hypoxic group.

**What we borrow:** a species-specific, summer-temperature reference point. At 25–27 °C, sustained DO around 3 mg/L (about 40 % saturation) is a welfare problem for sea bream, and density makes it worse. This anchors the *warn* band of the DO rule. The paper gives no single limiting saturation value, so the exact threshold remains a decision for the threshold ticket.

**Cascarano, M. C., Stavrakidis-Zachou, O., Mladineo, I., Thompson, K. D., Papandroulakis, N., & Katharios, P. (2021).** Mediterranean Aquaculture in a Changing Climate: Temperature Effects on Pathogens and Diseases of Three Farmed Fish Species. *Pathogens*, 10(9), 1205.
Link: https://doi.org/10.3390/pathogens10091205

Reviews the principal diseases of gilthead sea bream, European sea bass and meagre in the Mediterranean and links each to the water temperatures at which outbreaks were reported. Examples include sea bream "winter syndrome" below about 16 °C, and summer outbreaks of photobacteriosis and vibriosis. The authors note that outbreak-temperature data are scarce and fragmented.

**What we borrow:** temperature is a disease-risk signal at both ends of the range, not only a heat-stress signal. A disease-risk specialist can map the current cage temperature to the pathogens the review associates with that range. Investigations can then cite disease risk as evidence for a *monitor* verdict.

**Atalah, J., Ibañez, S., Aixalà, L., Barber, X., & Sánchez-Jerez, P. (2024).** Marine heatwaves in the western Mediterranean: Considerations for coastal aquaculture adaptation. *Aquaculture*, 588, 740917.
Link: https://doi.org/10.1016/j.aquaculture.2024.740917

Uses ocean reanalysis products to track warming and marine heatwaves at western Mediterranean fish-farm sites over four decades. Warming reaches 0.75 °C per decade in places. Heatwaves are three times more frequent and about 50 % longer than in the 1980s, and the 2022 event had anomalies up to 4.2 °C. The depth at which sea bream and sea bass welfare thermal thresholds are exceeded is increasing by 4.3 m per decade, and onset is 5–6 days earlier per decade. The authors suggest submerging pens to about 20 m (bream) and 15 m (bass).

**What we borrow:** the method of applying species welfare thresholds to ocean reanalysis profiles at farm coordinates. This is the same class of public data our ocean-forecast specialist will read. Temperature rules should be evaluated at cage depth, not only at the surface, and a heatwave flag should be an input to every summer investigation.

**Challouf, R., Hamza, A., Mahfoudhi, M., Ghozzi, K., & Bradai, M. N. (2017).** Environmental assessment of the impact of cage fish farming on water quality and phytoplankton status in Monastir Bay (eastern coast of Tunisia). *Aquaculture International*, 25, 2275–2292.
Link: https://doi.org/10.1007/s10499-017-0187-1

A field assessment of water quality and phytoplankton around the sea-cage farms of Monastir Bay, Tunisia's main offshore farming zone. The abstract is not openly accessible, so this entry is limited to the scope stated in the DOI record. It is not an AI paper. It is included because it is the only peer-reviewed cage water-quality study found for one of the project's three sites.

**What we borrow:** local water-quality and phytoplankton reference data for Monastir, used to calibrate the simulated cage sensors and sanity-check public-data baselines. The full text must be obtained before any of its values are used.

### 6. Digital twins and IoT monitoring architectures

**Ubina, N. A., Lan, H.-Y., Cheng, S.-C., Chang, C.-C., Lin, S.-S., Zhang, K.-X., Lu, H.-Y., Cheng, C.-Y., & Hsieh, Y.-Z. (2023).** Digital twin-based intelligent fish farming with Artificial Intelligence Internet of Things (AIoT). *Smart Agricultural Technology*, 5, 100285.
Link: https://doi.org/10.1016/j.atech.2023.100285

Designs a digital-twin infrastructure on IoT, cloud and AI layers, with four twin services: feeding, metric estimation (count, size, weight), environmental monitoring (water condition, net holes, algae) and health monitoring (vitality, mortality, disease). Each service hosts several AI services. A web and mobile prototype exposes the virtual farm.

**What we borrow:** the "twin service" decomposition. Our digital twin should render the same objects the investigation pipeline produces (readings, anomalies, verdicts), grouped per service, instead of a separate model. Environmental and health monitoring map onto our current scope; feeding and metric estimation are out of scope.

**Lan, H.-Y., Ubina, N. A., Cheng, S.-C., Lin, S.-S., & Huang, C.-T. (2022).** Digital Twin Architecture Evaluation for Intelligent Fish Farm Management Using Modified Analytic Hierarchy Process. *Applied Sciences*, 13(1), 141.
Link: https://doi.org/10.3390/app13010141

Derives a five-layer digital-twin architecture for fish farms from a literature review. A modified analytic hierarchy process (AHP) ranks user requirements and deployment strategies, and a cloud-based prototype is reported to improve farm-management efficiency.
**What we borrow:** a five-layer reference architecture to check our component boundaries against. The AHP method can also be used if we need to rank which twin features to build first with farm-manager input.

**Rastegari, H., Nadi, F., Lam, S. S., Ikhwanuddin, M., Kasan, N. A., Rahmat, R. F., & Mahari, W. A. W. (2023).** Internet of Things in aquaculture: A review of the challenges and potential solutions based on current and future trends. *Smart Agricultural Technology*, 4, 100187.
Link: https://doi.org/10.1016/j.atech.2023.100187

Reviews IoT prototypes for aquaculture from the preceding five years. It groups the challenges as probe maintenance (biofouling, addressed by self-cleaning designs), infrastructure (power, connectivity), data (loss from device and network faults) and perception (farmer adoption). It proposes energy harvesting, satellite or offline operation, and software methods for missing data.

**What we borrow:** a failure catalogue for the cage-sensor simulator. Simulated streams should include biofouling drift, gaps from link loss and stuck values. Every investigation should first ask whether a reading could be a sensor fault before treating it as a water event.

## Implications for this project

1. **First forecaster:** follow Cerqueira et al. (2024): one global gradient-boosted model over all cages, hourly DO lags, and a probability of crossing a species threshold. Evaluate on the Liu et al. (2019) horizon grid with event-level metrics. Deep and ensemble models (Wang et al., 2025) are the second step.
2. **DO thresholds must be species- and temperature-specific.** The salmon 7 mg/L value does not apply. Martos-Sitcha et al. (2019) puts sea bream welfare harm at about 3 mg/L (about 40 % saturation) at 25–27 °C. The final rule set belongs to the threshold research ticket and should cite this paper.
3. **Temperature rules need depth and heatwave context** (Atalah et al., 2024), and both warm and cold ends carry disease risk (Cascarano et al., 2021). This argues for an ocean-forecast specialist and a disease-risk specialist as separate lines of enquiry.
4. **Anomaly detection = rules + LSTM autoencoder per parameter** (Petkovski & Shehu, 2023). The lack of labels (Yang et al., 2021) means verdicts should be stored in a form that can later serve as training labels.
5. **HAB evidence from satellites is supporting, not decisive** (González Vilas et al., 2024; Cruz et al., 2021). A chlorophyll anomaly alone should not produce a *warn* verdict.
6. **Sensor-fault checks come first** in every investigation (Rastegari et al., 2023), and the simulator must generate realistic fault modes.
7. **Digital twin as a view over shared state** (Ubina et al., 2023; Lan et al., 2022), organised by service, not a parallel simulation.
8. **Local evidence gap:** no AI water-quality study for Tunisian cages was found. Challouf et al. (2017) is the only local cage water-quality baseline, and its full text should be obtained before its values are used.

## Sources

- Atalah et al. (2024), *Aquaculture* 588, 740917 — https://doi.org/10.1016/j.aquaculture.2024.740917
- Cascarano et al. (2021), *Pathogens* 10(9), 1205 — https://doi.org/10.3390/pathogens10091205
- Cerqueira et al. (2024), *Frontiers in Aquaculture* 3, 1365123 — https://doi.org/10.3389/faquc.2024.1365123
- Challouf et al. (2017), *Aquaculture International* 25, 2275–2292 — https://doi.org/10.1007/s10499-017-0187-1
- Cruz et al. (2021), *Journal of Marine Science and Engineering* 9(3), 283 — https://doi.org/10.3390/jmse9030283
- Føre et al. (2018), *Biosystems Engineering* 173, 176–193 — https://doi.org/10.1016/j.biosystemseng.2017.10.014
- González Vilas et al. (2024), *Remote Sensing* 16(2), 298 — https://doi.org/10.3390/rs16020298
- Lan et al. (2022), *Applied Sciences* 13(1), 141 — https://doi.org/10.3390/app13010141
- Liu et al. (2019), *Computers and Electronics in Agriculture* 165, 104964 — https://doi.org/10.1016/j.compag.2019.104964
- Martos-Sitcha et al. (2019), *Frontiers in Physiology* 10, 840 — https://doi.org/10.3389/fphys.2019.00840
- Petkovski & Shehu (2023), *SEEU Review* 18(1), 1–16 — https://doi.org/10.2478/seeur-2023-0030
- Rastegari et al. (2023), *Smart Agricultural Technology* 4, 100187 — https://doi.org/10.1016/j.atech.2023.100187
- Ubina et al. (2023), *Smart Agricultural Technology* 5, 100285 — https://doi.org/10.1016/j.atech.2023.100285
- Wang et al. (2025), *Water* 17(21), 3102 — https://doi.org/10.3390/w17213102
- Yang et al. (2021), *Reviews in Aquaculture* 13(1), 66–90 — https://doi.org/10.1111/raq.12464

Bibliographic details for every entry were confirmed against the Crossref DOI record. Summaries draw on the publisher abstract or full text where it was openly accessible (Semantic Scholar, OpenAlex, publisher pages).
