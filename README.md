# Awesome Reasoning & Semantic Segmentation

Papers, author implementations and evaluation protocols for reasoning, referring and semantic segmentation. The collection follows implicit intent, target identity, spatial grounding, pixel outputs and corrective feedback, with explicit distinctions between language/pixel supervision, MLLM–mask interfaces, evidence access and complete budgets.

[Paper analyses](docs/paper-notes.md) · [Methods and budgets](docs/comparisons.md) · [Tasks and protocols](docs/benchmarks.md) · [Timeline](docs/timeline.md) · [Versions and resources](docs/resources.md) · [Author implementations](docs/implementation.md) · [Interaction and rewards](docs/interactive-rl.md) · [Mask representations](docs/mask-representation.md) · [Temporal transfer](docs/temporal-transfer.md) · [Web edition](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)


[![A unified language, region and pixel framework](assets/figures/GLaMM-figure2.png)](assets/figures/GLaMM-figure2.png)

**A unified language, region and pixel framework.** Global image encoding, region encoding and pixel decoding connect scene understanding, region interpretation and pixel grounding around the language model.

Figure 2 · Hanoona Rasheed et al. · [Paper](https://arxiv.org/abs/2311.03356v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and resources](#code-and-resources) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-17**: Clarified same239-image annotation controls versus1.2k scaling, author-reported acceptance and formal-version date bases.
- **2026-12-17**: Added streaming reinvocation triggers, GT-endpoint trajectory supervision, same-region token pseudo-targets and open-vocabulary camouflage prompting.
- **2026-12-17**: Added open-description evaluation mapping, medical rejection/centroid proxies, 3D-part scope, 4D temporal queries and video-anchor permissions.
- **2026-12-17**: Added joint grounded-phrase/mask metrics, prompt-point selection and decoder tuning, training losses and original/effective test populations.
- **2026-12-17**: Added offline-video frame permissions, tool/PRM search budgets, hierarchical-mask length ablations, multiview pseudo-labels and geometric-reward conditions.
- **2026-12-17**: Added effective-test image counts, dual-role video expressions, fixed mask rewards, survey-evidence scope and medical position-label permissions.
- **2026-12-17**: Added reward-scoring workers, semantic-brick encoding costs, 3D related-object samples and separate medical VQA/explicit-organ evaluation units.
- **2026-12-17**: Added per-SEG mask costs, DT runtime metrics, medical-dialogue units and candidate-refinement protocols, separating 3D scene evaluation from single-scene ablations.
- **2026-12-17**: Added hard-subset, training/inference-rollout, click-error-region, remote-sensing rejection and mask-string token-budget conditions.
- **2026-12-17**: Added 3D-affordance and anomaly-task roles, empty-mask rejection metrics, queue-ranked rewards and complete retrieval/medical-interaction budgets.
- **2026-12-17**: Added weather image-query units, navigation-depth tolerance intervals, revised benchmark splits and GT-crop reward conditions.
- **2026-12-17**: Added online referent shifts, keyframe proxies, query budgets and training-sampling conditions, separating REC, pixel and trajectory-consistency metrics.
- **2026-12-17**: Added instance-set thresholds, joint policy/tool training, GT-demonstration permissions, user clarification and attention-based tracklet selection protocols.
- **2026-12-17**: Added change-segmentation empty-target decisions, position-preserving compression, visual-memory and volumetric-reward protocols; clarified FlowSeg printed Avg versus equal-domain aggregation.
- **2026-12-17**: Added structured-localization training, cyclic token rewards, causal-video budgets, active panoramic search and CAD geometry protocols, plus the DGSeg author-reported acceptance note.
- **2026-12-17**: Added separate measurement boundaries for joint medical evidence success, mask-prefix budgets, flood edge energy and cached-query throughput.
- **2026-12-17**: Added target-expression-set and task-row units, separated training memory from deployment budgets, and clarified medical-instance, latent-interface and trainable-parameter comparisons.
- **2026-12-17**: Separated video predicate states and action intervals, driving-depth data permissions, conditional format-recovery rates, and empty-target and cost protocols for spline segmentation.
- **2026-12-17**: Separated GeoScope instruction pairs, RSReasoner targets and queries, and Objev question groups; added comparison conditions for medical positional outcomes, remote-sensing revisits and complete system costs.
- **2026-12-17**: Updated formal-source records for DR²Seg, UFO, OMG and ECCV chapters, separating online publication, citation years and source-specific author forms.
- **2026-12-17**: Added page, author and date notes for 10 formal sources, distinguishing IJCV online publication, issue month and conference schedules.
- **2026-12-17**: Verified 30 CVPR proceedings records, added the GenMask and STAMP conference identities, and separated source-specific author metadata for Veason-R1 and related papers.
- **2026-12-17**: Separated the read VideoGLaMM version date, ACL/ICML proceedings metadata and ECCV acceptance records, preserving source-specific authors and experimental settings.
- **2026-12-17**: Added WISE short/long-rationale training and inference budgets, plus GroundedSurg tool-level annotations, image–query evaluation and spatial-prompt protocols.
- **2026-12-17**: Separated the read SAM-R1 v1 date from the later v2 update; methods and experimental values are labeled by v1.
- **2026-12-17**: Clarified domain-dependent comparisons for the GenMask sampling formula and listed the VideoSeg-R1/VideoSeg-RL author entry as a Project.
- **2026-12-17**: Clarified cumulative LAC lexical levels, GT-aware evaluation mapping and OPAL dual-forward training budgets; completed author-name forms from the ICLR version.
- **2026-12-17**: Added DR²Seg description self-rewards, group-conditioned length multipliers and training/inference budgets, with manuscript and PMLR author-name forms recorded separately.
- **2026-12-17**: Added PAYN spatial sampling/index transfer and VideoSEG-O3 active SEG-mask calibration and grouped-advantage settings for budget-matched comparisons.
- **2026-12-17**: Listed the Seg-Agent and RCoT-Seg author entries as Projects, clarified segmentation-feedback and temporal-spatial reasoning comparisons, and normalized MedVol-R1 author-name fields.
- **2026-12-17**: Added pinned SIRA dual alignment with 64 query slots and VespaSeg first-expression, box-center prompt and timing-cache settings for protocol-matched comparisons.
- **2026-12-17**: Verified CCRC against the ECAI 2025 proceedings, separating publisher-platform and arXiv dates; its author Project links change-segmentation results and protocols.
- **2026-12-17**: Added pinned EVOG and GeoReason release settings; listed RSReasoner as an author dataset/protocol Project.
- **2026-12-17**: Clarified CycleGRPO release sampling groups, parent-quality/proxy-reward normalization and joint-task gradient settings.
- **2026-12-17**: Clarified VASA persistent-mask editing, inspection prompts, budget exhaustion and termination fallbacks.
- **2026-12-17**: Clarified MV-GEL camera conventions, area/length-weighted metrics, cumulative view unions and timing allocation.
- **2026-12-17**: Clarified InstructSAM matching-quality targets, loss normalization and demo versus ReasonSeg candidate-selection protocols.
- **2026-12-17**: Clarified SPARROW proposal selection, released Stage2 defaults and detection-data configuration alongside paper comparison settings.
- **2026-12-16**: Clarified VisHarness launch overrides, per-turn advantages, local error constraints and null-target/missing-prediction evaluation.
- **2026-12-16**: Clarified Refer-Agent text-derived attribute checks, released iteration budgets and ReasonVOS evaluation coverage.
- **2026-12-16**: Clarified OP-HRG box matching, external-baseline improvement rewards, object/part normalization and active-vision settings.
- **2026-12-16**: Clarified Open Vision Banana rewrite entry points, color decoding, sample units and IoU evaluation conditions.
- **2026-12-16**: Clarified Objev candidate scoring, per-question training normalization, and exact-set/group accuracy conditions.
- **2026-12-16**: Clarified source settings for keypoint slots, rewards and staged training; separated EVOL-SAM3 paper and released ReasonSeg conflict-fallback policies.
- **2026-12-16**: Clarified interactive-evaluation state provenance, retrieval-process rewards, concept-token interfaces and quantile-service scales; separated the DPAD release continuous-caption reward from its paper binary definition.
- **2026-12-16**: Clarified CLIP crop rewards, video-keyframe GT conditions and sparse-slot rewards; separated Think2Seg-RS release sampling settings and classified IC-Seg resources as a preprocessing/configuration Project.
- **2026-12-16**: Clarified gate-supervision granularity, squared-IoU rewards, prompted segmentation and the active StAR reward route; separated release-script configurations from paper training conditions.
- **2026-12-16**: Documented GCG source matching, IBISAgent reward-component scales and STAMP per-SEG forward costs; separated AnchorSeg release-script and paper training configurations.
- **2026-12-16**: Clarified segmentation-loss branches, empty-target aggregation and mask-perception answer metrics; separated SAM4MLLM paper Qwen settings from its released LLaVA training example.
- **2026-12-16**: Clarified Seg-RSI full-Dev selection, fixed-prompt screening and prompt-presentation counts, and LISA sample units, splits and gIoU/cIoU aggregation.
- **2026-12-13**: Seg-RSI co-adapts an offline harness and SAM2 decoder with a fixed VLM; FFSeg combines supervised fusion with two visual revisits. Objev measures candidate decisions, while PSG separates active and vacant temporal states. Comparisons retain GT access, candidate ceilings, cohort denominators and complete costs.

- **2026-12-08**: Organized 140 papers and 73 author-code links; refined video and unified-task categories while retaining distinctions in supervision, proxy rewards, absent-target handling and temporal denominators.

## Contents

- [Development and research questions](docs/development.md)
- [Research Insights](#research-insights)
- [Classics and foundations](#classics-and-foundations)
- [Semantic, spatial and embedding interfaces](#semantic-spatial-and-embedding-interfaces)
- [Native pixels and discrete masks](#native-pixels-and-discrete-masks)
- [Text prompts and interaction](#text-prompts-and-interaction)
- [Reinforcement learning, reasoning compression and deployment](#reinforcement-learning-reasoning-compression-and-deployment)
- [Interactive correction and medical segmentation](#interactive-correction-and-medical-segmentation)
- [Active perception, change and remote sensing](#active-perception-change-and-remote-sensing)
- [3D, geometry and volumetric segmentation](#3d-geometry-and-volumetric-segmentation)
- [Multiple targets and grouped evaluation](#multiple-targets-and-grouped-evaluation)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Unified segmentation and multitask models](#unified-segmentation-and-multitask-models)
- [Video temporal and streaming segmentation](#video-temporal-and-streaming-segmentation)
- [Background surveys](#background-surveys)

## Research Insights

### 1. Representations and pixel interfaces

- **Representations from language to pixels.** [LISA](https://arxiv.org/abs/2308.00692) connects SEG hidden states to mask decoding, [GLaMM](https://arxiv.org/abs/2311.03356) interleaves phrases with pixels, and [HiMTok](https://arxiv.org/abs/2503.13026) uses hierarchical discrete mask tokens. Match backbones, supervision and decoder budgets, then compare target identity, boundary errors, representation capacity and complete runtime. The HiMTok mask-perception entry evaluates multiple-choice answer accuracy; measure that capability, mask-token representation and pixel IoU separately. [Text4Seg++](https://arxiv.org/abs/2509.06321) autoregressively encodes masks with box-wise semantic bricks. Match tokenizers, resolutions and SAM settings when comparing complete mask strings and box-coordinate costs. The [HiMTok](https://arxiv.org/abs/2503.13026) mixed-length fine-tuning ablation gives82.8% cIoU with16 tokens on RefCOCO val;32 tokens add2.5 percentage points. Match fine-tuning recipes and report boundary detail, generation and decoding costs together.


[![A multi-granularity text-to-mask interface](assets/figures/InstructSeg-figure2.png)](assets/figures/InstructSeg-figure2.png)

**A multi-granularity text-to-mask interface.** InstructSeg connects video perception, text fusion and mask prediction in an end-to-end pipeline, linking language representations to the pixel-decoding budget.

Figure 2 · Cong Wei et al. · [Paper](https://arxiv.org/abs/2412.14006v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Native masks and backend costs.** [GenMask](https://arxiv.org/abs/2603.23906) and [LLMSeg](https://arxiv.org/abs/2610.29409) connect pixel generation to backends such as a VAE or spline rasterization; [FCLM](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.html) studies latent alignment of region tokens. Account for representation conversion, resolution, active parameters and postprocessing while evaluating region understanding and boundary generation separately. [FIRM](https://arxiv.org/abs/2608.13980) separates fixed-codebook lookup from continuous PACR refinement. At matched code granularity, resolution and training recipe, jointly report renderer supervision, pixel gains and additional computation. [STAMP](https://arxiv.org/abs/2512.00395) times dialogue generation separately from parallel mask forwards at each SEG. Report text length, SEG count, patch resolution and optional SAM refinement as separate cost components.


[![From geometry representations to pixel correction](assets/figures/LLMSeg-figure2.png)](assets/figures/LLMSeg-figure2.png)

**From geometry representations to pixel correction.** LLMSeg localizes instances, predicts box-confined B-splines and uses signed focus boxes for boundary additions and removals.

Figure 2 · Abdullah Hamdi et al. · [Paper](https://arxiv.org/abs/2610.29409v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Target sets and candidate selection

- **Instance completeness and query logic.** [InstructSAM](https://arxiv.org/abs/2605.26102) extends union masks into instance sets, while [InstanceBench](https://arxiv.org/abs/2610.09478) tests identity retention through different logical paths to the same target. Evaluate complete target sets, missed instances and query-induced identity switches together. [SetCon](https://arxiv.org/abs/2605.20110) unions masks on gRefCOCO and performs set matching with F1@0.5 on MUSE. Match the 0.7 confidence threshold and target set when comparing coverage, missed instances and duplicate predictions.


[![Interfaces for target generation and candidate discrimination](assets/figures/Rea2Seg-figure1.png)](assets/figures/Rea2Seg-figure1.png)

**Interfaces for target generation and candidate discrimination.** Rea2Seg connects candidate discovery and discriminative selection; the figure compares spatial prompting, latent-embedding decoding and candidate selection.

Figure 1 · Xinyan Gao et al. · [Paper](https://arxiv.org/abs/2606.09303v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Candidate references and deployed selection.** [Objev](https://arxiv.org/abs/2612.04416) decides among supplied candidates and [Rea2Seg](https://arxiv.org/abs/2606.09303) ranks multiple candidates. Report candidate recall, a single-candidate oracle and a greedy-union reference, then test deployed selection under matched pools, thresholds and sampling budgets to locate candidate-coverage and selection-decision errors separately. Read [FlowSeg](https://arxiv.org/abs/2605.29461) candidate oracles alongside deployed cIoU. Preserve per-domain failure-subset values and the author Avg separately, comparing gains under explicit aggregation weights.


[![Candidate discovery, scoring and reranking](assets/figures/Rea2Seg-figure3.png)](assets/figures/Rea2Seg-figure3.png)

**Candidate discovery, scoring and reranking.** An attention-driven generator supplies candidate regions; a mask evaluator reasons about and scores candidates before reranking them for output.

Figure 3 · Xinyan Gao et al. · [Paper](https://arxiv.org/abs/2606.09303v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Temporal roles and persistent identity

- **Temporal validity and object roles.** [PSG](https://arxiv.org/abs/2611.13785) distinguishes active/vacant states and [InterRVOS](https://arxiv.org/abs/2506.02356) separates actors from targets. Score query satisfaction at each time, target identity and mask propagation separately, retaining future-frame permissions and actual evidence access. [TCoVP](https://arxiv.org/abs/2610.25090) organizes its temporal chain over 16 frames sampled from the complete video and controls mask propagation with the predicted action interval. Record full-video evidence access, serialized output and action-valid intervals separately. [ORVOS](https://arxiv.org/abs/2604.11411) allows the correct referent to change with events under a fixed query. Define online identity evaluation through the arrived prefix, fixed past mask outputs and post-event recovery together.


[![Cross-frame language descriptions and pixel identity](assets/figures/VideoGLaMM-figure4.png)](assets/figures/VideoGLaMM-figure4.png)

**Cross-frame language descriptions and pixel identity.** Grounded video responses connect objects and phrases to per-frame pixel masks, making target identity and mask propagation visible along the temporal axis.

Figure 4 · Shehan Munasinghe et al. · [Paper](https://arxiv.org/abs/2411.04923v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Streaming caches and reconstructed identity.** [StreamingRVOS](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.html) caches semantics and invokes the model again on demand; [ST4R](https://openaccess.thecvf.com/content/CVPR2026/html/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.html) separates identity and state caches in reconstructed fields. Match history length and visible frames, then report semantic updates, tracking drift, reinvocation and reconstruction costs. [STAC](https://arxiv.org/abs/2607.02922) handles current frames and compressed history separately. With matched query visibility, jointly report online/offline quality, EMA warm-up and complete processing latency. [StreamingRVOS](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.html) controls reinvocation jointly through predicted mask confidence and adjacent pixel overlap. Match arrived frames, motion magnitude and tool budgets, jointly reporting trigger frequency, semantic identity retention and propagation quality.


[![Aggregation of spatial and temporal information](assets/figures/VideoGLaMM-figure2.png)](assets/figures/VideoGLaMM-figure2.png)

**Aggregation of spatial and temporal information.** VideoGLaMM combines local and global features through dual spatio-temporal encoders and vision–language adapters, then aligns language responses with per-frame pixel decoding.

Figure 2 · Shehan Munasinghe et al. · [Paper](https://arxiv.org/abs/2411.04923v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Interactive feedback and learning credit

- **Where corrective information comes from.** [IC-Seg](https://arxiv.org/abs/2605.17531) obtains user clarification, [EVOG](https://arxiv.org/abs/2611.04472) revisits point prompts, and [SWiM](https://arxiv.org/abs/2609.34863) revisits candidates during training. Treat new user information, model self-checking and tool feedback as separate axes, evaluating correction and stopping under complete interaction budgets. For SWiM, report ground-truth-selected training memory, default single-response inference and additional WM/MV budgets separately; match candidate counts when comparing distillation gains. [IBISAgent](https://arxiv.org/abs/2601.03054) supervises clicks through training GT error regions and uses predicted masks/history for deployment decisions. Match segmentation tools and complete trajectory budgets while evaluating click selection, pixel gains and stopping separately.


[![Visual grounding and query alignment](assets/figures/EVOG-figure1.png)](assets/figures/EVOG-figure1.png)

**Visual grounding and query alignment.** EVOG combines its overall grounding pipeline with query diversification and alignment, showing how language queries become explicit visual object prompts.

Figure 1 · Jun Huang et al. · [Paper](https://arxiv.org/abs/2611.04472v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Update targets and reward interfaces.** [GRTO](https://arxiv.org/abs/2605.23500) jointly updates policies and tools; [PixVL](https://arxiv.org/abs/2608.01354) constructs language cycles from annotated masks and assigns mask-token credit. Match supervision access, candidate counts and rollout budgets before checking local pixel gains, language capabilities and complete inference costs. [Seg-RSI](https://arxiv.org/abs/2612.05647) keeps the VLM fixed while evolving its harness and SAM2 decoder. Evaluate fixed-prompt screening and full-Dev per-task-gIoU selection on their respective cohorts, reporting development-set queries and offline training budgets. The selected [PSALM](https://arxiv.org/abs/2403.14598) segmentation branch aggregates pixel and conditional-classification losses, while [InstructSeg](https://arxiv.org/abs/2412.14006) adds language loss when supplied. Align task sampling, loss branches and weights before comparing retained language capability and pixel quality.


[![Reward transfer in the mask–text cycle](assets/figures/PixVL-figure3.png)](assets/figures/PixVL-figure3.png)

**Reward transfer in the mask–text cycle.** Temporally separated views and hard confusers verify captions. The selected caption conditions mask rollouts, and its reward weights mask-token advantages.

Figure 3 · Yicheng Xiao et al. · [Paper](https://arxiv.org/abs/2608.01354v2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. Medical acceptance and complete costs

- **Joint medical outcomes and backend controls.** [MedUP](https://arxiv.org/abs/2608.10635)'s Joint.5 combines answer and mask success; [GroundedSurg](https://arxiv.org/abs/2603.01108) separates box grounding from box-to-mask execution. Preserve patient, image and task units, then report presence decisions, localization, pixel quality and independent external evaluation. [SPIRE](https://arxiv.org/abs/2612.01507) jointly reports mask overlap, positional-answer accuracy and mask–text consistency. Hold the LLM judge and Text2Centroid version fixed, then interpret pixel and positional-semantic changes separately. [PRS-Med](https://arxiv.org/abs/2505.11872) maps GT-mask bounding-box centers to quadrant position labels. Group by source image and available patient identifiers, comparing position answers, mask quality and same-question joint success with explicit thresholds. [R2-Seg](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.html) uses patient-level80/20 splits and three rejection levels on a1:1 positive/negative-slice main test. Fix thresholds, vary prevalence and jointly report pixel quality, sensitivity, specificity and false positives per scan.


[![Surgical images, queries and spatial annotations](assets/figures/GroundedSurg-figure2.png)](assets/figures/GroundedSurg-figure2.png)

**Surgical images, queries and spatial annotations.** GroundedSurg connects surgical images, structured descriptions, and human and clinician verification to query and spatial-annotation construction.

Figure 2 · Tajamul Ashraf et al. · [Paper](https://arxiv.org/abs/2603.01108v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Input compression and region output.** [PAYN](https://arxiv.org/abs/2608.26142) compresses visual inputs, while [MedUP](https://arxiv.org/abs/2608.10635) compresses region outputs. Match tasks and pixel metrics, account jointly for encoding, generation, decoding, postprocessing and interactions, and plot quality against complete costs. [MedSAM-Agent](https://arxiv.org/abs/2602.03320) separates final-mask quality, positive gains, post-peak degradation and tool-call cost. Match simulated-trajectory supervision and tool versions when comparing quality-cost curves across the complete interaction.


[![The computation path for image and video reasoning segmentation](assets/figures/FastReasonSeg-figure1.png)](assets/figures/FastReasonSeg-figure1.png)

**The computation path for image and video reasoning segmentation.** The FastReasonSeg framework connects visual input, digital-twin representations and segmentation output, supporting stage-by-stage examination of representation and decoding costs.

Figure 1 · Yiqing Shen et al. · [Paper](https://arxiv.org/abs/2511.12368v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. Intermediate evidence and cross-domain capability

- **Intermediate evidence and grounding requirements.** [RSReasoner](https://arxiv.org/abs/2611.32536) controls queries over fixed targets; [FFSeg](https://arxiv.org/abs/2612.03399) fuses fixed perception models with whole-image/local revisiting. Match additional supervision and image visibility, then test inference demand, spatial grounding and answer changes after perturbing key evidence. RSReasoner pairs 5,800 targets with 75,400 queries across 13 conditions. Analyze query changes within target pairs, preserving grouped splits by source image and OSM entity.


[![Reasoning length and spatial fidelity](assets/figures/GeoReason-figure2.png)](assets/figures/GeoReason-figure2.png)

**Reasoning length and spatial fidelity.** GeoReason compares mask spatial fidelity along reasoning chains, supporting joint examination of localization error and evidence retention.

Figure 2 · Cheng Fan et al. · [Paper](https://arxiv.org/abs/2610.23416v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Task partitions across domains.** [GLaMM](https://arxiv.org/abs/2311.03356)'s dense language grounding and [InstructSAM](https://arxiv.org/abs/2605.26102)'s instance sets use different output units. Group evaluations by task, instance and patient/video source, reporting specialization, retained general capabilities and complete output coverage before interpreting cross-domain means. [LISA](https://arxiv.org/abs/2308.00692) equally averages sample IoUs for gIoU and pools pixel intersections/unions for cIoU. Report equal-sample and union-size-weighted results on the same split, stratifying target sizes. [WeatherReasonSeg](https://arxiv.org/abs/2603.17680) separates image-query pairs from real and synthetic weather. Group multi-dimensional queries by source image, jointly reporting gIoU, cIoU and GT-localized tool references. [GLaMM](https://arxiv.org/abs/2311.03356) mask recall jointly requires mask IoU and BERT similarity each>0.5 and normalizes by GT-mask count. Match assignment and text-model versions, comparing phrase coverage, language alignment and pixel overlap side by side.


[![Comparing coverage by concept category](assets/figures/ConverSeg-figure3.png)](assets/figures/ConverSeg-figure3.png)

**Comparing coverage by concept category.** ConverSeg groups concepts into five categories and compares their distributions with existing benchmarks, making capability coverage explicit.

Figure 3 · Aadarsh Sahoo et al. · [Paper](https://arxiv.org/abs/2602.13195v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Data and metrics

[Tasks, data and metrics](docs/benchmarks.md) · [Method and experimental comparisons](docs/comparisons.md) · [Mask representations and interfaces](docs/mask-representation.md) · [Mask-representation JSON](data/mask-representation.json) · [Interaction and learning JSON](data/interactive-rl.json) · [Paper JSON](data/papers.json) · [Paper CSV](data/papers.csv)

Read data origins, annotations, splits, evaluation denominators and complete computation budgets with explicit image, video, instance, patient and task units.


[![Hierarchical construction of pixel-grounding data](assets/figures/GLaMM-figure4.png)](assets/figures/GLaMM-figure4.png)

**Hierarchical construction of pixel-grounding data.** The GranD annotation pipeline connects object attributes, relational descriptions, scene graphs and contextual information, making the origins of region annotations and language descriptions explicit.

Figure 4 · Hanoona Rasheed et al. · [Paper](https://arxiv.org/abs/2311.03356v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and resources

[Author implementations](docs/implementation.md) · [Versions and resources](docs/resources.md) · [Per-paper analyses and entry points](docs/paper-notes.md) · [Figure credits](docs/figure-credits.md)

Read author implementations alongside model interfaces, candidate construction, feedback paths and training inputs. Use version entry points and per-paper analyses to examine visual input, mask representations and call budgets. The figure connects hard-confuser construction with verifier inputs.


[![Interfaces for constructing hard confusers](assets/figures/PixVL-figure4.png)](assets/figures/PixVL-figure4.png)

**Interfaces for constructing hard confusers.** PixVL constructs verifier options using region indexing, neighbor retrieval and same-image structural negatives, connecting candidate filtering to training inputs. The dot cloud and set diagrams are schematic.

Figure 4 · Yicheng Xiao et al. · [Paper](https://arxiv.org/abs/2608.01354v2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers

Entries retain first-submission and formal-publication precision, read versions and conference status. Preprints are organized by technical topic. Classics follow chronological order; other categories use reverse chronology.

### Classics and foundations

- **[2023-08-01][LISA] LISA: Reasoning Segmentation via Large Language Model** · CVPR 2024 · published · first submission · Read version: 2308.00692v3

  [Paper](https://arxiv.org/abs/2308.00692) · [PDF](https://arxiv.org/pdf/2308.00692v3) · [Code](https://github.com/dvlab-research/LISA)

  Connects a SEG output hidden vector to pixel decoding and introduces ReasonSeg for implicit-query segmentation.

- **[2023-11-06][GLaMM] GLaMM: Pixel Grounding Large Multimodal Model** · CVPR 2024 · published · first submission · Read version: 2311.03356v3

  [Paper](https://arxiv.org/abs/2311.03356) · [PDF](https://arxiv.org/pdf/2311.03356v3) · [Code](https://github.com/mbzuai-oryx/groundingLMM)

  Interleaves conversational phrases and pixel masks, supporting dense language grounding with GranD and grounded-conversation generation protocols.

- **[2024-01-18][OMG-Seg] OMG-Seg  : Is One Model Good Enough For All Segmentation?** · CVPR 2024 · published · first submission · Read version: 2401.10229v2

  [Paper](https://arxiv.org/abs/2401.10229) · [PDF](https://arxiv.org/pdf/2401.10229v2) · [Code](https://github.com/lxtGH/OMG-Seg)

  Unifies image/video/open-vocabulary/visual-prompt segmentation as query-mask classification, supplying shared perception for later MLLM pixel interfaces.

- **[2024-03-21][PSALM] PSALM: Pixelwise SegmentAtion with Large Multi-Modal Model** · ECCV 2024 · published · first submission · Read version: 2403.14598v1

  [Paper](https://arxiv.org/abs/2403.14598) · [PDF](https://arxiv.org/pdf/2403.14598v1) · [Code](https://github.com/zamling/PSALM)

  Separates LLM-updated mask proposals from conditional classification, unifying class-, sentence- and visual-prompt segmentation.

- **[2024-06-27][OMG-LLaVA] OMG-LLaVA  : Bridging Image-level, Object-level, Pixel-level Reasoning and Understanding** · NeurIPS 2024 · published · first submission · Read version: 2406.19389v2

  [Paper](https://arxiv.org/abs/2406.19389) · [PDF](https://arxiv.org/pdf/2406.19389v2) · [Code](https://github.com/lxtGH/OMG-Seg)

  A unified perception module encodes pixel/object tokens and connects language outputs to a frozen mask decoder through perception priors, reducing duplicate visual encoders.

- **[2024-09-01][SAM4MLLM] SAM4MLLM: Enhance Multi-Modal Large Language Model for Referring Expression Segmentation** · ECCV 2024 · published · first submission · Read version: 2409.10542v3

  [Paper](https://arxiv.org/abs/2409.10542) · [PDF](https://arxiv.org/pdf/2409.10542v3) · [Code](https://github.com/AI-Application-and-Integration-Lab/SAM4MLLM)

  Converts mask supervision into textual boxes/positive-and-negative points, comparing one-pass PPG with two-round active-query PQPP.

- **[2024-12-18][InstructSeg] InstructSeg: Unifying Instructed Visual Segmentation with Multi-modal Large Language Models** · ICCV 2025 · published · first submission · Read version: 2412.14006v1

  [Paper](https://arxiv.org/abs/2412.14006) · [PDF](https://arxiv.org/pdf/2412.14006v1) · [Code](https://github.com/congvvc/InstructSeg)

  Unifies image/video referring and reasoning segmentation through object-aware reference-frame compression and visually guided multigranular text fusion.

- **[2025-03-03][UFO] UFO: A Unified Approach to Fine-grained Visual Perception via Open-ended Language Interface** · NeurIPS 2025 · published · first submission · Read version: 2503.01342v3

  [Paper](https://arxiv.org/abs/2503.01342) · [PDF](https://arxiv.org/pdf/2503.01342v3) · [Code](https://github.com/nnnth/UFO)

  Retrieves MLLM image features with mask-token hidden vectors to generate pixel masks, using multiple tokens for upsampling.

- **[2025-03-17][HiMTok] HiMTok: Learning Hierarchical Mask Tokens for Image Segmentation with Large Multimodal Model** · ICCV 2025 · published · first submission · Read version: 2503.13026v2

  [Paper](https://arxiv.org/abs/2503.13026) · [PDF](https://arxiv.org/pdf/2503.13026v2) · [Code](https://github.com/yayafengzi/LMM-HiMTok)

  Learns a hierarchical mask tokenizer with at most 32 discrete tokens, supporting coarse-to-fine prediction and mask decoding without the original image.

- **[2025-04-10][GLUS] GLUS: Global-Local Reasoning Unified into A Single Large Language Model for Video Segmentation** · arXiv 2025 · preprint · first submission · Read version: 2504.07962v1

  [Paper](https://arxiv.org/abs/2504.07962) · [PDF](https://arxiv.org/pdf/2504.07962v1) · [Code](https://github.com/GLUS-video/GLUS)

  Combines sparse global-context frames with locally consecutive query frames and jointly optimizes SAM2 memory with an MLLM for video-target persistence.

### Semantic, spatial and embedding interfaces

- **[2026-12-02][FFSeg] FFSeg: Freeze-and-Fuse for Remote Sensing Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2612.03399v1

  [Paper](https://arxiv.org/abs/2612.03399) · [PDF](https://arxiv.org/pdf/2612.03399v1) · [Project](https://github.com/zhangyifan25/FFSeg)

  Combines fixed prompted VLMs and SAM with two supervised fusion networks and global/local revisiting for remote-sensing reasoning segmentation.

- **[2026-09-17][AgriScope] AgriScope: Pixel-Grounded Multimodal Understanding for Agricultural Images** · arXiv 2026 · preprint · first submission · Read version: 2609.20325v1

  [Paper](https://arxiv.org/abs/2609.20325) · [PDF](https://arxiv.org/pdf/2609.20325v1) · [Code](https://github.com/boudiafA/AgriScope)

  Connects biological semantics, dense spatial features and language SEG states for agricultural images, with domain-specific multitask pixel-language data.

- **[2026-09-08][SCoSeg] SCoSeg: What–Where Specialization with Semantic Conditioning for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2609.08867v2

  [Paper](https://arxiv.org/abs/2609.08867) · [PDF](https://arxiv.org/pdf/2609.08867v2)

  Uses semantic prompts in coarse-box prediction and ROI refinement before SAM3 jointly reads semantic/spatial prompts.

- **[2026-07-06][DGSeg] DGSeg: Dynamic Gating of Semantic–Spatial Guided Predictions for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2607.04779v1

  [Paper](https://arxiv.org/abs/2607.04779) · [PDF](https://arxiv.org/pdf/2607.04779v1) · [Code](https://github.com/RZZeng/DGSeg)

  Feeds semantic descriptions and spatial boxes to independent SAM3 branches, then dynamically gates their pixel outputs.

- **[2026-05-28][FlowSeg] FlowSeg: Dynamic Semantic Guidance for LLM-Conditioned Segmentation** · ICML 2026 · published · first submission · Read version: 2605.29461v1

  [Paper](https://arxiv.org/abs/2605.29461) · [PDF](https://arxiv.org/pdf/2605.29461v1) · [Venue](https://proceedings.mlr.press/v306/zhang26bb.html) · [Project](https://zkzhang98.github.io/FlowSeg_page)

  Continuously updates language conditions and candidate queries within the mask decoder to reduce semantic target-selection errors.

- **[2026-05-21][SegCompass] SegCompass: Exploring Interpretable Alignment with Sparse Autoencoders for Enhanced Reasoning Segmentation** · CVPR 2026 · published · first submission · Read version: 2605.22658v1

  [Paper](https://arxiv.org/abs/2605.22658) · [PDF](https://arxiv.org/pdf/2605.22658v1) · [Code](https://github.com/ZhenyuLU-Heliodore/SegCompass)

  Uses a fixed sparse autoencoder to form concept-slot heatmaps linking CoT hidden states and pixel decoding.

- **[2026-05-08][Qwen3-VL-Seg] Qwen3-VL-Seg: Unlocking Open-World Referring Segmentation with Vision-Language Grounding** · arXiv 2026 · preprint · first submission · Read version: 2605.07141v1

  [Paper](https://arxiv.org/abs/2605.07141) · [PDF](https://arxiv.org/pdf/2605.07141v1)

  Uses predicted boxes as structural priors for a compact native mask decoder and explicitly evaluates recovery of general MLLM capabilities.

- **[2026-04-20][AnchorSeg] AnchorSeg: Language Grounded Query Banks for Reasoning Segmentation** · ACL 2026 · published · first submission · Read version: 2604.18562v3

  [Paper](https://arxiv.org/abs/2604.18562) · [PDF](https://arxiv.org/pdf/2604.18562v3) · [Code](https://github.com/rui-qian/AnchorSeg)

  Separates SEG spatial anchors from multiple context queries and aligns language/pixels with token-mask cycle consistency.

- **[2026][FCLM] Hugging Visual Prompt and Segmentation Tokens: Consistency Learning for Fine-Grained Visual Understanding in MLLMs** · CVPR 2026 · published · publication_year · Read version: CVPR2026-Hugging

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.pdf)

  Aligns visual-region position tokens and output SEG through two-stage self-reconstruction/latent consistency, jointly supporting captioning and grounding.

- **[2026][OVCOS-Binding] Training-Free Open-Vocabulary Camouflaged Object Segmentation via Fine-Grained Object Binding and Adaptive Hybrid Prompt** · CVPR 2026 · published · publication_year · Read version: CVPR2026-OVCamo

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.pdf)

  Binds SAM prompts to offline MLLM descriptions and CLIP region statistics for open-vocabulary camouflaged objects.

- **[2025-11-10][NOVO] NOVO: Bridging LLaVA and SAM with Visual-only Prompts for Reasoning Segmentation** · arXiv 2025 · preprint · first submission · Read version: 2511.06651v1

  [Paper](https://arxiv.org/abs/2511.06651) · [PDF](https://arxiv.org/pdf/2511.06651v1)

  Converts MLLM SEG–visual-patch similarity into masks and positive/negative point prompts, then uses SAM candidates to refine boundaries and instance outputs.

- **[2025-10-19][LENS-Keypoints] Robust Reasoning Segmentation for Open-World MLLMs without Catastrophic Forgetting** · IJCV 2026 · published · first submission · Read version: 2510.16785v2

  [Paper](https://arxiv.org/abs/2510.16785) · [PDF](https://arxiv.org/pdf/2510.16785v2) · [Code](https://github.com/HKUST-LongGroup/LENS)

  Trains a keypoint head on accessible intermediate features of a frozen MLLM to add segmentation tools, while separately evaluating general tasks and routing.

- **[2025-10-13][CoPRS] CoPRS: Learning Positional Prior from Chain-of-Thought for Reasoning Segmentation** · ICLR 2026 · published · first submission · Read version: 2510.11173v3

  [Paper](https://arxiv.org/abs/2510.11173) · [PDF](https://arxiv.org/pdf/2510.11173v3) · [Code](https://github.com/ZhenyuLU-Heliodore/CoPRS)

  Generates a condensed position token after CoT, directly queries pixel features for a supervised heatmap and combines GRPO with pixel losses.

- **[2025-08-19][LENS] LENS: Learning to Segment Anything with Unified Reinforced Reasoning** · AAAI 2026 · published · first submission · Read version: 2508.14153v2

  [Paper](https://arxiv.org/abs/2508.14153) · [PDF](https://arxiv.org/pdf/2508.14153v2) · [Code](https://github.com/hustvl/LENS)

  Appends contextual queries after CoT and box generation to connect SAM2, jointly optimizing format/box/mask rewards and pixel supervision.

- **[2025-07-17][HRSeg] HRSeg: High-Resolution Visual Perception and Enhancement for Reasoning Segmentation** · arXiv 2025 · preprint · first submission · Read version: 2507.12883v2

  [Paper](https://arxiv.org/abs/2507.12883) · [PDF](https://arxiv.org/pdf/2507.12883v2)

  Adds global/local high-resolution features and region interaction to SAM proposals, learning semantic similarity and IoP to select/merge target masks.

### Native pixels and discrete masks

- **[2026-11-11][OVB] Open Vision Banana: A Fully Open Recipe for Generative Visual Perception** · arXiv 2026 · preprint · first submission · Read version: 2611.15844v1

  [Paper](https://arxiv.org/abs/2611.15844) · [PDF](https://arxiv.org/pdf/2611.15844v1) · [Code](https://github.com/OpenVisionBanana/OpenVisionBanana)

  Uses a public image generator to render perception outputs as RGB, reads masks through deterministic colors and ensembles reordered legends to improve binding.

- **[2026-10-21][LLMSeg] LLMSeg: Training-Free Text-Prompted Image Segmentation with B-Splines** · arXiv 2026 · preprint · first submission · Read version: 2610.29409v1

  [Paper](https://arxiv.org/abs/2610.29409) · [PDF](https://arxiv.org/pdf/2610.29409v1)

  A fixed general MLLM emits rasterizable B-spline boundaries and revises them over multiple turns, using a deterministic mask backend.

- **[2026-09-28][SegBanana] SegBanana: Steering Unified Multimodal Models into Medical Segmenters** · arXiv 2026 · preprint · first submission · Read version: 2609.34235v1

  [Paper](https://arxiv.org/abs/2609.34235) · [PDF](https://arxiv.org/pdf/2609.34235v1)

  Combines retrieved medical support examples, fixed image generation/editing and comparative feedback in a state-controlled mask-construction process.

- **[2026-08-14][FIRM] FIRM: Fine-Grained Intra-Token Representation of Masks for Remote Sensing Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.13980v1

  [Paper](https://arxiv.org/abs/2608.13980) · [PDF](https://arxiv.org/pdf/2608.13980v1) · [Code](https://github.com/earth-insights/FIRM)

  Predicts binary subgrid-pattern codes within each visual token and restores boundaries with a continuous residual renderer.

- **[2026-08-11][MedUP] MedUP: Bridging Medical Understanding and Perception with Adaptive Region Tokens** · arXiv 2026 · preprint · first submission · Read version: 2608.10635v3

  [Paper](https://arxiv.org/abs/2608.10635) · [PDF](https://arxiv.org/pdf/2608.10635v3)

  Uses fidelity-constrained adaptive region codes for medical region inputs, segmentation, QA and multiregion output, with separate joint-evidence success evaluation.

- **[2026-08-02][PixVL] PixVL: Self-Supervised Training of Pixel-Level MLLMs via a Unified Mask--Text Consistency Cycle** · arXiv 2026 · preprint · first submission · Read version: 2608.01354v2

  [Paper](https://arxiv.org/abs/2608.01354) · [PDF](https://arxiv.org/pdf/2608.01354v2)

  Combines mask-to-text descriptions with text-to-mask cycle checks to study discriminative language and pixel-output credit assignment.

- **[2026-03-25][GenMask] GenMask: Adapting DiT for Segmentation via Direct Mask Generation** · CVPR 2026 · published · first submission · Read version: 2603.23906v2

  [Paper](https://arxiv.org/abs/2603.23906) · [PDF](https://arxiv.org/pdf/2603.23906v2)

  Adapts an image-generation DiT to deterministic one-step mask generation, retains joint image generation and compares VAE mask readout with a dedicated segmentation head.

- **[2026-03-19][SELF1E] Rethinking MLLM Itself as a Segmenter with a Single Segmentation Token** · CVPR 2026 · published · first submission · Read version: 2603.19026v1

  [Paper](https://arxiv.org/abs/2603.19026) · [PDF](https://arxiv.org/pdf/2603.19026v1) · [Code](https://github.com/ANDYZAQ/SELF1E/tree/4b9c56557600a06f04afe973ab23e378c091e379)

  Multiplies a single SEG representation by high-resolution image features to produce masks; residual feature restoration and amplification address localization losses from visual compression.

- **[2025-11-29][STAMP] Better, Stronger, Faster: Tackling the Trilemma in MLLM-based Segmentation with Simultaneous Textual Mask Prediction** · CVPR 2026 · published · first submission · Read version: 2512.00395v1

  [Paper](https://arxiv.org/abs/2512.00395) · [PDF](https://arxiv.org/pdf/2512.00395v1) · [Code](https://github.com/HKUST-LongGroup/STAMP)

  Uses two-stage parallel patch masks; STAMPlus extends this with structured target IDs, shared multiclass masks and one checkpoint across tasks.

- **[2025-09-08][Text4Seg++] Text4Seg++: Advancing Image Segmentation via Generative Language Modeling** · arXiv 2025 · preprint · first submission · Read version: 2509.06321v1

  [Paper](https://arxiv.org/abs/2509.06321) · [PDF](https://arxiv.org/pdf/2509.06321v1)

  Autoregressively represents masks as binary semantic bricks inside boxes, unifying referring, reasoning, target-absent and remote-sensing segmentation in one language model.

### Text prompts and interaction

- **[2026-05-28][VisHarness] Train the Agent, Not the Expert: Learning to Harness Heterogeneous Experts for Multi-Turn Visual Reasoning** · NeurIPS 2026 (accepted) · first submission · Read version: 2605.29894v2

  [Paper](https://arxiv.org/abs/2605.29894) · [PDF](https://arxiv.org/pdf/2605.29894v2) · [Code](https://github.com/fyw1999/VisHarness)

  Trains segmentation/counting tool policies through SFT and multiturn GRPO over fixed visual experts, using text placeholders to bound visual-history costs.

- **[2026-05-19][VASA] Vision Harnessing Agent for Open Ad-hoc Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.19410v2

  [Paper](https://arxiv.org/abs/2605.19410) · [PDF](https://arxiv.org/pdf/2605.19410v2) · [Code](https://github.com/Wayne2Wang/VASA)

  Uses fixed VLM/SAM3 experts, persistent working masks, deterministic set editing, planning and recovery for ad-hoc visual concepts.

- **[2026-05-17][IC-Seg] Don't Guess, Just Ask: Resolving Ambiguity in Referring Segmentation via Multi-turn Clarification** · arXiv 2026 · preprint · first submission · Read version: 2605.17531v2

  [Paper](https://arxiv.org/abs/2605.17531) · [PDF](https://arxiv.org/pdf/2605.17531v2) · [Project](https://github.com/iSEE-Laboratory/IC-Seg)

  Clarifies the user's intended target before grounding/segmentation, training when to ask and stop with trajectory, turn and step signals.

- **[2026-05-13][Seg-Agent] Seg-Agent: Test-Time Multimodal Reasoning for Training-Free Language-Guided Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.12953v1

  [Paper](https://arxiv.org/abs/2605.12953) · [PDF](https://arxiv.org/pdf/2605.12953v1) · [Project](https://github.com/Fanye12/Seg-Agent)

  Uses multiview box proposals, visual selection and revision to improve segmentation with fixed models and no added task training.

- **[2026-02-13][ConverSeg] Conversational Image Segmentation: Grounding Abstract Concepts with Scalable Supervision** · CVPR 2026 · published · first submission · Read version: 2602.13195v1

  [Paper](https://arxiv.org/abs/2602.13195) · [PDF](https://arxiv.org/pdf/2602.13195v1)

  Trains segmentation on conversational intent and positive/negative targets, supplies a benchmark with human queries and explicitly handles target-absent instructions.

- **[2026-01-24][CoT-Seg] CoT-Seg: Rethinking Segmentation with Chain-of-Thought Reasoning and Self-Correction** · arXiv 2026 · preprint · first submission · Read version: 2601.17420v1

  [Paper](https://arxiv.org/abs/2601.17420) · [PDF](https://arxiv.org/pdf/2601.17420v1)

  Uses a reasoner to generate capability-compatible meta-queries; an evaluator inspects masks, proposes region additions/subtractions and can roll back. External retrieval is optional.

- **[2025-12-31][EVOL-SAM3] Evolving, Not Training: Zero-Shot Reasoning Segmentation via Evolutionary Prompting** · arXiv 2025 · preprint · first submission · Read version: 2512.24702v1

  [Paper](https://arxiv.org/abs/2512.24702) · [PDF](https://arxiv.org/pdf/2512.24702v1) · [Code](https://github.com/AHideoKuzeA/Evol-SAM3)

  Evolves textual prompts on frozen MLLM/SAM3 through semantic gates, pairwise tournaments and geometric-candidate arbitration as test-time search.

- **[2025-12-30][RSAgent] RSAgent: Learning to Reason and Act for Text-Guided Segmentation via Multi-Turn Tool Invocations** · arXiv 2025 · preprint · first submission · Read version: 2512.24023v1

  [Paper](https://arxiv.org/abs/2512.24023) · [PDF](https://arxiv.org/pdf/2512.24023v1)

  Learns zoom, rotation, SAM2 prompts and stopping through synthetic multi-turn tool-trajectory cold starts and joint process/terminal GRPO.

- **[2025-12-11][GETok] Grounding Everything in Tokens for Multimodal Large Language Models** · CVPR 2026 · published · first submission · Read version: 2512.10554v2

  [Paper](https://arxiv.org/abs/2512.10554) · [PDF](https://arxiv.org/pdf/2512.10554v2)

  Adds 2D grid and offset/delete tokens to the language vocabulary, representing points, boxes, masks and polylines through proposal then refinement.

- **[2025-06-04][RSVP] RSVP: Reasoning Segmentation via Visual Prompting and Multi-modal Chain-of-Thought** · ACL 2025 · published · first submission · Read version: 2506.04277v1

  [Paper](https://arxiv.org/abs/2506.04277) · [PDF](https://arxiv.org/pdf/2506.04277v1)

  Compresses MLLM reasoning into grid-region IDs and object names as spatial/semantic prompts for a trained vision-language segmentation module.

- **[2025-03-11][SegAgent] SegAgent: Exploring Pixel Understanding Capabilities in MLLMs by Imitating Human Annotator Trajectories** · CVPR 2025 · published · first submission · Read version: 2503.08625v1

  [Paper](https://arxiv.org/abs/2503.08625) · [PDF](https://arxiv.org/pdf/2503.08625v1) · [Code](https://github.com/aim-uofa/SegAgent)

  Simulates human annotation clicks from GT errors, learns a multi-turn policy that inspects masks and uses a PRM to select candidate actions.

### Reinforcement learning, reasoning compression and deployment

- **[2026-11-11][HISD] Hint-Informed Self-Distillation for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2611.14931v1

  [Paper](https://arxiv.org/abs/2611.14931) · [PDF](https://arxiv.org/pdf/2611.14931v1)

  An EMA teacher conditioned on annotation-derived Segment Hints rescores student trajectories, changing token-update magnitudes only for positive advantages.

- **[2026-10-30][DA-CoT] Attention Maps Know When to Think: Training-Free Difficulty-Aware Chain-of-Thought for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2610.41618v1

  [Paper](https://arxiv.org/abs/2610.41618) · [PDF](https://arxiv.org/pdf/2610.41618v1) · [Project](https://github.com/chanseul01/DA-CoT)

  Uses attention entropy to choose CoT or direct answering and switches strategies once when coordinate formatting fails.

- **[2026-09-28][SWiM] Revisit to Segment: Working Memory Distillation for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2609.34863v3

  [Paper](https://arxiv.org/abs/2609.34863) · [PDF](https://arxiv.org/pdf/2609.34863v3)

  Distills working memory from revisited attempts into a single-pass segmentation policy, combining token-level JSD and pixel-outcome GRPO.

- **[2026-09-25][LIRSeg] Skip the Talk, Re-Focus on Vision: Latent Reasoning for Reasoning Segmentation in Multimodal Large Language Models** · arXiv 2026 · preprint · first submission · Read version: 2609.30783v1

  [Paper](https://arxiv.org/abs/2609.30783) · [PDF](https://arxiv.org/pdf/2609.30783v1)

  Replaces long explicit CoT with 4 learned latent tokens, using spatial alignment and RL for target inference and localization.

- **[2026-08-15][FloodReasonBench] FloodReasonBench: Benchmarking VLM Reasoning Segmentation for Embodied Flood Response at the Edge** · arXiv 2026 · preprint · first submission · Read version: 2608.15410v1

  [Paper](https://arxiv.org/abs/2608.15410) · [PDF](https://arxiv.org/pdf/2608.15410v1)

  Separates flood-language segmentation from Jetson prefix computation, compressed-feature communication and remote processing to expose split-point quality/cost tradeoffs.

- **[2026-08-02][VespaSeg] VespaSeg: A Resource-Aware Ground-then-Segment Pipeline for Referring Expression Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.01077v1

  [Paper](https://arxiv.org/abs/2608.01077) · [PDF](https://arxiv.org/pdf/2608.01077v1) · [Code](https://github.com/Savidilsh/VespaSeg)

  Uses Florence-2 and MobileSAM in a compact ground-then-segment pipeline, reporting mask quality, model memory and cached-image query costs separately.

- **[2026-07-16][OP-HRG] Reasoning-Guided Part-Level Visual Grounding via Reinforcement Learning** · arXiv 2026 · preprint · first submission · Read version: 2607.15374v1

  [Paper](https://arxiv.org/abs/2607.15374) · [PDF](https://arxiv.org/pdf/2607.15374v1) · [Code](https://github.com/sajeedmehrab/op-hrg)

  Combines object-to-part hierarchical localization, reflection and optional crop re-encoding with part-specific GRPO and anti-degradation rewards.

- **[2026-07-13][CycleGRPO] Actor as Its Own Critic: Unifying Region Understanding and Localization via CycleGRPO** · ECCV 2026 (accepted) · accepted · first submission · Read version: 2607.11581v2

  [Paper](https://arxiv.org/abs/2607.11581) · [PDF](https://arxiv.org/pdf/2607.11581v2) · [Code](https://github.com/devinxzhang/CycleGRPO)

  Trains region description and reverse localization in one model through a cycle, testing capability tradeoffs against one-direction optimization.

- **[2026-07-07][SegAnswer] Segmentation before Answering: Pixel Grounding for MLLM Visual Reasoning** · arXiv 2026 · preprint · first submission · Read version: 2607.05798v1

  [Paper](https://arxiv.org/abs/2607.05798) · [PDF](https://arxiv.org/pdf/2607.05798v1)

  Uses segmentation as a visual-thinking action, reinserting predicted-region patches before answers and post-training on final-answer rewards.

- **[2026-06-26][PAYN] Position Is All You Need: A Free Lunch Token Compression Strategy for MLLM-based Referring Expression Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.26142v1

  [Paper](https://arxiv.org/abs/2608.26142) · [PDF](https://arxiv.org/pdf/2608.26142v1) · [Code](https://github.com/YuhanLiu231/PAYN)

  Studies spatial distortion under visual-token compression, using spatially uniform selection and original position IDs for referring-segmentation quality/compute tradeoffs.

- **[2026-05-22][GRTO] GRTO: Group Relative Tool Optimization for Referring Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.23500v4

  [Paper](https://arxiv.org/abs/2605.23500) · [PDF](https://arxiv.org/pdf/2605.23500v4)

  Jointly optimizes MLLM policies and differentiable segmentation tools, distinguishing fixed-tool GRPO, offline tool bootstrap and joint post-training.

- **[2026-04-02][WISE] Efficient Reasoning via Thought Compression for Language Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2604.02040v1

  [Paper](https://arxiv.org/abs/2604.02040) · [PDF](https://arxiv.org/pdf/2604.02040v1) · [Code](https://github.com/mrazhou/WISE)

  Trains a sequence of short thought, answer and subsequent long explanation; self-similarity/length feedback compresses reasoning, and inference omits the long explanation.

- **[2026-03-15][StAR] StAR: Segment Anything Reasoner** · arXiv 2026 · preprint · first submission · Read version: 2603.14382v2

  [Paper](https://arxiv.org/abs/2603.14382) · [PDF](https://arxiv.org/pdf/2603.14382v2) · [Code](https://github.com/ysj9909/StAR)

  Builds ReasonSeg-X/R and scales prompt-based reasoning segmentation through graded pixel rewards, extreme-advantage sampling and multi-response mask aggregation.

- **[2026-03-04][DPAD] Discriminative Perception via Anchored Description for Reasoning Segmentation** · CVPR 2026 · published · first submission · Read version: 2603.04002v1

  [Paper](https://arxiv.org/abs/2603.04002) · [PDF](https://arxiv.org/pdf/2603.04002v1) · [Code](https://github.com/mrazhou/DPAD)

  Adds a target-anchored caption-relative semantic reward to GRPO geometry rewards, encouraging focused localization and shorter responses.

- **[2026-02-25][Dr-Seg] Dr. Seg: Revisiting GRPO Training for Visual Large Language Models through Perception-Oriented Design** · CVPR 2026 · published · first submission · Read version: 2603.00152v2

  [Paper](https://arxiv.org/abs/2603.00152) · [PDF](https://arxiv.org/pdf/2603.00152v2) · [Code](https://github.com/eVI-group-SCU/Dr-Seg)

  Encourages multiview exploration with look evidence prompts and applies GRPO to continuous box/count/point rewards normalized by historical quantiles.

- **[2026-01-15][DR2Seg] DR²Seg: Decomposed Two-Stage Rollouts for Efficient Reasoning Segmentation in Multimodal Large Language Models** · ICML 2026 · published · first submission · Read version: 2601.09981v2

  [Paper](https://arxiv.org/abs/2601.09981) · [PDF](https://arxiv.org/pdf/2601.09981v2) · [Code](https://github.com/harrylin-hyl/DR2Seg)

  During training, refers again using a model-generated target description, combining description verification and conditional length rewards to compress reasoning.

- **[2026][RISE] Reasoning via Implicit Self-supervised Emergence for Instruction Segmentation** · AAAI 2026 · published · publication_year · Read version: AAAI2026-38382

  [Paper](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344) · [Code](https://github.com/mrazhou/RISE)

  Trains localization using frozen-CLIP semantic similarity between predicted regions/instructions without training GT boxes or masks, then connects SAM2.

- **[2025-11-15][FastReasonSeg] Fast Reasoning Segmentation for Images and Videos** · CVPR 2026 · published · first submission · Read version: 2511.12368v1

  [Paper](https://arxiv.org/abs/2511.12368) · [PDF](https://arxiv.org/pdf/2511.12368v1)

  Distills reasoning and tool plans over structured digital twins, optimizing small language models with GT segmentation rewards and teacher-reasoning scores.

- **[2025-06-27][Seg-R1] Seg-R1: Segmentation Can Be Surprisingly Simple with Reinforcement Learning** · arXiv 2025 · preprint · first submission · Read version: 2506.22624v1

  [Paper](https://arxiv.org/abs/2506.22624) · [PDF](https://arxiv.org/pdf/2506.22624v1)

  Learns GRPO box/point/label policies from foreground-mask GT, tests transfer to textual referring/implicit segmentation and exposes exploitation of structural rewards.

- **[2025-05-29][PixelThink] PixelThink: Towards Efficient Chain-of-Pixel Reasoning** · arXiv 2025 · preprint · first submission · Read version: 2505.23727v1

  [Paper](https://arxiv.org/abs/2505.23727) · [PDF](https://arxiv.org/pdf/2505.23727v1)

  Modulates training length rewards with external difficulty and generation-probability margins, evaluating segmentation/explanation through composite per-token measures.

- **[2025-05-28][SAM-R1] SAM-R1: Leveraging SAM for Reward Feedback in Multimodal Segmentation via Reinforcement Learning** · arXiv 2025 · preprint · first submission · Read version: 2505.22596v1

  [Paper](https://arxiv.org/abs/2505.22596) · [PDF](https://arxiv.org/pdf/2505.22596v1)

  Feeds GT quality of SAM masks into GRPO and uses asymmetric clipping with a token-aggregated optimization objective.

- **[2025-03-09][Seg-Zero] Seg-Zero: Reasoning-Chain Guided Segmentation via Cognitive Reinforcement** · arXiv 2025 · preprint · first submission · Read version: 2503.06520v3

  [Paper](https://arxiv.org/abs/2503.06520) · [PDF](https://arxiv.org/pdf/2503.06520v3) · [Code](https://github.com/JIA-Lab-research/Seg-Zero)

  Learns box/point geometry with GRPO without CoT cold-start annotations, decoupling reasoning and a frozen segmenter.

### Interactive correction and medical segmentation

- **[2026-12-03][Seg-RSI] Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2612.05647v1

  [Paper](https://arxiv.org/abs/2612.05647) · [PDF](https://arxiv.org/pdf/2612.05647v1)

  Keeps the VLM fixed while offline execution diagnostics co-evolve the agent harness and SAM2 decoder, selecting versions by complete-system development-set gains.

- **[2026-12-01][SPIRE] SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2612.01507v1

  [Paper](https://arxiv.org/abs/2612.01507) · [PDF](https://arxiv.org/pdf/2612.01507v1)

  Uses multigranular spatial latent states, paired attention biases and reciprocal vision-language feedback to generate medical masks and location explanations jointly.

- **[2026-10-20][SurgReasonSeg] Complexity-Aware Surgical Video Reasoning Segmentation with Digital Twin and Context Memory** · arXiv 2026 · preprint · first submission · Read version: 2610.28776v1

  [Paper](https://arxiv.org/abs/2610.28776) · [PDF](https://arxiv.org/pdf/2610.28776v1)

  Indexes surgical-video digital-twin candidate masks and selects targets using two reasoning-length adapters, temporal windows and case memory.

- **[2026-09-18][SIRA] SIRA: Reasoning-Aware Surgical Instrument Segmentation via Query-Anchored Alignment** · arXiv 2026 · preprint · first submission · Read version: 2609.21402v1

  [Paper](https://arxiv.org/abs/2609.21402) · [PDF](https://arxiv.org/pdf/2609.21402v1) · [Code](https://github.com/linxir226/SIRA)

  Separates surgical-target SEG states from 64 global QUERY representations, and aligns each query with both pixel features and target prompts.

- **[2026-08-27][MedREAL] From Reasoning to Pixels: Grounded Medical Multimodal LLMs for VQA and Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.26856v1

  [Paper](https://arxiv.org/abs/2608.26856) · [PDF](https://arxiv.org/pdf/2608.26856v1) · [Project](https://github.com/NUST-Machine-Intelligence-Laboratory/MedREAL)

  Pools reasoning representations from QA hidden states and fuses SAM visual context to produce medical answers and evidence masks jointly.

- **[2026-08-10][MedPixel] MedPixel: A Unified Pixel-Language Model for Medical Reasoning and Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.09818v1

  [Paper](https://arxiv.org/abs/2608.09818) · [PDF](https://arxiv.org/pdf/2608.09818v1)

  Combines medical pixel-language alignment and offline pixel preferences for explicit/implicit, explanatory and interactive segmentation.

- **[2026-03-01][AG-VAS] AG-VAS: Anchor-Guided Zero-Shot Visual Anomaly Segmentation with Large Multimodal Models** · CVPR 2026 · published · first submission · Read version: 2603.01305v2

  [Paper](https://arxiv.org/abs/2603.01305) · [PDF](https://arxiv.org/pdf/2603.01305v2) · [Code](https://github.com/xiaozhen228/AG-VAS)

  Jointly decodes absolute anomaly and normal/anomaly-relative semantic anchors, separately evaluating anomaly regions and empty-mask rejection on normal images.

- **[2026-03-01][GroundedSurg] GroundedSurg: A Multi-Procedure Benchmark for Language-Conditioned Surgical Tool Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2603.01108v1

  [Paper](https://arxiv.org/abs/2603.01108) · [PDF](https://arxiv.org/pdf/2603.01108v1) · [Code](https://github.com/gaash-lab/GroundedSurg)

  Builds a language-conditioned surgical-instrument instance benchmark and compares pipelines in which MLLMs predict boxes/points for frozen mask backends.

- **[2026-02-03][MedSAM-Agent] MedSAM-Agent: Empowering Interactive Medical Image Segmentation with Multi-turn Agentic Reinforcement Learning** · arXiv 2026 · preprint · first submission · Read version: 2602.03320v1

  [Paper](https://arxiv.org/abs/2602.03320) · [PDF](https://arxiv.org/pdf/2602.03320v1) · [Code](https://github.com/CUHK-AIM-Group/MedSAM-Agent)

  Cold-starts from simulated-expert mixed box/click trajectories, then learns medical multi-turn segmentation and stopping with terminal-quality and process-cost rewards.

- **[2026-01-06][IBISAgent] IBISAgent: Reinforcing Pixel-Level Visual Reasoning in MLLMs for Universal Biomedical Object Referring and Segmentation** · CVPR 2026 · published · first submission · Read version: 2601.03054v4

  [Paper](https://arxiv.org/abs/2601.03054) · [PDF](https://arxiv.org/pdf/2601.03054v4) · [Code](https://github.com/Yankai96/IBISAgent)

  Learns medical segmentation corrections through visible mask feedback, positive/negative clicks and stopping, using cold-start trajectories and fine-grained RL.

- **[2026][R2-Seg] R2-Seg: Training-Free OOD Medical Tumor Segmentation via Anatomical Reasoning and Statistical Rejection** · CVPR 2026 · published · publication_year · Read version: CVPR2026-R2-Seg

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.pdf)

  Plans anatomical-anchor ROIs with an LLM, then combines frozen BioMedParse, distribution tests and tiered gates to suppress out-of-domain tumor false positives.

- **[2026][CG-Reasoner] CG-Reasoner: Centroid-Guided Positional Reasoning Segmentation for Medical Imaging with a Robust Visual-Text Consistency Metric** · CVPR 2026 · published · publication_year · Read version: CVPR2026-CG-Reasoner

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.pdf) · [Code](https://github.com/lpmm2025/CG-Reasoner)

  Maps textual locations to lesion centroids, jointly trains language/segmentation with spatial loss and introduces a three-part PRScore.

- **[2025-11-15][MediRound] MediRound: Multi-Round Entity-Level Reasoning Segmentation in Medical Images** · arXiv 2025 · preprint · first submission · Read version: 2511.12110v5

  [Paper](https://arxiv.org/abs/2511.12110) · [PDF](https://arxiv.org/pdf/2511.12110v5) · [Code](https://github.com/Edisonhimself/MediRound)

  References earlier entity masks in medical multi-turn conversations and uses quality prediction with SEG-state revision to reduce cross-turn error propagation.

- **[2025-06-12][MedSeg-R] MedSeg-R: Reasoning Segmentation in Medical Images with Multimodal Large Language Models** · arXiv 2025 · preprint · first submission · Read version: 2506.10465v1

  [Paper](https://arxiv.org/abs/2506.10465) · [PDF](https://arxiv.org/pdf/2506.10465v1)

  Connects Mistral language understanding with SAM pixel modules for implicit medical queries and constructs multi-turn MedSeg-QA from clinician-reviewed captions.

- **[2025-05-17][PRS-Med] PRS-Med: Position Reasoning Segmentation in Medical Imaging** · arXiv 2025 · preprint · first submission · Read version: 2505.11872v4

  [Paper](https://arxiv.org/abs/2505.11872) · [PDF](https://arxiv.org/pdf/2505.11872v4)

  Converts GT-mask geometry to spatial QA and jointly trains location explanations with a lightweight medical mask decoder.

- **[2025-04-15][MediSee] MediSee: Reasoning-based Pixel-level Perception in Medical Images** · arXiv 2025 · preprint · first submission · Read version: 2504.11008v2

  [Paper](https://arxiv.org/abs/2504.11008) · [PDF](https://arxiv.org/pdf/2504.11008v2) · [Code](https://github.com/Edisonhimself/MediSee)

  Uses separate segmentation/detection routers to softly fuse two candidate tokens, jointly producing explanations, boxes and medical masks.

### Active perception, change and remote sensing

- **[2026-11-24][RSReasoner] RSReasoner: Reformulating and Auditing Geospatial Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2611.32536v1

  [Paper](https://arxiv.org/abs/2611.32536) · [PDF](https://arxiv.org/pdf/2611.32536v1) · [Project](https://github.com/Ricardo-XZ/RSReasoner)

  Reconstructs remote-sensing queries along explicit/implicit category and perceptual/inferential attribute axes, diagnosing category and mixed-attribute shortcuts at fixed targets.

- **[2026-10-16][GeoReason] GeoReason: Bridging Logical Reasoning and Spatial Fidelity in Remote Sensing Segmentation** · NeurIPS 2026 (accepted) · first submission · Read version: 2610.23416v1

  [Paper](https://arxiv.org/abs/2610.23416) · [PDF](https://arxiv.org/pdf/2610.23416v1) · [Code](https://github.com/Fanc0126/GeoReason)

  Places SEG spatial anchors in the question prefix and uses localization CoT with patch-to-token supervision to reduce spatial drift after long generation.

- **[2026-07-02][PanoSeeker] Seek to Segment: Active Perception for Panoramic Referring Segmentation** · ECCV 2026 (accepted) · accepted · first submission · Read version: 2607.02497v1

  [Paper](https://arxiv.org/abs/2607.02497) · [PDF](https://arxiv.org/pdf/2607.02497v1)

  Studies active panoramic referring segmentation under restricted fields of view, using spatial-canvas memory and SFT/GRPO for search before segmentation.

- **[2026-07-01][GEAR-Seg] GEAR-Seg: A Grounded Explainable Agent for Reasoning Segmentation and Data Engine** · arXiv 2026 · preprint · first submission · Read version: 2607.00544v1

  [Paper](https://arxiv.org/abs/2607.00544) · [PDF](https://arxiv.org/pdf/2607.00544v1) · [Code](https://github.com/AgRoboticsResearch/GEAR-Seg)

  Separates SAM candidates, dense mask descriptions and text-only reasoning, and uses generated QA/masks to supervise student models.

- **[2026-06-27][CCRC] CCRC: A Change-Aware Captioning and Reasoning Chain for Image Change Captioning and Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2606.28724v1

  [Paper](https://arxiv.org/abs/2606.28724) · [PDF](https://arxiv.org/pdf/2606.28724v1) · [Project](https://github.com/user-jinhong/CCRC)

  Separates two-image change descriptions and pixel localization into semantic/segmentation chains, using a segmentability flag for nonlocalizable changes.

- **[2026-05-31][MTRS] An Open-Source Benchmark and Baseline for Multi-temporal Referring Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2606.00987v1

  [Paper](https://arxiv.org/abs/2606.00987) · [PDF](https://arxiv.org/pdf/2606.00987v1)

  Introduces language-referred change segmentation and MTRefSeg-21K, with a two-stage change-aware MTRefSeg-R1 baseline.

- **[2026-04-17][PixDLM] PixDLM: A Dual-Path Multimodal Language Model for UAV Reasoning Segmentation** · CVPR 2026 · published · first submission · Read version: 2604.15670v2

  [Paper](https://arxiv.org/abs/2604.15670) · [PDF](https://arxiv.org/pdf/2604.15670v2) · [Code](https://github.com/XIEFOX/PixDLM)

  Introduces UAV implicit-query DRSeg and hierarchically injects high-resolution structure into low-resolution semantics for pixel decoding.

- **[2026-03-19][TerraScope] TerraScope: Pixel-Grounded Visual Reasoning for Earth Observation** · CVPR 2026 · published · first submission · Read version: 2603.19039v1

  [Paper](https://arxiv.org/abs/2603.19039) · [PDF](https://arxiv.org/pdf/2603.19039v1)

  For remote-sensing spatial QA, iteratively feeds visual evidence from segmented regions back into the MLLM and combines optical/SAR semantic routing.

- **[2025-12-23][SegEarth-R2] SegEarth-R2: Towards Comprehensive Language-guided Segmentation for Remote Sensing Images** · CVPR 2026 · published · first submission · Read version: 2512.20013v1

  [Paper](https://arxiv.org/abs/2512.20013) · [PDF](https://arxiv.org/pdf/2512.20013v1) · [Code](https://github.com/earth-insights/SegEarth-R2)

  LaSeRS spans granularity, multiple targets, implicit questions and expression variation; internal-attention supervision and dynamic SEG queries improve remote-sensing mask decoding.

- **[2025-12-22][Think2Seg-RS] Bridging Semantics and Geometry: A Decoupled LVLM-SAM Framework for Reasoning Segmentation in Optical Remote Sensing** · ISPRS JPRS 2026 · published · first submission · Read version: 2512.19302v2

  [Paper](https://arxiv.org/abs/2512.19302) · [PDF](https://arxiv.org/pdf/2512.19302v2) · [Code](https://github.com/Ricardo-XZ/Think2Seg-RS)

  Trains remote-sensing geometric prompts directly with GT IoU of frozen-SAM2 output masks, examining semantic-region versus instance-boundary objectives.

### 3D, geometry and volumetric segmentation

- **[2026-11-04][DSRS] DSRS: Teaching MLLMs to Perceive, Reason, and Segment in Complex Driving Scenes** · arXiv 2026 · preprint · first submission · Read version: 2611.06160v1

  [Paper](https://arxiv.org/abs/2611.06160) · [PDF](https://arxiv.org/pdf/2611.06160v1)

  Injects monocular relative-depth geometry into an MLLM through hierarchical interactions for implicit driving-scene targets and pixel outputs.

- **[2026-06-30][MV-GEL] MV-GEL: Language-Driven Multi-View Geometric Entity Localization on Meshes** · ECCV 2026 (accepted) · accepted · first submission · Read version: 2606.31533v2

  [Paper](https://arxiv.org/abs/2606.31533) · [PDF](https://arxiv.org/pdf/2606.31533v2) · [Code](https://github.com/kbali1297/MV-GEL)

  Uses text-conditioned view ranking and an adapted 2D segmenter to ground CAD mesh faces/edges.

- **[2026-05-26][MedVol-R1] MedVol-R1: Reward-Driven Evidence Grounding for Volumetric Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.26621v1

  [Paper](https://arxiv.org/abs/2605.26621) · [PDF](https://arxiv.org/pdf/2605.26621v1) · [Code](https://github.com/AdvancingEther/MedVol-R1)

  Uses key axial slices and boxes as inspectable evidence anchors, training an LVLM to select them before fixed MedSAM2 propagates volumetric masks.

- **[2026-03-11][WalkGPT] WalkGPT: Grounded Vision-Language Conversation with Depth-Aware Segmentation for Pedestrian Navigation** · CVPR 2026 · published · first submission · Read version: 2603.10703v1

  [Paper](https://arxiv.org/abs/2603.10703) · [PDF](https://arxiv.org/pdf/2603.10703v1)

  Shares a SAM visual encoder and combines multiscale queries with calibrated SEG projection to jointly generate navigation language, region masks and textual distances.

- **[2026-03-02][HAMMER] HAMMER: Harnessing MLLM via Cross-Modal Integration for Intention-Driven 3D Affordance Grounding** · CVPR 2026 · published · first submission · Read version: 2603.02329v1

  [Paper](https://arxiv.org/abs/2603.02329) · [PDF](https://arxiv.org/pdf/2603.02329v1)

  Uses an MLLM to interpret interaction-reference images and maps hierarchical semantics to 3D point-cloud affordance regions.

- **[2026][CoSMo3D] CoSMo3D: Open-World Promptable 3D Semantic Segmentation through LLM-Guided Canonical Spatial Modeling** · CVPR 2026 · published · publication_year · Read version: CVPR2026-CoSMo3D

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.pdf) · [Code](https://github.com/JinLi998/CoSMo3D)

  Uses LLM-assisted cross-category canonical-data alignment and shared geometric/language part representations to improve arbitrary-pose 3D part segmentation.

- **[2026][GeoCGA] Geometry-Aware Cross-Modal Graph Alignment for Referring Segmentation in 3D Gaussian Splatting** · CVPR 2026 · published · publication_year · Read version: CVPR2026-GeoCGA

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.pdf)

  Parses spatial entity relations with an LLM, matches semantic and 3D-Gaussian object graphs and imposes cross-view geometric consistency.

- **[2026][ST4R-Splat] ST4R-Splat: Spatio-Temporal Referring Segmentation in 4D Gaussian Splatting** · CVPR 2026 · published · publication_year · Read version: CVPR2026-ST4R-Splat

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.pdf)

  Separates 4D instance identity from temporal state, using MLLM spatial/state descriptions to learn cross-time Gaussian referring fields.

- **[2025-10-18][REALM] REALM: An MLLM-Agent Framework for Open World 3D Reasoning Segmentation and Editing on Gaussian Splatting** · CVPR 2026 · published · first submission · Read version: 2510.16410v3

  [Paper](https://arxiv.org/abs/2510.16410) · [PDF](https://arxiv.org/pdf/2510.16410v3)

  Selects targets by multiview voting over a 3D Gaussian instance field, then refines 3D selection with local-view pseudo masks to connect implicit language and 3D editing.

- **[2025-06-29][R2S] Enhancing Spatial Reasoning in Multimodal Large Language Models through Reasoning-based Segmentation** · arXiv 2025 · preprint · first submission · Read version: 2506.23120v1

  [Paper](https://arxiv.org/abs/2506.23120) · [PDF](https://arxiv.org/pdf/2506.23120v1)

  Segments question-relevant objects first, then rereads point clouds with instance-level visual priors for complex 3D relational target localization.

- **[2025-03-23][MLLM-For3D] MLLM-For3D: Adapting Multimodal Large Language Model for 3D Reasoning Segmentation** · arXiv 2025 · preprint · first submission · Read version: 2503.18135v2

  [Paper](https://arxiv.org/abs/2503.18135) · [PDF](https://arxiv.org/pdf/2503.18135v2) · [Code](https://github.com/tmllab/2025_NeurIPS_MLLM-For3D)

  Transfers multiview pseudo masks and SEG features from frozen 2D reasoning segmentation into a trainable 3D point-cloud network.

### Multiple targets and grouped evaluation

- **[2026-12-01][Objev] Objev: A Unified Object-Centric Decision Model** · arXiv 2026 · preprint · first submission · Read version: 2612.04416v1

  [Paper](https://arxiv.org/abs/2612.04416) · [PDF](https://arxiv.org/pdf/2612.04416v1) · [Code](https://github.com/FudanCVL/Objev)

  Unifies image referring, implicit segmentation, video-track selection and association as parallel Yes/No decisions over supplied candidates.

- **[2026-11-26][GeoScope] GeoScope: What to Mask and What to Merge in Remote Sensing Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2611.35590v1

  [Paper](https://arxiv.org/abs/2611.35590) · [PDF](https://arxiv.org/pdf/2611.35590v1) · [Code](https://github.com/YeeCharm/GeoScope)

  Uses paired instructions on the same image to test changes in identity, scope, membership and grouping, jointly reading multiple mask tokens to reduce repeated grounding of similar instances.

- **[2026-08-24][DRAgent] DRAgent: Discriminative Reasoning Agent for Referring Expression Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2608.22885v1

  [Paper](https://arxiv.org/abs/2608.22885) · [PDF](https://arxiv.org/pdf/2608.22885v1)

  Uses an MLLM as a two-stage detector-candidate selector and studies filtered reasoning-chain supervision for referring segmentation.

- **[2026-08-05][EgoAfford] EgoAfford: A Dataset and Benchmark for Role-Structured Egocentric Affordance Grounding** · arXiv 2026 · preprint · first submission · Read version: 2608.04533v2

  [Paper](https://arxiv.org/abs/2608.04533) · [PDF](https://arxiv.org/pdf/2608.04533v2)

  Jointly annotates action-related objects, tools, destinations and functional regions, connecting static masks with manipulation diagnostics.

- **[2026-06-08][Rea2Seg] Reason Twice: Segmentation via Candidate Discovery and Comparative Reasoning** · arXiv 2026 · preprint · first submission · Read version: 2606.09303v1

  [Paper](https://arxiv.org/abs/2606.09303) · [PDF](https://arxiv.org/pdf/2606.09303v1)

  Expands mask candidates through attention/semantic diversity and uses a multimodal evaluator to rank estimated candidate IoU.

- **[2026-05-25][InstructSAM] InstructSAM: Segment Any Instance with Any Instructions** · arXiv 2026 · preprint · first submission · Read version: 2605.26102v2

  [Paper](https://arxiv.org/abs/2605.26102) · [PDF](https://arxiv.org/pdf/2605.26102v2) · [Code](https://github.com/DCDmllm/InstructSAM)

  Uses parallel learned queries and instance-level matching to distinguish single-target, multitarget and absent-target instruction segmentation.

- **[2026-05-19][SetCon] SetCon: Towards Open-Ended Referring Segmentation via Set-Level Concept Prediction** · NeurIPS 2026 (accepted) · first submission · Read version: 2605.20110v2

  [Paper](https://arxiv.org/abs/2605.20110) · [PDF](https://arxiv.org/pdf/2605.20110v2) · [Code](https://github.com/rookiexiong7/SetCon)

  Predicts global and finer set concepts, sharing set scope for open-target-set masks and semantic label assignment.

### Benchmarks and evaluation

- **[2026-10-07][InstanceBench] InstanceBench: Diagnosing Referential Reasoning and Target Identity in Referring Expression Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2610.09478v1

  [Paper](https://arxiv.org/abs/2610.09478) · [PDF](https://arxiv.org/pdf/2610.09478v1) · [Code](https://github.com/aierwaixi/InstanceBench)

  Builds TCES evaluation over minimal expressions, paraphrases and alternative referring logic for the same image/target, exposing identity instability beneath pixel scores.

- **[2026-03-18][WeatherReasonSeg] WeatherReasonSeg: A Benchmark for Weather-Aware Reasoning Segmentation in Visual Language Models** · arXiv 2026 · preprint · first submission · Read version: 2603.17680v1

  [Paper](https://arxiv.org/abs/2603.17680) · [PDF](https://arxiv.org/pdf/2603.17680v1)

  Uses controlled synthetic weather and real adverse weather to test implicit-query segmentation robustness across reasoning dimensions.

- **[2026][OpenEndedSeg] Benchmarking Open-ended Segmentation** · ICLR 2026 · published · publication_year · Read version: ICLR2026-986125cd

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf) · [Code](https://github.com/BCV-Uniandes/open-ended_segmentation_benchmark)

  Examines mapping free descriptions to closed-set classes, introduces lexical-alignment curves and improves OPAL region descriptions through contrastive training.

### Unified segmentation and multitask models

- **[2026-11-10][PSG] The Target Is a Predicate: Predicate-State Grounding for Semantic-Level Video Reasoning Segmentation** · EMNLP Findings 2026 · published · first submission · Read version: 2611.13785v1

  [Paper](https://arxiv.org/abs/2611.13785) · [PDF](https://arxiv.org/pdf/2611.13785v1)

  Represents video targets as time-varying query predicates, predicts active/vacant states and binds states to frames to decide mask output.

- **[2026-11-03][EVOG] Beyond Token Representations: Explicit Visual Object Grounding for Video Reasoning Segmentation** · NeurIPS 2026 (accepted) · first submission · Read version: 2611.04472v1

  [Paper](https://arxiv.org/abs/2611.04472) · [PDF](https://arxiv.org/pdf/2611.04472v1) · [Code](https://github.com/viscom-tongji/EVOG)

  Combines explicit boxes/confident point sets, multistep point revision and training-time same-target paraphrase consistency for video grounding.

### Video temporal and streaming segmentation

- **[2026-10-18][TCoVP] Think Visually Across Space and Time: Grounded Reasoning for Video Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2610.25090v1

  [Paper](https://arxiv.org/abs/2610.25090) · [PDF](https://arxiv.org/pdf/2610.25090v1)

  Supervises intermediate evidence and mask execution with explicit video-primitive chains containing entity IDs, states, times, boxes and validity intervals.

- **[2026-07-03][STAC] STAC: Selective Spatiotemporal Aggregation and Compression for Video Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2607.02922v1

  [Paper](https://arxiv.org/abs/2607.02922) · [PDF](https://arxiv.org/pdf/2607.02922v1) · [Code](https://github.com/MCG-NKU/nku-video)

  Combines spatial-bidirectional/temporal-causal Mamba enhancement with redundancy-adaptive history compression and differentiable retention thresholds.

- **[2026-06-05][VideoSEG-O3] VideoSEG-O3: A Multi-turn Reinforcement Learning Framework for Reasoning Video Object Segmentation** · ICML 2026 · published · first submission · Read version: 2606.06819v1

  [Paper](https://arxiv.org/abs/2606.06819) · [PDF](https://arxiv.org/pdf/2606.06819v1) · [Code](https://github.com/Dmmm1997/VideoSEG-O3)

  Requests temporal intervals/high-resolution keyframes over multiple turns and adds mask-confidence feedback to the SEG-position GRPO surrogate alongside pixel supervision.

- **[2026-05-14][SteerSeg] SteerSeg: Attention Steering for Reasoning Video Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.14908v1

  [Paper](https://arxiv.org/abs/2605.14908) · [PDF](https://arxiv.org/pdf/2605.14908v1)

  Learns soft prompts to align fixed-MLLM attention with targets, combining CoT attributes and dual-granularity attention for SAM2-track selection.

- **[2026-05-08][RCoT-Seg] RCoT-Seg: Reinforced Chain-of-Thought for Video Reasoning and Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2605.07334v1

  [Paper](https://arxiv.org/abs/2605.07334) · [PDF](https://arxiv.org/pdf/2605.07334v1) · [Project](https://github.com/Victor-wjw/RCoT-Seg)

  Unifies video descriptions, keyframe generation/self-checking and high-resolution grounding in one multitask MLLM, with fixed SAM2 propagation.

- **[2026-04-13][ORVOS] Online Reasoning Video Object Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2604.11411v1

  [Paper](https://arxiv.org/abs/2604.11411) · [PDF](https://arxiv.org/pdf/2604.11411v1)

  Introduces an online protocol with no future frames and event-dependent targets; framewise prompt updates and a temporal token reservoir adapt to referent shifts.

- **[2026-03-23][TrajSeg] Learning Trajectory-Aware Multimodal Large Language Models for Video Reasoning Segmentation** · arXiv 2026 · preprint · first submission · Read version: 2603.21488v1

  [Paper](https://arxiv.org/abs/2603.21488) · [PDF](https://arxiv.org/pdf/2603.21488v1) · [Code](https://github.com/haodi19/TrajSeg)

  Adds trajectory-to-text training to text-to-trajectory learning, converts trajectory tokens to framewise prompts and unifies keyframe and memory-propagation decoding.

- **[2026-03-12][SPARROW] SPARROW: Learning Spatial Precision and Temporal Referential Consistency in Pixel-Grounded Video MLLMs** · CVPR 2026 · published · first submission · Read version: 2603.12382v1

  [Paper](https://arxiv.org/abs/2603.12382) · [PDF](https://arxiv.org/pdf/2603.12382v1) · [Code](https://github.com/RISys-Lab/SPARROW)

  Improves video-language segmentation with training-time trajectory-semantic aggregation and internal box proposals, as a plug-in for several RVOS backbones.

- **[2026-03-02][SDAM] Training-Free Spatio-temporal Decoupled Reasoning Video Segmentation with Adaptive Object Memory** · AAAI 2026 · published · first submission · Read version: 2603.01545v1

  [Paper](https://arxiv.org/abs/2603.01545) · [PDF](https://arxiv.org/pdf/2603.01545v1)

  Combines motion-driven candidate sampling, joint MLLM/SAM confidence for frame selection and bidirectional Cutie object-memory propagation, without extra task fine-tuning.

- **[2026-02-04][Seg-ReSearch] Seg-ReSearch: Segmentation with Interleaved Reasoning and External Search** · ICML 2026 · published · first submission · Read version: 2602.04454v1

  [Paper](https://arxiv.org/abs/2602.04454) · [PDF](https://arxiv.org/pdf/2602.04454v1) · [Code](https://github.com/iSEE-Laboratory/Seg-ReSearch)

  Alternates reasoning with external text/image search, then selects frames for video-target localization requiring fresh knowledge.

- **[2026-02-03][Refer-Agent] Refer-Agent: A Collaborative Multi-Agent System with Reasoning and Reflection for Referring Video Object Segmentation** · CVPR 2026 · published · first submission · Read version: 2602.03595v2

  [Paper](https://arxiv.org/abs/2602.03595) · [PDF](https://arxiv.org/pdf/2602.03595v2) · [Code](https://github.com/iSEE-Laboratory/Refer-Agent)

  Refines video-object localization through coarse-to-fine frame selection, dynamic visual mosaics and two-stage existence/consistency reflection, followed by frozen-segmenter propagation.

- **[2026][VIRST] VIRST: Video-Instructed Reasoning Assistant for SpatioTemporal Segmentation** · CVPR 2026 · published · publication_year · Read version: CVPR2026-VIRST

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.pdf)

  Combines whole-video semantics and local mask propagation through two spatiotemporal feature-fusion stages and dynamic multi-anchor memory.

- **[2026][StreamingRVOS] Towards Streaming Referring Video Segmentation via Large Language Model** · CVPR 2026 · published · publication_year · Read version: CVPR2026-StreamingRVOS

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.pdf) · [Code](https://github.com/wkzhang636/StreamingRVOS)

  Passes previous SEG semantics through INFO and recalls the MLLM on demand using mask confidence/adjacent-frame consistency.

- **[2026][SPOT] SPOT: Spatiotemporal Prompt Optimization for Motion-Stabilized MLLM-Guided Video Segmentation** · CVPR 2026 · published · publication_year · Read version: CVPR2026-SPOT

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.pdf)

  Uses GT endpoints to construct a Brownian-bridge prompt-trajectory constraint, adapting an MLLM with box/point-label supervision and frozen framewise SAM.

- **[2025-11-20][VideoSeg-R1] VideoSeg-R1: Reasoning Video Object Segmentation via Reinforcement Learning** · AAAI 2026 · published · first submission · Read version: 2511.16077v1

  [Paper](https://arxiv.org/abs/2511.16077) · [PDF](https://arxiv.org/pdf/2511.16077v1) · [Project](https://github.com/euyis1019/VideoSeg-R1)

  Trains box/positive-and-negative-point prompts with difficulty-tiered length penalties, then uses hierarchical frame selection, SAM2 and XMem propagation at inference.

- **[2025-10-22][DecAF] Decomposed Attention Fusion in MLLMs for Training-Free Video Reasoning Segmentation** · ICLR 2026 · published · first submission · Read version: 2510.19592v2

  [Paper](https://arxiv.org/abs/2510.19592) · [PDF](https://arxiv.org/pdf/2510.19592v2) · [Code](https://github.com/HYUNJS/DecAF/tree/bf385b9a7fc73201dd79bd967cc0154a8888c0bc)

  Extracts point prompts from frozen MLLMs with object-minus-background attention and complementary video/frame fusion, then selects SAM2 trajectories.

- **[2025-08-15][Veason-R1] Reinforcing Video Reasoning Segmentation to Think Before It Segments** · CVPR 2026 · published · first submission · Read version: 2508.11538v1

  [Paper](https://arxiv.org/abs/2508.11538) · [PDF](https://arxiv.org/pdf/2508.11538v1) · [Code](https://github.com/SitongGong/Veason-R1)

  Jointly reinforces whole-video keyframe selection and multi-object box localization, then completes video reasoning segmentation through SAM2 propagation.

- **[2025-06-03][InterRVOS] InterRVOS: Interaction-aware Referring Video Object Segmentation** · CVPR 2026 · published · first submission · Read version: 2506.02356v3

  [Paper](https://arxiv.org/abs/2506.02356) · [PDF](https://arxiv.org/pdf/2506.02356v3)

  Predicts actor and target separately in interactions and supervises selected layer/head attention with GT masks, extending evaluation beyond the subject alone.

- **[2025-05-26][Omni-R1] Omni-R1: Reinforcement Learning for Omnimodal Reasoning via Two-System Collaboration** · arXiv 2025 · preprint · first submission · Read version: 2505.20256v1

  [Paper](https://arxiv.org/abs/2505.20256) · [PDF](https://arxiv.org/pdf/2505.20256v1) · [Code](https://github.com/aim-uofa/Omni-R1)

  A low-resolution global model selects clips and rewrites local instructions; a high-resolution system localizes targets and propagates SAM2 masks, while end-task rewards train the global policy.

- **[2025-03-27][JiT] Online Reasoning Video Segmentation with Just-in-Time Digital Twins** · arXiv 2025 · preprint · first submission · Read version: 2503.21056v1

  [Paper](https://arxiv.org/abs/2503.21056) · [PDF](https://arxiv.org/pdf/2503.21056v1)

  Selects visual experts and generates an operation graph without LLM fine-tuning, applying semantic/spatiotemporal constraints over framewise digital twins.

- **[2024-11-07][VideoGLaMM] VideoGLaMM: A Large Multimodal Model for Pixel-Level Visual Grounding in Videos** · CVPR 2025 · published · first submission · Read version: 2411.04923v1

  [Paper](https://arxiv.org/abs/2411.04923) · [PDF](https://arxiv.org/pdf/2411.04923v1)

  Pairs generated video phrases with cross-frame pixel masks and builds video grounded-conversation training data and evaluation.

### Background surveys

- **[2026][WordsToPixels-Survey] From Words to Pixels: A Comprehensive Survey on Large Language Models in Visual Segmentation** · ACL 2026 · published · publication_year · Read version: ACL2026-2155

  [Paper](https://aclanthology.org/2026.acl-long.2155/) · [PDF](https://aclanthology.org/2026.acl-long.2155.pdf) · [Project](https://github.com/wyzjack/Awesome-LLM-Visual-Segmentation)

  Reviews LLM segmentation along task goals, language/vision interfaces and information flow, discussing reasoning evaluation beyond pixel metrics.

- **[2025-05-24][RS-Survey] Reasoning Segmentation for Images and Videos: A Survey** · arXiv 2025 · preprint · first submission · Read version: 2505.18816v1

  [Paper](https://arxiv.org/abs/2505.18816) · [PDF](https://arxiv.org/pdf/2505.18816v1)

  Organizes early reasoning segmentation by image/video tasks, interfaces, supervision, temporal conditions and evaluation, distinguishing pixel quality from reasoning correctness.

## Contributing

Contributions of papers, author implementations and content corrections are welcome. See [CONTRIBUTING](CONTRIBUTING.md) for the format.
