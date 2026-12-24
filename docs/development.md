# Development and research questions

[Paper catalogue](../README.md) · [Paper timeline](timeline.md) · [Paper analyses](paper-notes.md) · [Methods and budgets](comparisons.md) · [Tasks and protocols](benchmarks.md)

The [paper timeline](timeline.md) records individual dates. First submissions and formal publication remain separate, with date precision following the available record.

## Analyze interfaces, learning credit and interaction decisions

The language-to-pixel interface determines how information reaches the segmenter. Training credit determines which responses receive reinforcement. Interaction decisions determine when to observe again or correct an output. These components can work together; isolate each increment using the same backbone, data, decoder and total budget before attributing gains.

## Questions that support controlled tests

With model, data and SAM version fixed, how does the interface change identity confusion and boundary errors? Does shorter think also reduce complete responses and measured latency? Can a policy trained with GT-derived rewards make stable stopping decisions at deployment? How do global video evidence and local tracking jointly handle identity drift? After data/task changes, what happens to general capabilities? Report controls, failures and budgets for each question alongside aggregate rankings.

## Traceable information flow

- **Temporally changing targets.** PSG distinguishes active/vacant states. TCoVP expresses IDs, temporal boxes and event spans as primitives. Track object identity and current query satisfaction as separate outcomes.
- **Feedback supplies different information.** IC-Seg clarifies intent with users; EVOG revisits points; medical agents inspect masks; SWiM revisits its own candidates during training. Compare their information access and costs explicitly.
- **Structured set interfaces.** SetCon defines a complete target set through concepts. The [STAMPlus extension](https://arxiv.org/html/2608.02791v1) uses dynamic IDs for shared mask labels. Original STAMP and its extension belong to one research lineage and catalogue entry.
- **Evaluation clarifies task definitions.** RSReasoner controls queries for the same target. FloodReasonBench separates device-side prefixes and communication costs. Measure scores, required inference and complete-system costs independently.

Readable intermediates help localize errors. Intermediate-format validity, pixel quality and causal reasoning faithfulness each require their own evidence. Start comparisons with user information, GT filtering, visible frames and total calls.

## Select interventions around the research question

A fixed backbone can support an external trained head, as in LENS-Keypoints; trained prompts, as in SteerSeg; or inference-time search, as in DecAF/EVOL. Compare training graphs, supervision and test budgets for each intervention. For multi-turn systems, identify whether new information comes from a user, a tool mask, another referenced entity or repeated hypotheses from the same model. Then evaluate stopping and correction.

Medical location QA, entity localization, cross-turn references and cross-slice volumes have distinct units and protocols. For 3D-field optimization, include reconstruction and per-query optimization. Retain version/configuration discrepancies, confidence intervals for small gaps and metric-rank reversals to reveal unresolved mechanisms.

## Semantic states, selection decisions and generated pixels

Video methods increasingly separate roles, temporal validity and mask propagation. InterRVOS predicts actor/target roles; StreamingRVOS caches semantics through INFO and recalls the MLLM as needed; VIRST conditions dynamic anchors with global spatiotemporal tokens. ST4R separates identity fields from state caches in reconstructed scenes. Their future-frame visibility determines the conditions for comparing J&F.

Pixel interfaces also diverge. Objev makes a single decision over existing candidates; OVB generates RGB outputs for readout. Candidate recall, thresholds and shared box representations constrain the first route. Color binding, external query rewriting and repeated generations constrain the second. Alongside FCLM latent alignment of region tokens, these methods expose different bottlenecks between object understanding and boundary production.

Retain observed trade-offs: extra reflection can lower accuracy, progress rewards can favor poor initial answers, stronger rejection can miss lesions, and compressed visual history can move g/c metrics in opposite directions. Compare full budgets, source-aware splits and independent capability-retention measures to identify the problem each method solves.

## Identify identity and decision bottlenecks beyond pixel scores

InstructSAM extends a single union mask into an instance set. InstanceBench extends one expression into different logical paths to the same target. These reveal missed instances and identity changes, respectively. Rea2Seg candidate ranking and MV-GEL view ranking separate candidate ceilings from actual selection quality. GenMask and LLMSeg retain VAE readout or spline rasterization after removing SAM; representation choices change error sources and their decoding costs.

Training feedback also separates into different routes. GRTO jointly updates policies and tools. PixVL cycles from annotated masks to language and assigns credit to mask tokens. MedPixel updates upstream hidden states from offline Dice preferences. SegAnswer uses final answers to guide visual actions. Match supervision, candidates and complete inference budgets, then evaluate language retention, target absence, cross-volume transfer and long-horizon identity consistency.

## Evaluate evidence and acquisition conditions

Active panoramic PanoSeeker, paired-image MTRS/CCRC and same-image VASA separate visible evidence from target construction. CycleGRPO/PixVL connect description and localization during training; actual rewards may use token proxies or require masks/tracks, making supervision and normalization essential comparison variables. PAYN and MedUP compress visual inputs and region outputs, respectively. Report complete costs together with quality changes.

Medical/action tasks benefit from joint endpoints. MedUP Joint.5, EgoAfford nonempty-role localization and actual actions, and GroundedSurg box-to-mask backend controls expose evidence gaps beyond a single IoU. Audit patient/image/task counts and whether external tests measure pixels. Preserve low-scoring domains, capability regressions, oracle ceilings and incomplete cost coverage as a reproducible map of research questions.
