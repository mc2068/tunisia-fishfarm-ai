# Reading list

The papers behind this project's design, in two tracks. Each entry gives the one idea we take from it. Full summaries, verification notes and implications are in the research files linked under each heading.

**Suggested first five:** Cerqueira 2024 → Martos-Sitcha 2019 → ReAct → Magentic-One → MAST.

---

## Part 1 — Aquaculture and water quality

Full notes: [`docs/research/papers-aquaculture.md`](https://github.com/mc2068/tunisia-fishfarm-ai/blob/research/papers-aquaculture/docs/research/papers-aquaculture.md) · ticket [Papers: AI for aquaculture water quality](https://github.com/mc2068/tunisia-fishfarm-ai/issues/9)

### Framing
| Paper | What we take from it |
|---|---|
| Føre et al. (2018), *Precision fish farming*, Biosystems Engineering — [doi](https://doi.org/10.1016/j.biosystemseng.2017.10.014) | The observe → interpret → decide → act loop; the system informs, the farm manager acts. |
| Yang et al. (2021), *Deep learning for smart fish farming*, Reviews in Aquaculture — [doi](https://doi.org/10.1111/raq.12464) | No labelled history yet: start with rules and unsupervised models; store verdicts as future labels. |

### Dissolved-oxygen forecasting
| Paper | What we take from it |
|---|---|
| Liu et al. (2019), *Attention-based RNNs for DO prediction*, Computers and Electronics in Agriculture — [doi](https://doi.org/10.1016/j.compag.2019.104964) | The evaluation horizons (1 h to 48 h) and spatio-temporal attention as an upgrade path. |
| Cerqueira et al. (2024), *Forecasting ocean hypoxia in salmonid fish farms*, Frontiers in Aquaculture — [doi](https://doi.org/10.3389/faquc.2024.1365123) | First forecaster: one global gradient-boosted model, hourly oxygen lags, output as a hypoxia probability; event-level metrics. |
| Wang et al. (2025), *Rolling forecasting of DO in coastal waters*, Water — [doi](https://doi.org/10.3390/w17213102) | A deployed buoy-to-alert pipeline; ensembles beat any single architecture. |

### Anomaly detection
| Paper | What we take from it |
|---|---|
| Petkovski & Shehu (2023), *Anomaly detection on univariate sensing data for smart aquaculture*, SEEU Review — [doi](https://doi.org/10.2478/seeur-2023-0030) | LSTM autoencoder per parameter, alongside rule-based thresholds. |

### Harmful algal blooms
| Paper | What we take from it |
|---|---|
| Cruz et al. (2021), *ML for forecasting HABs*, J. Marine Science and Engineering — [doi](https://doi.org/10.3390/jmse9030283) | Model families ordered by how much data they need; HAB risk as a forecast from several inputs. |
| González Vilas et al. (2024), *SVM detection of Pseudo-nitzschia from OLCI*, Remote Sensing — [doi](https://doi.org/10.3390/rs16020298) | Chlorophyll alone is weak evidence of a toxic bloom: *monitor*, not *warn*, unless other evidence agrees. |

### Sea bream and sea bass under stress
| Paper | What we take from it |
|---|---|
| Martos-Sitcha et al. (2019), *Sea bream resilience to hypoxia and density*, Frontiers in Physiology — [doi](https://doi.org/10.3389/fphys.2019.00840) | At 25–27 °C, ~3 mg/L O₂ (~40 % saturation) harms sea bream welfare; density makes it worse. |
| Cascarano et al. (2021), *Temperature effects on pathogens of Mediterranean farmed fish*, Pathogens — [doi](https://doi.org/10.3390/pathogens10091205) | Temperature is a disease-risk signal at both ends of the range. |
| Atalah et al. (2024), *Marine heatwaves and coastal aquaculture*, Aquaculture — [doi](https://doi.org/10.1016/j.aquaculture.2024.740917) | Temperature rules must be depth-aware; heatwave context belongs in every summer investigation. |
| Challouf et al. (2017), *Cage farming and water quality in Monastir Bay*, Aquaculture International — [doi](https://doi.org/10.1007/s10499-017-0187-1) | The only local cage water-quality baseline; full text needed before using its values. |

### Digital twins and IoT
| Paper | What we take from it |
|---|---|
| Ubina et al. (2023), *Digital twin-based intelligent fish farming with AIoT*, Smart Agricultural Technology — [doi](https://doi.org/10.1016/j.atech.2023.100285) | The twin is a view over the system's shared state, organised by service. |
| Lan et al. (2022), *Digital twin architecture evaluation for fish farms*, Applied Sciences — [doi](https://doi.org/10.3390/app13010141) | A five-layer reference architecture to check our boundaries against. |
| Rastegari et al. (2023), *IoT in aquaculture: challenges and solutions*, Smart Agricultural Technology — [doi](https://doi.org/10.1016/j.atech.2023.100187) | Sensor-fault checks come first; the simulator must produce biofouling drift, gaps and stuck values. |

---

## Part 2 — Agentic systems and LLM engineering

Full notes: [`docs/research/papers-agentic.md`](https://github.com/mc2068/tunisia-fishfarm-ai/blob/research/papers-agentic/docs/research/papers-agentic.md) · ticket [Papers: agentic systems and LLM engineering](https://github.com/mc2068/tunisia-fishfarm-ai/issues/10)

### Tool use
| Paper | What we take from it |
|---|---|
| Yao et al. (2023), *ReAct*, ICLR — [arXiv](https://arxiv.org/abs/2210.03629) | Each specialist runs a thought → tool → observation loop; the trace is stored with its evidence. |
| Schick et al. (2023), *Toolformer*, NeurIPS — [arXiv](https://arxiv.org/abs/2302.04761) | Anything numeric is a deterministic tool, never computed in the model's text. |

### Multi-agent orchestration
| Paper | What we take from it |
|---|---|
| Wu et al. (2024), *AutoGen*, COLM — [arXiv](https://arxiv.org/abs/2308.08155) | Separate agent definitions from the conversation pattern; ours is a fixed fan-out / fan-in. |
| Hong et al. (2024), *MetaGPT*, ICLR — [arXiv](https://arxiv.org/abs/2308.00352) | An investigation is a written procedure with structured, schema-validated hand-offs. |
| Fourney et al. (2024), *Magentic-One* — [arXiv](https://arxiv.org/abs/2411.04468) | A supervisor with an explicit plan and a progress ledger; re-plan when a specialist fails. |
| Cemri et al. (2025), *Why do multi-agent LLM systems fail?* — [arXiv](https://arxiv.org/abs/2503.13657) | A failure taxonomy for reviewing traces, and a verification step before every verdict. |

### Reflection
| Paper | What we take from it |
|---|---|
| Shinn et al. (2023), *Reflexion*, NeurIPS — [arXiv](https://arxiv.org/abs/2303.11366) | Retry once after a failed tool call; store per-farm lessons when a verdict proves wrong. |

### Agents for earth observation
| Paper | What we take from it |
|---|---|
| Feng et al. (2026), *Earth-Agent*, ICLR — [arXiv](https://arxiv.org/abs/2509.23141) | Typed tools for satellite and ocean data; grade the trace and the verdict separately. |
| Kao et al. (2026), *Towards LLM agents for earth observation*, Findings of ACL — [arXiv](https://arxiv.org/abs/2504.12110) | No free-form geospatial code; "data unavailable" lowers confidence instead of inviting a guess. |

### Grounding and citations
| Paper | What we take from it |
|---|---|
| Asai et al. (2024), *Self-RAG*, ICLR — [arXiv](https://arxiv.org/abs/2310.11511) | Two checks: is this evidence relevant, and is this sentence supported? |
| Gao et al. (2023), *ALCE: enabling LLMs to generate text with citations*, EMNLP — [arXiv](https://arxiv.org/abs/2305.14627) | Every verdict sentence cites an evidence item; citation precision and recall as automated checks. |

### Evaluation and confidence
| Paper | What we take from it |
|---|---|
| Zheng et al. (2023), *Judging LLM-as-a-Judge*, NeurIPS D&B — [arXiv](https://arxiv.org/abs/2306.05685) | LLM-as-judge with order swapping, reference answers, and a judge from a different model family. |
| Xiong et al. (2024), *Can LLMs express their uncertainty?*, ICLR — [arXiv](https://arxiv.org/abs/2306.13063) | Confidence is computed from agreement between signals, not self-reported, and checked for calibration. |

### Tunisian Arabic
| Paper | What we take from it |
|---|---|
| Ben Hassine et al. (2025), *TounsiBench*, EMNLP — [ACL Anthology](https://aclanthology.org/2025.emnlp-main.1756/) | The rubric for choosing the liaison model; fall back to French when Darja quality is too low. |
| Mahdi (2025), *How well do LLMs understand Tunisian Arabic?* — [arXiv](https://arxiv.org/abs/2511.16683) | A cheap screening test on Tunizi (Latin-script Darja), extended with aquaculture vocabulary. |
