# Papers: agentic systems and LLM engineering

Research for [#10](https://github.com/mc2068/tunisia-fishfarm-ai/issues/10).

## Question

Which research papers on agentic systems and LLM engineering should shape this project's agent design, and what does each one give us?

## Summary

Fifteen papers, each checked at its arXiv page and, where one exists, its proceedings or ACL Anthology page. Together they give the project five things:

- **A loop for each specialist:** ReAct-style reasoning interleaved with tool calls, with tools defined as narrow, typed APIs (ReAct, Toolformer).
- **A shape for the supervisor:** one orchestrator that plans, tracks progress and dispatches role-scoped specialists, plus a published failure taxonomy that names what tends to break in such systems (AutoGen, MetaGPT, Magentic-One, MAST).
- **Grounding rules for verdicts and the liaison:** retrieve only when needed, critique what was retrieved, and cite evidence at statement level, with citation quality measured rather than assumed (Self-RAG, ALCE).
- **An evaluation plan:** LLM-as-judge with known biases controlled, trajectory-plus-outcome scoring, and explicit calibration checks on the verdict confidence (MT-Bench, Earth-Bench, Xiong et al.).
- **A sober baseline for the hard parts:** earth-observation agents still fail often when they must write and run code, and general LLMs handle Tunisian Arabic poorly, especially in Latin-script Tunizi (UnivEARTH, TounsiBench, Mahdi).

## Findings

Citations use the proceedings version where one exists. Author lists longer than six are shortened to the first three plus "et al."; the linked page has the full list.

### 1. Reasoning and acting with tools

**1.1 ReAct**
Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., Cao, Y. (2023). *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR 2023. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)

The model interleaves free-text reasoning steps with actions against external sources (a Wikipedia API, interactive environments). On HotpotQA and FEVER this reduces hallucination and error propagation compared with chain-of-thought alone, and the resulting trajectories are easier for people to inspect.

**What we borrow:** each specialist runs a ReAct loop (thought → tool call → observation) over its own data source. The thought/observation trace is stored with the evidence so an investigation can be replayed and audited, and so the liaison can explain *how* a finding was reached, not just what it was.

