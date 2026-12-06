# Competitive landscape: aquaculture monitoring and decision support

Ticket: [#4 Who already sells aquaculture monitoring?](https://github.com/mc2068/tunisia-fishfarm-ai/issues/4)
Sources accessed: December 2026.

## Question

Who already sells water-quality monitoring and decision support to fish farms, and where are the gaps an agentic, WhatsApp-first tool could fill?

## Summary

- The market is led by **hardware-first sensor platforms** (Innovasea, OxyGuard, YSI, AKVA group, ScaleAQ) and **camera-plus-sensor startups** (GoSmart). Their software shows readings on dashboards and raises **threshold alarms** by SMS, email or app. Their "AI" is mostly biomass estimation, feeding control or production planning, not explanation of water-quality events.
- **Forecasting dissolved oxygen** is the closest overlap with this project. BiOceanOr (France) sells sensor-agnostic oxygen forecasts and harmful-algal-bloom tools, and supplies the 48-hour low-oxygen forecasts inside Innovasea's Realfish Pro. Satellite services (Umitron Pulse, the Greek research platform Aquasafe) show that public ocean data can feed farm-level warnings without on-site hardware.
- **North Africa is thinly served.** OxyGuard is the only vendor reviewed with a listed Tunisian distributor (Air Liquide Tunisie). Innovasea runs a Mediterranean office in Athens. The Maghreb startups found (AquaDeep in Tunisia, FirmaTECH in Algeria, Conative Labs in Egypt) target hatcheries, ponds or early prototypes, not sea cages. A 2022 report on Tunisian aquaculture says AI and cage cameras are not yet used because of high investment cost.
- **No product reviewed documents WhatsApp delivery, alerts in Arabic or Tunisian Darja, a written explanation of why an alert fired, or a conversational follow-up.** These are the main differentiators open to this project, together with running without proprietary hardware.

## Findings

### 1. Sensor platforms from established equipment vendors

**Innovasea (aquaMeasure, aquaHub, Realfish Pro).** Wireless aquaMeasure sensors report dissolved oxygen, temperature and other parameters "pen-by-pen and site-wide" through a solar-powered aquaHub gateway to the cloud; current profilers, weather stations and tide data complete the picture, and users can "set custom alerts for critical changes" [1]. The Realfish Pro overview states that alerts "can be sent via SMS, mobile app and email" [2]. As reported in November 2024, Realfish Pro also shows dissolved oxygen forecasts built with BiOceanOr that warn of "low DO events up to 48 hours before they occur", combining weather and oceanographic models with sensor data and AI; at the time Realfish Pro was "active on more than 700 sites, in 25 countries" [3]. The forecasts appear in an interactive chart with custom thresholds; other channels are not mentioned for this feature [3]. For the Mediterranean, Innovasea lists wireless DO, temperature and salinity sensors, biomass cameras with "dynamic algorithms for sea bass and seabream", and an office in Athens [4]. Pricing is not public ("Contact Sales", "Request a demo") [4].

**OxyGuard (Pacific, Commander, Cobália).** The Danish vendor sells probes, handhelds and monitoring and control systems [5]. Pacific is a modular measuring and control system for up to 20 wired or wireless probes covering DO, pH, ORP, CO2, temperature, salinity, total gas pressure and ozone; a separate SMS add-on module "sends you a text when there's an alarm", and a web interface gives access from a computer or smartphone [6]. Cobália is OxyGuard's cloud platform for farm data, planning and production control, with an AI feature for "planning, forecasting, and operational performance" [7]; the Pacific page describes it as a cloud data capture and storage solution connected to Pacific and Commander [6]. OxyGuard lists certified distributors in more than 65 countries [5], including **Air Liquide Tunisie** in Tunisia and distributors in Greece, Italy, Spain, Turkey and Malta [8]. Pricing is not public [5][7].

**YSI (IQ SensorNet, HydroSphere).** YSI sells handheld meters, the IQ SensorNet 2020 controller for up to 20 parameters, optical DO sensors and monitoring buoys, measuring DO, pH, conductivity, salinity, chlorophyll, blue-green algae, ammonium and more; alarms trigger when conditions fall below user-defined standards [9]. Its HydroSphere cloud platform provides "parameter-based threshold alarms with intelligent escalation pathways", delivered "via email or text" [10]. Pricing is on request [9][10]. The aquaculture page lists cages among applications but does not mention the Mediterranean [9].

**AKVA group (environmental sensors, AKVA connect).** AKVA sells multi-sensors, oxygen sensors and an oceanographic buoy measuring temperature, oxygen, salinity, pH and current; data flows into AKVA connect, which can "automatically control feeding" from these parameters [11]. The product page does not describe alert channels, pricing or Mediterranean presence [11].

**ScaleAQ (Orbit One).** Trondheim-based ScaleAQ's Orbit One combines a camera for lice counting, biomass, welfare and feeding with a multisensor for oxygen, salinity, temperature and depth [12]. Alerting and pricing are not described; listed locations are Norway and Chile [12]. ScaleAQ Software is a partner of BiOceanOr [13].

### 2. Analytics, forecasting and camera startups

**BiOceanOr (France).** BiOceanOr uses AI to predict water-quality parameters "such as dissolved oxygen levels" and raised a €2.5 million first round in June 2023 with EU BlueInvest support; its range covers salmon, sea bass, bream, tilapia, shrimp and algae [13]. Its site lists AquaCHECK, AquaFORECAST, VIGIBLOOM and AquaLYTICS, a "12 h-horizon Oxygen forecast" with about 0.5 mg/L average accuracy, inputs from "real-time sensors, open, satellites, or sampling data", deployments in "10+ countries", and use cases including Mediterranean fish farming in France [14]. Alert channels and pricing are not stated [14]. It is the most direct functional competitor: software-only, sensor-agnostic, oxygen-focused.

**GoSmart (Israel).** Founded in 2020, GoSmart sells a submersible, solar-charged unit with a biomass camera and oxygen and temperature sensors, running edge AI on NVIDIA Jetson; Skretting deployed it across eight southern European countries [15]. A December 2025 report describes it as built for sea bass and sea bream producers who found existing systems "too complex and costly", with algorithms for bream, bass, trout and salmon, deployment in nine countries including Spain, Italy, Greece, Cyprus and Türkiye, and a monthly subscription whose price is not given [16]. Farmers see feeding and growth data on a web application, including from their phone [15][16].

### 3. Satellite and public-data services

**Umitron Pulse (Singapore/Japan).** Launched in July 2020, Pulse maps water temperature, salinity, dissolved oxygen, chlorophyll and wave height from satellite data, updated daily, with a 48-hour forecast; a basic version was free with a paid subscription for extra features [17]. Copernicus Marine lists it as a global use case built on its physics, wave and biogeochemistry products [18]. An Android app followed in November 2020 [19]. None of these sources mention alerts [17][19]. **Current availability is unverified:** the service address `pulse.umitron.com` did not resolve in December 2026, and Umitron's current English homepage does not mention Pulse.

**Aquasafe (Greece, research).** Built by the University of the Aegean, the Hellenic Centre for Marine Research and Geospatial Enabling Technologies, Aquasafe is a web platform combining Sentinel-1/2/3 and Copernicus Marine data with in-situ data and a Dynamic Energy Budget growth model [20]. It defines five warning indicators (algal blooms, sea surface temperature, dissolved-oxygen saturation, fish growth, and wind speed and gusts) with thresholds, and shows alerts on an "Alerts" page in the platform [20]. The authors note that dissolved oxygen is not optically active and can only be estimated indirectly from satellite data [20]. It was funded by EU regional funds and Greek national funds (project T2EDK-02687) and is a research output, not a priced product [20].

**Undersee (Portugal, EU project).** A 2019 Horizon 2020 SME project by MATEREOSPACE combined plug-and-play sensors, a cloud platform, automated anomaly alarms and Copernicus-based harmful-algal-bloom forecasting, sold as a platform-as-a-service, starting in Portugal and targeting Spain, Greece, Italy and other EU producers [21]. Pricing is not public [21].

### 4. North Africa and comparable small-farm projects

**Tunisia, market context.** Tunisia's main marine aquaculture zone is in the Monastir governorate; a 2022 report states that innovative tools such as AI and cage surveillance cameras are not yet used "en raison de leur coût d'investissement élevé", and that the UNIDO-implemented SwitchMed II project was testing a camera system for biomass and feed intake with data on mobile devices for cage workers [22].

**AquaDeep (Tunisia).** A Tunisian startup selling computer-vision larva counting to hatcheries, with recommendations for oxygen and feed per tank; it works with the country's largest hatchery and was preparing a €1 million raise in 2024, targeting Mediterranean and MENA markets [23]. It does not address sea-cage water quality [23].

**FirmaTECH (Algeria).** A 2023 entry in the TotalEnergies Startupper challenge describing water-quality sensors managed through a mobile app, AI fish-health classification and automatic actuators for small-scale farms; no alert channel or deployment is described [24]. This is a self-submitted competition profile.

**Conative Labs, Nilebot (Egypt).** A UNICEF Innovation Fund company measuring oxygen, temperature, salinity and acidity, sharing data on a website and notifying users by SMS in emergencies; it reported working with 40 fish farms in 2018 [25].

**KMFRI and ShoShin early-warning system (Kenya), comparable model.** On Lake Victoria, underwater sensors feed cloud-hosted AI that sends SMS alerts with actions such as "slow feeding" or "move cages" to more than 300 cage farmers; the first alert came in February 2026 [26]. It is not a competitor in the Mediterranean, but it is the closest example found of actionable, phone-delivered alerts for small cage farms.

### Comparison table

| Product (organisation, base) | Type | What it measures | What the "AI" does | How it alerts | Pricing | Mediterranean / North Africa presence |
|---|---|---|---|---|---|---|
| aquaMeasure + Realfish Pro (Innovasea) | Own sensors + cloud | DO, temperature, salinity, currents, weather, tides [1][4] | Biomass cameras for bass/bream; 48 h DO forecast with BiOceanOr [3][4] | SMS, mobile app, email; custom thresholds [1][2] | Not public [4] | Athens office; bream/bass focus [4] |
| Pacific / Commander + Cobália (OxyGuard, Denmark) | Own sensors + control + cloud | DO, pH, ORP, CO2, temperature, salinity, TGP, O3 [6] | Planning and forecasting in Cobália [7] | SMS add-on module; web interface [6] | Not public [5][7] | Distributor in Tunisia (Air Liquide Tunisie); Greece, Italy, Spain, Turkey, Malta [8] |
| IQ SensorNet + HydroSphere (YSI) | Own sensors + cloud | DO, pH, conductivity, salinity, chlorophyll, algae, ammonium and more [9] | Not described; threshold alarms with escalation [10] | Email or text [10] | Not public (on request) [9][10] | Not stated [9] |
| Environmental sensors + AKVA connect (AKVA group) | Own sensors + farm software | Temperature, oxygen, salinity, pH, current [11] | Automatic feeding control from parameters [11] | Not stated [11] | Not public [11] | Not stated [11] |
| Orbit One (ScaleAQ, Norway) | Camera + multisensor | Oxygen, salinity, temperature, depth; lice, biomass [12] | Lice counting, biomass, welfare [12] | Not stated [12] | Not public [12] | Not stated; Norway and Chile [12] |
| AquaFORECAST, VIGIBLOOM and others (BiOceanOr, France) | Software, sensor-agnostic | Uses any sensor, open, satellite or sampling data [14] | 12 h oxygen forecast; algal-bloom and feed tools [14] | Not stated [14] | Not public [13][14] | French Mediterranean use case; 10+ countries [14] |
| GoSmart (GoSmart, Israel) | Camera + sensors, subscription | Biomass, growth, oxygen, temperature [15][16] | Edge biomass and appetite analysis [15][16] | Web application, phone [15][16] | Monthly subscription; amount not public [16] | Spain, Italy, Greece, Cyprus, Türkiye [16] |
| Pulse (Umitron, Singapore/Japan) | Satellite data service | Temperature, salinity, DO, chlorophyll, waves [17] | 48 h forecast [17] | None documented [17][19] | Free basic tier + paid plan (2020) [17] | Global coverage [18]; current availability unverified |
| Aquasafe (Univ. Aegean, HCMR, GET, Greece) | Research platform | Satellite + in-situ: SST, chlorophyll-a, DO estimate, oil films, wind [20] | Growth model, spatial interpolation, threshold indicators [20] | In-platform alerts page [20] | Research output, not sold [20] | Greece [20] |
| Undersee (MATEREOSPACE, Portugal) | Sensors + cloud, EU SME project (2019) | pH, temperature, oxygen, salinity, pollutants [21] | Anomaly alarms; algal-bloom forecasting with Copernicus [21] | Automated alarms; channel not stated [21] | Platform-as-a-service; not public [21] | Portugal, then EU producers incl. Spain, Greece, Italy [21] |
| AquaDeep (Tunisia) | Hatchery computer vision | Larva counts; oxygen and feed advice per tank [23] | Image-based counting and estimation [23] | Not stated [23] | Not public [23] | Tunisia; targets Mediterranean and MENA [23] |
| Nilebot (Conative Labs, Egypt) | Own sensors + web | Oxygen, temperature, salinity, acidity [25] | Not described [25] | Website; SMS in emergencies [25] | Not public [25] | Egypt and MENA, 40 farms (2018) [25] |
| FirmaTECH (Algeria) | Concept / early stage | Water quality via sensors [24] | Fish-health classification [24] | Mobile app; alerts not described [24] | Not public [24] | Algeria [24] |

## Implications for this project

1. **Do not compete on sensors.** Five established vendors already sell cage sensors with threshold alarms, and two of them (OxyGuard, Innovasea) have a regional channel. The system should read from whatever a farm already has, and work on public data alone when a farm has no sensors, as Aquasafe and Pulse show is possible [17][20].
2. **Oxygen forecasting is not a differentiator on its own.** BiOceanOr and Innovasea already sell 12 to 48-hour oxygen forecasts [3][14]. The project's value has to come from what happens around the forecast: the **investigation**, the **evidence** and the delivery.
3. **Treat satellite oxygen as weak evidence.** Satellite products estimate surface conditions and dissolved oxygen only indirectly [20]; a specialist using them should report lower confidence than one reading a cage sensor. This supports the verdict-with-confidence design in `CONTEXT.md`.
4. **Cost is the adoption barrier in Tunisia.** The available report attributes non-adoption of AI and cameras to high investment cost [22], and GoSmart's own pitch rests on existing systems being "too complex and costly" [16]. A hardware-free entry tier is consistent with this.
5. **Phone-delivered, actionable alerts work for small cage farms.** The Lake Victoria system reached over 300 farmers by SMS with concrete actions [26]; this is the closest reference design and an input to ticket #11 (the farm manager's worst night).

### Differentiators for this project

- **WhatsApp-first delivery.** Every product reviewed alerts through SMS, email, a vendor app or a dashboard [2][6][10][25]; none documents WhatsApp.
- **Local language.** No product reviewed documents alerts in Arabic, Tunisian Darja or French for North African users; BiOceanOr's site, for example, is in English, Spanish and Norwegian [14].
- **Explained alerts.** Incumbent alarms report a threshold crossing or a forecast curve [1][3][10]. This project sends a **verdict** with its evidence, sources and confidence.
- **Conversation after the alert.** No product reviewed documents a way to ask follow-up questions or request a fresh check; the **liaison** provides both.
- **No proprietary hardware required.** Most offerings are tied to the vendor's own sensors or cameras [1][6][11][12][15]; this project starts from public ocean and weather data and adds any existing sensor.
- **Price and presence for Tunisian farms.** Pricing is not public for any established vendor, and only one has a listed Tunisian channel [8]; a low-cost, locally supported tool fills a gap the Tunisian sector report describes [22].

## Sources

1. Innovasea, "Environmental Monitoring". https://www.innovasea.com/aquaculture-intelligence/environmental-monitoring/
2. Innovasea, "Product Overview: Realfish Pro" (PDF, 2024). https://www.innovasea.com/wp-content/uploads/2024/04/Product-Overview_Realfish-Pro.pdf
3. The Fish Site, "Innovasea and BiOceanOr team up to deliver dissolved oxygen predictions" (7 November 2024). https://thefishsite.com/articles/innovasea-and-bioceanor-team-up-to-deliver-dissolved-oxygen-predictions
4. Innovasea, "Mediterranean Aquaculture Solutions". https://www.innovasea.com/mediterranean/
5. OxyGuard International, home page. https://www.oxyguard.dk/
6. OxyGuard US, "Pacific System". https://www.oxyguard.us/pacific-system
7. Cobália (OxyGuard International), home page. https://cobalia.com/
8. OxyGuard International, "Distributors". https://www.oxyguard.dk/distributors/
9. YSI, "Aquaculture". https://www.ysi.com/aquaculture
10. YSI, "HydroSphere". https://www.ysi.com/hydrosphere
11. AKVA group, "Environmental sensors". https://akvagroup.com/camera-sensors/environmental-sensors
12. ScaleAQ, home page. https://www.scaleaq.com/
13. European Commission, DG MARE, "BiOceanOr: revolutionising aquaculture with AI and BlueInvest" (3 May 2024). https://oceans-and-fisheries.ec.europa.eu/news/bioceanor-revolutionising-aquaculture-ai-and-blueinvest-2024-05-03_en
14. BiOceanOr, home page. https://www.bioceanor.com/
15. NVIDIA Blog, "Fish-Farming Startup Casts AI to Make Aquaculture More Efficient, Sustainable" (6 June 2023). https://blogs.nvidia.com/blog/gosmart-fish-farming-ai/
16. The Fish Site, "The sensor developed by farmers for farmers" (3 December 2025). https://thefishsite.com/articles/the-sensor-developed-by-farmers-for-farmers
17. The Fish Site, "Helping aquaculture operators keep their fingers on the pulse" (28 July 2020). https://thefishsite.com/articles/helping-aquaculture-operators-keep-their-fingers-on-the-pulse
18. Copernicus Marine Service, "UMITRON PULSE: high-resolution ocean data map for aquaculture farmers". https://marine.copernicus.eu/services/use-cases/umitron-pulse-high-resolution-ocean-data-map-aquaculture-farmers
19. Fish Farming Expert, "Ocean data service goes mobile" (19 November 2020). https://www.fishfarmingexpert.com/android-phones-aquaculture-ocean-data/ocean-data-service-goes-mobile/1323003
20. Chatziantoniou, A. et al., "Aquasafe: A Remote Sensing, Web-Based Platform for the Support of Precision Fish Farming", *Applied Sciences* 13(10), 6122 (2023), doi:10.3390/app13106122. PDF hosted by HCMR: https://imbbc.hcmr.gr/wp-content/uploads/2023/06/2023-Chatziantoniou-AppSci-26.pdf
21. CORDIS, European Commission, "Undersee: Enabling Precision Aquaculture with multi-variable real-time sensing and Copernicus Earth Observation data" (grant 875777). https://www.cordis.europa.eu/project/id/875777
22. The Fish Site (French edition), "Aquaculture : la Tunisie veut transformer son potentiel en croissance" (6 July 2022). https://thefishsite.com/fr/articles/aquaculture-la-tunisie-veut-transformer-son-potentiel-en-croissance
23. Webmanagercenter, "La Tunisie qui gagne : nous ambitionnons une levée de fonds de 1 million d'euros, Mohamed Ben Ahmed, fondateur d'AquaDeep" (13 July 2024). https://www.webmanagercenter.com/2024/07/13/527413/la-tunisie-qui-gagne-nous-ambitionnons-une-levee-de-fonds-de-1-million-deuros-mohamed-ben-ahmed-fondateur-daquadeep/
24. TotalEnergies Startupper of the Year Challenge, "Algeria: Business creation project", FirmaTECH entry. https://startupper.totalenergies.com/en/juries/ruO0BgWLMTh3k0knzATjPQ/participations/17968/vote
25. UNICEF Innovation, "Conative Labs: Monitoring water quality in real-time" (9 December 2018). https://www.unicef.org/innovation/stories/conative-labs-monitoring-water-quality-real-time
26. SciDev.Net, "Can AI stop mass fish deaths on Lake Victoria?" (18 June 2026). https://www.scidev.net/global/scidev-net-investigates/can-ai-stop-mass-fish-deaths-on-lake-victoria/