**1.2 Toolformer**
Schick, T., Dwivedi-Yu, J., Dessì, R., et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* Advances in Neural Information Processing Systems 36 (NeurIPS 2023). [Proceedings](https://proceedings.neurips.cc/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract.html) · [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)

A model learns, self-supervised from a few demonstrations per tool, when to call an API (calculator, QA system, search, translation, calendar), with what arguments, and how to fold the result into its output. The gains come from offloading exactly the operations language models are weak at: arithmetic and factual lookup.

**What we borrow:** we do not train a tool-using model, but we keep the principle: anything numeric (oxygen-saturation maths, rate-of-change, threshold comparisons, unit conversion, time arithmetic across forecast steps) is a deterministic tool, never computed in the model's text. Tools are small and single-purpose so the specialist's choice of call is easy to check.

### 2. Multi-agent orchestration

**2.1 AutoGen**
Wu, Q., Bansal, G., Zhang, J., et al. (2024). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.* COLM 2024. [Microsoft Research page](https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/) · [arXiv:2308.08155](https://arxiv.org/abs/2308.08155)

A framework in which customisable agents, each combining an LLM, tools and optional human input, solve tasks by conversing. Developers define the interaction pattern in natural language and code; the paper shows the same infrastructure across maths, coding, QA, operations research and decision-making applications.

**What we borrow:** the separation between *agent definition* (role, tools, model) and *conversation pattern* (who talks to whom, in what order). For us the pattern is fixed and narrow: supervisor fans out to specialists, specialists return evidence, supervisor decides. Specialists never converse with each other or with the farm manager, which is the glossary rule expressed as an interaction pattern.

**2.2 MetaGPT**
Hong, S., Zhuge, M., Chen, J., et al. (2024). *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework.* ICLR 2024. [Proceedings](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [arXiv:2308.00352](https://arxiv.org/abs/2308.00352)

Naively chaining LLM agents compounds errors. MetaGPT encodes human standard operating procedures (SOPs) into prompt sequences, assigns domain roles on an assembly line, and has agents verify intermediate results, producing more coherent output than chat-based multi-agent systems on software-engineering benchmarks.

**What we borrow:** an investigation is an SOP, not an open chat. We write it down the way a farm biologist would (check forecast, check satellite, check weather, check farm history, compare, decide) and enforce structured hand-offs: every specialist returns evidence in one fixed schema (what was checked, what was found, source, timestamp) that the supervisor validates before weighing it.

**2.3 Magentic-One**
Fourney, A., Bansal, G., Mozannar, H., et al. (2024). *Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks.* arXiv preprint. [arXiv:2411.04468](https://arxiv.org/abs/2411.04468)

A lead Orchestrator plans, tracks progress and re-plans on errors while directing specialised agents (web browsing, file navigation, code execution). Agents can be added or removed without re-tuning prompts, and the paper ships AutoGenBench for contained, repeatable agent evaluation.

**What we borrow:** the supervisor design: an explicit plan plus a progress ledger it updates as evidence arrives, with re-planning when a specialist fails or returns nothing (for example a satellite pass blocked by cloud). The "add a specialist without retuning" property is the target for our specialist interface, so a future specialist (say, harmful-algal-bloom bulletins) plugs in by contract alone.

**2.4 MAST: why multi-agent systems fail**
Cemri, M., Pan, M. Z., Yang, S., et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* arXiv preprint. [arXiv:2503.13657](https://arxiv.org/abs/2503.13657)

From over 1,600 annotated traces across seven frameworks, the authors build MAST, a taxonomy of 14 failure modes in three groups: system design, inter-agent misalignment and task verification. They also release an LLM-as-judge annotator for applying it at scale.

**What we borrow:** MAST becomes the checklist for reviewing investigation traces and the label set for our failure log. The "task verification" group in particular argues for an explicit check before a verdict is recorded: does every claim in the verdict trace back to returned evidence, and did each dispatched specialist actually answer its question?

### 3. Planning, self-critique and reflection

**3.1 Reflexion**
Shinn, N., Cassano, F., Gopinath, A., Narasimhan, K., Yao, S. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* Advances in Neural Information Processing Systems 36 (NeurIPS 2023). [Proceedings](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract.html) · [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)

Agents improve without weight updates by writing verbal reflections on task feedback and keeping them in an episodic memory that guides later attempts. Feedback may be scalar or free text, external or self-generated.

**What we borrow:** two uses. Within an investigation, a specialist whose tool call fails (bad query, empty result) reflects once and retries before reporting "no evidence". Across investigations, when a farm manager's follow-up shows a verdict was wrong, a short written lesson is stored in farm history and retrieved by the farm-history specialist next time, which gives us learning per farm without fine-tuning.

### 4. Agents for earth observation and environmental monitoring

**4.1 Earth-Agent**
Feng, P., Lv, Z., Ye, J., et al. (2026). *Earth-Agent: Unlocking the Full Landscape of Earth Observation with Agents.* ICLR 2026. [arXiv:2509.23141](https://arxiv.org/abs/2509.23141)

An agent framework that unifies RGB and spectral earth-observation data behind an MCP-based tool ecosystem for multi-step, quantitative spatiotemporal analysis such as retrieving geophysical parameters. Its Earth-Bench (248 expert-curated tasks) scores both the reasoning trajectory and the final outcome.

**What we borrow:** exposing satellite and ocean-model products to the satellite specialist as MCP tools with typed inputs and outputs, rather than letting the model write ad-hoc code. Earth-Bench's dual-level scoring is the model for our own evaluation: grade the investigation trace (right specialists, right data, right time window) separately from the verdict.

**4.2 UnivEARTH**
Kao, C. H., Zhao, W., Lam, C., et al. (2026). *Towards LLM Agents for Earth Observation.* Findings of ACL 2026. [arXiv:2504.12110](https://arxiv.org/abs/2504.12110)

UnivEARTH has 408 yes/no questions drawn from NASA Earth Observatory articles. Zero-shot agents using the Google Earth Engine API reach 40% accuracy and their code fails to run in over 44% of attempts; a Reflexion-style loop lifts several frontier models to about 60%, which the authors note is only slightly above chance.

**What we borrow:** a warning, in numbers, against letting the satellite specialist generate free-form geospatial code. We use pre-built, tested retrieval functions (fixed bay polygons, fixed products, fixed time windows) and treat "the satellite data could not be retrieved" as a normal, reportable outcome that lowers confidence rather than a reason to guess.

### 5. Retrieval, grounding and citations

**5.1 Self-RAG**
Asai, A., Wu, Z., Wang, Y., Sil, A., Hajishirzi, H. (2024). *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection.* ICLR 2024. [Proceedings](https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html) · [arXiv:2310.11511](https://arxiv.org/abs/2310.11511)

Instead of always retrieving a fixed number of passages, a single model decides when to retrieve and uses reflection tokens to judge whether each passage is relevant and whether its own output is supported by it. This improves factuality and citation accuracy in long-form generation.

**What we borrow:** the two critique questions, applied with prompts rather than a trained model: *is this piece of evidence relevant to this anomaly?* and *is this sentence of the verdict supported by the evidence?* The supervisor drops irrelevant evidence before weighing, and the liaison retrieves past verdicts only when the farm manager's message needs them.

**5.2 ALCE**
Gao, T., Yen, H., Yu, J., Chen, D. (2023). *Enabling Large Language Models to Generate Text with Citations.* Proceedings of EMNLP 2023, pp. 6465–6488. [ACL Anthology](https://aclanthology.org/2023.emnlp-main.398/) · [arXiv:2305.14627](https://arxiv.org/abs/2305.14627)

ALCE is a benchmark with automatic metrics for fluency, correctness and citation quality (whether cited passages support the statements), validated against human judgements. Even strong models often leave statements without complete citation support.

**What we borrow:** every verdict sentence and every factual liaison message carries a pointer to the evidence item it rests on. We adopt ALCE's citation recall and precision (is each claim supported by its cited evidence, and is each citation needed?) as automated checks in the evaluation suite.

### 6. Evaluation

**6.1 LLM-as-a-judge**
Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 Datasets and Benchmarks Track. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)

Strong LLM judges agree with human preferences at above 80%, about the same rate as humans agree with each other, but they show position, verbosity and self-enhancement biases and limited reasoning on some questions. The paper proposes mitigations for each.

**What we borrow:** LLM-as-judge for grading liaison replies and verdict explanations, with the documented controls: swap answer order and keep only consistent judgements, judge against a reference answer, use a different model family from the one under test, and spot-check a sample against human (farm-expert) ratings.

### 7. Confidence calibration

**7.1 Confidence elicitation**
Xiong, M., Hu, Z., Lu, X., Li, Y., Fu, J., He, J., Hooi, B. (2024). *Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs.* ICLR 2024. [arXiv:2306.13063](https://arxiv.org/abs/2306.13063)

Benchmarks black-box ways to get a confidence from an LLM (prompting strategy, sampling several responses, aggregating their consistency) across five datasets and five models. Verbalised confidence is overconfident; consistency across samples reduces the overconfidence; no single method wins everywhere.

**What we borrow:** the verdict confidence is not the model's self-reported number. It is computed from the agreement of independent signals (specialists pointing the same way, repeated supervisor runs reaching the same verdict) and checked for calibration on replayed historical anomalies, reporting expected calibration error per verdict class.

### 8. Tunisian Arabic and Arabizi

**8.1 TounsiBench**
Ben Hassine, S., Arrak, A., Addhoum, M., Wilson, S. R. (2025). *TounsiBench: Benchmarking Large Language Models for Tunisian Arabic.* Proceedings of EMNLP 2025, pp. 34627–34642. [ACL Anthology](https://aclanthology.org/2025.emnlp-main.1756/) · DOI [10.18653/v1/2025.emnlp-main.1756](https://doi.org/10.18653/v1/2025.emnlp-main.1756)

744 Tunisian Arabic instructions with human-written gold responses, used to evaluate ten Arabic-capable LLMs on quality, correctness, relevance and dialectal adherence. Most models struggle to recognise and respond properly in Tunisian Arabic. GPT-4o's ratings correlated highly with human ones, so it served as the automated judge.

**What we borrow:** the test set and rubric for choosing the liaison model, with "dialectal adherence" as a first-class score alongside correctness. It also supports a design default: the liaison replies in French or Modern Standard Arabic when its Darja is not good enough, rather than producing broken dialect.

**8.2 Tunizi pilot**
Mahdi, M. (2025). *How Well Do LLMs Understand Tunisian Arabic?* arXiv preprint. [arXiv:2511.16683](https://arxiv.org/abs/2511.16683)

A small parallel dataset of Tunizi (Latin-script Tunisian), Tunisian Arabic in Arabic script and English, with sentiment labels, used to benchmark popular LLMs on transliteration, translation and sentiment. It shows large differences between models in dialect understanding.

**What we borrow:** WhatsApp messages from farm managers will often be Tunizi, mixed with French. We use this task set (transliteration and translation of Tunizi) as a cheap screening test for candidate liaison models, and we add our own domain items (oxygen, *cage*, *alimentation*, mortality) because neither benchmark covers aquaculture vocabulary.

### Verified but not included

Both were checked at their arXiv pages, but each is covered more directly by a listed paper:

- Lewis, P., Perez, E., Piktus, A., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* NeurIPS 2020. [arXiv:2005.11401](https://arxiv.org/abs/2005.11401). The original RAG formulation; Self-RAG and ALCE give the parts we act on.
- Liu, X., Yu, H., Zhang, H., et al. (2024). *AgentBench: Evaluating LLMs as Agents.* ICLR 2024. [arXiv:2308.03688](https://arxiv.org/abs/2308.03688). A general agent benchmark across eight environments; Earth-Bench's trajectory-plus-outcome scoring fits our domain better.

## Implications for this project

1. **Investigation shape (ADR candidate).** Fixed SOP supervisor with a plan and progress ledger (MetaGPT, Magentic-One); specialists as ReAct loops over typed, deterministic tools (ReAct, Toolformer, Earth-Agent); no specialist-to-specialist chat (AutoGen pattern, glossary rule).
2. **No free-form code against geospatial APIs.** UnivEARTH's execution-failure rate is reason enough for pre-built retrieval functions; "data unavailable" is a first-class evidence outcome.
3. **Evidence schema is the contract.** Every evidence item carries what was checked, what was found, source and timestamp, and every verdict or liaison sentence cites one (MetaGPT, ALCE, Self-RAG). A verification step before the verdict is recorded addresses MAST's task-verification failures.
4. **Confidence is computed, not asked for.** Derive it from cross-specialist agreement and repeated-run consistency, and measure calibration on replayed history (Xiong et al.).
5. **Evaluation suite.** (a) Trajectory and outcome scored separately (Earth-Bench); (b) citation recall and precision (ALCE); (c) LLM-as-judge with bias controls for liaison replies (MT-Bench); (d) MAST labels for failure triage; (e) calibration on historical anomalies.
6. **Liaison model selection is a measured decision.** Use TounsiBench and the Tunizi tasks plus a domain-specific set; default to French or MSA where Darja quality falls short.
7. **Learning per farm without fine-tuning.** Reflexion-style written lessons stored in farm history and retrieved by the farm-history specialist.

## Sources

- Yao et al. 2023, ReAct: <https://arxiv.org/abs/2210.03629>
- Schick et al. 2023, Toolformer: <https://proceedings.neurips.cc/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract.html>, <https://arxiv.org/abs/2302.04761>
- Wu et al. 2024, AutoGen: <https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/>, <https://arxiv.org/abs/2308.08155>
- Hong et al. 2024, MetaGPT: <https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html>, <https://arxiv.org/abs/2308.00352>
- Fourney et al. 2024, Magentic-One: <https://arxiv.org/abs/2411.04468>
- Cemri et al. 2025, MAST: <https://arxiv.org/abs/2503.13657>
- Shinn et al. 2023, Reflexion: <https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract.html>, <https://arxiv.org/abs/2303.11366>
- Feng et al. 2026, Earth-Agent: <https://arxiv.org/abs/2509.23141>
- Kao et al. 2026, UnivEARTH: <https://arxiv.org/abs/2504.12110>
- Asai et al. 2024, Self-RAG: <https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html>, <https://arxiv.org/abs/2310.11511>
- Gao et al. 2023, ALCE: <https://aclanthology.org/2023.emnlp-main.398/>, <https://arxiv.org/abs/2305.14627>
- Zheng et al. 2023, LLM-as-a-Judge: <https://arxiv.org/abs/2306.05685>
- Xiong et al. 2024, confidence elicitation: <https://arxiv.org/abs/2306.13063>
- Ben Hassine et al. 2025, TounsiBench: <https://aclanthology.org/2025.emnlp-main.1756/>
- Mahdi 2025, Tunizi: <https://arxiv.org/abs/2511.16683>
- Lewis et al. 2020, RAG (not included): <https://arxiv.org/abs/2005.11401>
- Liu et al. 2024, AgentBench (not included): <https://arxiv.org/abs/2308.03688>
