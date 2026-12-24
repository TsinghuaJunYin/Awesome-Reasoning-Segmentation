# Paper analyses

[Paper catalogue](../README.md) · [Paper analyses](paper-notes.md) · [Methods and budgets](comparisons.md) · [Tasks and protocols](benchmarks.md) · [Timeline](timeline.md) · [Development](development.md) · [Versions and resources](resources.md)

Results follow the listed body versions. Compare language supervision, geometry labels, dedicated decoders, actual inference and evaluation denominators separately.

## Seg-RSI: Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation

2026-12-03 · first submission · arXiv 2026 · Read version: 2612.05647v1

[Paper](https://arxiv.org/abs/2612.05647) · [PDF](https://arxiv.org/pdf/2612.05647v1) · [Body](https://arxiv.org/html/2612.05647v1) · [Venue](https://arxiv.org/abs/2612.05647)

**Task and protocol:** Evolution uses ReasonSeg Train, selection uses Dev, and the frozen system is evaluated on Test. gIoU averages per-task mask IoU, while cIoU pools pixel intersections and unions; cross-benchmark means weight each benchmark equally. Base-to-Final ReasonSeg gIoU rises 60.02→63.40, a 3.38-point gain, and cIoU rises 52.05→58.98, a 6.93-point gain. Report these alongside ten rounds of Dev selection and offline tool-training budgets.

**Authors.** Xingyu Qian; Jiayang Xu; Yuelin Zhang; Songyou Li; Yufei Li; Jiacheng Cen; Dan Shen; Wenbing Huang

**Dates.** First submission: 2026-12-03 · Body updated: 2026-12-03

**Contribution.** Keeps the VLM fixed while offline execution diagnostics co-evolve the agent harness and SAM2 decoder, selecting versions by complete-system development-set gains.

**Mechanism.** An editor reads training trajectories and GT, tests boxes, points and crops, and revises instruction, observation and stopping harnesses. Agent-selected prompts with box IoU≥.7 are mixed 1:1 with GT boxes to supervise the SAM2 decoder. Five checkpoints first replay identical prompts; acceptance then requires strict improvement by the complete agent on Dev. Experience is refreshed across ten rounds.

**Models and foundations.** Agent/editor: deepseek-flash at temperature 0. SAM2 Hiera-Large has fixed image and prompt encoders.

**Training and supervision.** ReasonSeg Train alone supplies harness/tool training; Dev repeatedly selects versions and Test evaluates the frozen system. Each round uses 4096 GT prompts plus 4096 agent prompts, 1024 steps, batch 8 and AdamW 1e-5. Mask loss uses min-of-3 Dice+.5BCE; quality L1 has weight .1. Updates target the harness and supervised decoder while VLM parameters remain fixed.

**Complete budget.** Each episode permits at most 4 VLM and 3 SAM calls, with response budget 2048. Each editor round allows 20 turns and 12 investigation requests, including at most 4 training trials, over 10 rounds. Candidate search and decoder training add offline costs; complete GPU-hours/API costs are unspecified.

**Controlled results.** ReasonSeg g/c: base 60.02/52.05→final 63.40/58.98; staged 62.02/58.69. On ReasonSeg-X, harness-only 44.43/35.63 and tool-only 43.83/33.26 both trail base 45.05/36.00; the complete system gives 46.17/37.39. A round-10 tool candidate with Dev −2.66 points is rejected. Table 1 gives equal-weight gains over Base of 2.19/4.77 percentage points in gIoU/cIoU across four benchmarks. In Table 2, fixed-pool staged evolution scores 42.58/33.48 on ReasonSeg-X, versus 45.05/36.00 for Base and 46.17/37.39 for full recursive evolution.

**Protocol and denominators.** Complete-Dev fitness J averages per-task mask IoU and accepts strict gIoU improvement; repeated-selection adaptation and statistical intervals are separate considerations. Fixed boxes, signed points and image views are replayed to rank checkpoints by gIoU, with cIoU breaking ties. Replay retains valid candidates; final complete-agent comparison covers all Dev tasks. Nominal 4096 GT plus 4096 agent prompts count training presentations; an empty qualified-agent pool is filled from GT for both sources. Report BTCV 2D g/cIoU separately from MedVol volumetric Dice.

**Output interface.** Offline harness revision plus agent-conditioned SAM2 fine-tuning produces budget-constrained interactive segmentation.

**Comparative setting.** Harness/tool adaptation and policy-parameter RL update different objects. Match editor work, Dev queries and inference budgets when comparing their gains.

**Implementation scope.** Account separately for offline harness/tool adaptation and fixed-VLM inference, and distinguish repeated Dev selection from frozen Test evaluation.

**Conditions and limitations.** Training diagnostics access GT and version selection accesses Dev; the fixed VLM operates within a supervised adaptation system. Test inference has no GT intervention. Replacing the tool changes subsequent actions, so a fixed harness still allows coupled geometric and behavioral effects.

**Tasks and benchmarks.** ReasonSeg; ReasonSeg-X, SGDR and LensBench; five medical OOD sets: BUSI/ISIC/Kvasir/CXRMask/BTCV.

**Relevant sections.** 2612.05647v1: §3, Equations 1–10; §4, Tables 1–3; built-in Appendices A/C/D.

## FFSeg: FFSeg: Freeze-and-Fuse for Remote Sensing Reasoning Segmentation

2026-12-02 · first submission · arXiv 2026 · Read version: 2612.03399v1

[Paper](https://arxiv.org/abs/2612.03399) · [PDF](https://arxiv.org/pdf/2612.03399v1) · [Project](https://github.com/zhangyifan25/FFSeg) · [Body](https://arxiv.org/pdf/2612.03399v1) · [Venue](https://arxiv.org/abs/2612.03399)

**Task and protocol:** DualLook constructs its local view from the initial-mask box with padding ratio 0.25 and minimum side 224 pixels, then resizes it to 840×840. An empty initial mask uses a centered square of side H/2. Two revisits produce additional geometric prompts, SAM2-Large produces branch masks, and SoftFuse uses threshold 0.5. Record each host-specific EarthReason-trained fusion head separately from transfer evaluation on RRSIS-D, RISBench and RefSegRS.

**Authors.** Yifan Zhang; Haoying Zeng; Zhiguo Jiang; Gemine Vivone; Haopeng Zhang

**Dates.** First submission: 2026-12-02 · Body updated: 2026-12-02

**Contribution.** Combines fixed prompted VLMs and SAM with two supervised fusion networks and global/local revisiting for remote-sensing reasoning segmentation.

**Mechanism.** ScaleFuse receives RGB and four SAM2-Small mask types; a question-FiLM UNet predicts confidence maps. DualLook makes one VLM call on the mask-overlaid whole image and one on a zoom, sending additional prompts to SAM2-Large. SoftFuse combines RGB, initial masks/confidence and both branches. Fusion heads are trained separately for each host.

**Models and foundations.** Fixed hosts such as Think2Seg-RS; SAM2-Small plus SAM2-Large; UNet widths 32/48.

**Training and supervision.** GT-mask BCE+Dice trains ScaleFuse for 12 epochs. Its fixed, cached outputs then train SoftFuse for 16 epochs. The fixed foundation models are combined with learned, pixel-supervised fusion heads.

**Complete budget.** One default DualLook adds two VLM revisits plus SAM-Large. In Table 5, the Think host changes 8.34→8.56B parameters, 26.6→70.5 TFLOPs and 5.3→6.2 seconds. Parameter increments and FLOP increments measure different costs.

**Controlled results.** EarthReason Think-host Test g/c changes 73.36/75.60→75.68/77.65; ScaleFuse-only gives 74.61/76.18. The VisionReasoner host changes RRSIS gIoU 48.02→50.12. Across revisit k=1…6, variation is about 0.06g/0.12c, indicating rapid saturation with additional calls. In Table 1, methods without a dagger train only on EarthReason; the dagger marks multi-dataset training. In Table 2 zero-shot evaluation, adding FFSeg to VisionReasoner changes RRSIS-D gIoU/cIoU/P@0.5 from 48.02/52.19/51.04 to 50.12/55.49/53.37 and RefSegRS from 11.09/11.57/4.62 to 13.02/12.88/6.76. On EarthReason test, Table 5 reports Think2Seg-RS-7B at 26.6→70.5 T FLOPs and 5.3→6.2 s mean latency per image with FFSeg; VisionReasoner-7B changes from 26.9→70.8 T and 5.4→6.1 s.

**Protocol and denominators.** Keep host-specific trained heads and three out-of-domain datasets separate. Table 3 VQA compares against original Qwen, a different control from the unchanged segmentation host. A complete matched-two-call and SAM-Large-only control is absent from the recorded comparisons.

**Output interface.** Geometric prompts produce multiscale SAM masks, followed by dual-view revisiting and learned mask fusion.

**Comparative setting.** DGSeg uses dual-SAM3 gating and IBIS uses successive clicks. Separate extra visual evidence, tool capacity and fusion learning in these comparisons.

**Conditions and limitations.** The complete system adds segmenter capacity, two revisits and supervised fusion jointly. Report GT fusion labels, crop settings, failure fallback and complete latency together. Zero-shot RefSegRS gIoU remains 13.02.

**Tasks and benchmarks.** EarthReason; RefSegRS/RRSIS/RIS remote-sensing referring zero-shot evaluation; VQA as a separate auxiliary task.

**Relevant sections.** 2612.03399v1: §3.1–3.4, Equations 1–13; §4, Tables 1–5 and Figure 6; main paper PDF only.

## SPIRE: SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation

2026-12-01 · first submission · arXiv 2026 · Read version: 2612.01507v1

[Paper](https://arxiv.org/abs/2612.01507) · [PDF](https://arxiv.org/pdf/2612.01507v1) · [Body](https://arxiv.org/html/2612.01507v1) · [Venue](https://arxiv.org/abs/2612.01507)

**Task and protocol:** PosMed has 34,083 combined training/validation samples and 4,647 test samples across six modalities. mDice/mIoU measure mask overlap, ACC uses Qwen3.8-Flash to judge positional answers, and PRScore combines text semantics, reference positions and mask centroids. Hold the reimplemented Text2Centroid fixed for comparisons. Table 6 gives Full versus no-feedback mDice 0.924/0.922 and ACC 0.704/0.527; interpret pixel changes and positional-answer changes separately. Appendix A reports its validation-set weight sweep separately.

**Authors.** Xinting Zhang; Jiayuan Xie; Yangyang Xu; Jun Yu

**Dates.** First submission: 2026-12-01 · Body updated: 2026-12-01

**Contribution.** Uses multigranular spatial latent states, paired attention biases and reciprocal vision-language feedback to generate medical masks and location explanations jointly.

**Mechanism.** Three appended latent states receive GT-mask supervision at 32/128/512 granularity. FiLM generates spatial probability maps paired with semantic conditions; log-mask bias enters the diffusion U-Net's corresponding condition attention layer by layer. Downsampled features become 64 feedback tokens for the MLLM and return to U-Net middle layers. One forward pass at t=1 predicts mask latents from image latents.

**Models and foundations.** LLaVA-Med v1.5 with CLIP 336²; Stable Diffusion 2.1-base U-Net/VAE at 512². The default mask backend uses this generative architecture.

**Training and supervision.** PosMed has 34,083 train/validation and 4,647 Test examples. Objectives combine multiscale GT BCE/Dice, location-answer CE and mask-latent MSE. CLIP/projection/VAE are fixed; MLLM LoRA, U-Net and added modules train for 20 epochs, batch 16, on 2×H100.

**Complete budget.** One U-Net prediction also requires three latent-state steps, MLLM processing of 64 feedback tokens and autoregressive location answers. Complete-system latency includes these stages in addition to the single diffusion prediction.

**Controlled results.** Table 6 full mDice/mIoU/PRScore/ACC: .924/.884/.924/.704; without feedback: .922/.881/.895/.527; shuffled feedback: .923/.883/.913/.595. In Table 1, polyp Dice is .824 for BiomedParse versus .802 here; breast-answer ACC is .655 for LISA7B versus .566 here. Table 2 groups paired per-sample Dice scores separately for each baseline: low if either is ≤0.5, high if both exceed 0.9, and middle otherwise. Contributions weight within-group gains by sample share. Against GD+SAM2D, the low group is 7.88% of samples and contributes 3.42 of the 4.48 percentage-point overall gain.

**Protocol and denominators.** PRScore uses the authors' reimplementation of Text2Centroid; it measures a proxy distinct from reasoning causality. ACC uses an LLM judge. Most baselines are retrained for matched steps; PRS-Med uses one official checkpoint and is excluded from three-seed variance analysis.

**Output interface.** Paired multigranular latent maps/semantics drive reciprocal U-Net–MLLM exchange, producing masks and location answers.

**Comparative setting.** FlowSeg updates conditions within its decoder. SPIRE feeds intermediate visual features back to the MLLM. Evaluate mask/text agreement and their joint correctness separately.

**Conditions and limitations.** Shuffling spatial feedback changes Dice slightly while substantially lowering ACC, supporting location correspondence within this task. SAM-backend controls use TinySAM plus a convolutional decoder. Pathology-reasoning fidelity and comparisons across the whole SAM family require their own evidence.

**Tasks and benchmarks.** Six PosMed modalities; a built-in appendix adds 1,836 CT/MRI Test examples across five organs. Patient-level cross-center clinical outcomes define a separate evaluation.

**Relevant sections.** 2612.01507v1: §3, Equations 1–20; §4, Tables 1–6; built-in Appendices B/D/F7–8/G/I.

## Objev: Objev: A Unified Object-Centric Decision Model

2026-12-01 · first submission · arXiv 2026 · Read version: 2612.04416v1

[Paper](https://arxiv.org/abs/2612.04416) · [PDF](https://arxiv.org/pdf/2612.04416v1) · [Code](https://github.com/FudanCVL/Objev) · [Body](https://arxiv.org/html/2612.04416v1) · [Venue](https://arxiv.org/abs/2612.04416)

**Task and protocol:** The ReasonSeg comparison uses 239 training images with 1,326 expressions, 200 validation images and 779 test images; selectors share SAM2 candidates. Objev-4B reaches test gIoU 62.6 with fixed threshold 0.5 and 62.7 with protocol-aware readout. The greedy candidate union is listed separately as a ground-truth-assisted reference. Objev-Bench test has 3,453 groups and 12,321 questions: Exact is per-question accuracy, while Group requires every question in a group to be correct. Interpret both units after splitting by source media.

**Implementation scope:** The selected implementation pools visual tokens with candidate-box coverage weights, then adds a linear projection and a 5-dimensional geometry MLP. Each candidate receives a yes/no decision read from the yes probability of a two-class softmax. Visual candidates are selected independently at probability≥0.5; text options use argmax. Exact-set accuracy requires the full answer set per question, and group accuracy requires every question in a group to be correct. Training averages candidate cross-entropy within each question before accumulating gradients across questions. LoRA uses rank 64, alpha 128 and dropout 0; video defaults to 8 sampled frames. Fix candidate pools, thresholds, question grouping and backbone versions in comparisons.

**Authors.** Kaining Ying; Henghui Ding

**Dates.** First submission: 2026-12-01 · Body updated: 2026-12-01

**Contribution.** Unifies image referring, implicit segmentation, video-track selection and association as parallel Yes/No decisions over supplied candidates.

**Mechanism.** Weighted pooling of visual tokens inside each candidate box combines with textual box coordinates into a hybrid representation. One prefill reads Yes/No at assistant prefixes without output generation. Let p_i be the Yes probability and S_0.5={i:p_i≥0.5}. Exactly one target uses argmax; at least one uses S_0.5 plus argmax. For possibly absent targets, return empty if max p_i is below τ, otherwise S_0.5. τ is selected per model on gRefCOCO validation, with 0.7 for 4B. The output mask unions the selected candidates.

**Models and foundations.** Qwen3.5-.8B/4B/9B, rank-64 LoRA, an object adapter and a new 256-code readout; fixed image encoder; external SAM2.1/CoDETR candidates.

**Training and supervision.** Uses 428,781 questions in 335,651 groups: 13,400 multitask updates limited to 24 candidates plus 2,000 full-list updates, effective batch 32 over 8 GPUs. Some training uses annotated candidates; missing predicted targets can trigger annotated-source substitution or sample removal. Inference uses predicted candidates.

**Complete budget.** Candidate questions add 121–142 tokens per candidate. H100 median 114.8 ms under matched CoDETR queries covers the decision stage. A separate UPN+SAM2 RefCOCO-val example reports complete 216 ms and 91.8 box accuracy; its task differs from ReasonSeg scoring.

**Controlled results.** 4B gives ReasonSeg Test 62.7g and ObjevBench Test 64.6 exact/40.1 group. A matched-recipe RAS-style selector nearly ties on gRefCOCO; comparisons with published RAS also change training/backbone. Counterfactual absence training changes TestA Nacc +8.1 and Tacc −1.0.

**Protocol and denominators.** The authors' gRefCOCO export has 14229 examples without single targets; RAS has 16870 including 3999 single-target cases. Keep these cohorts separate. Candidate oracle, predicted masks, box accuracy and mask gIoU are distinct outcomes. Group combines accuracy and consistency.

**Output interface.** External mask/track candidates become hybrid instance tokens plus coordinates for parallel decisions.

**Comparative setting.** For RAS/NOVO selection and FCLM direct decoding, first match candidate recall, selection/rejection rules and data provenance, then interpret mask-IoU gains.

**Conditions and limitations.** Two masks sharing one box receive the same representation; MeViS contains 104 colliding candidate pairs. Candidate recall bounds final capability. Generative readout raises Test exact by 3.5 versus single prefill with additional latency; 9B text boxes exceed hybrid by .4. In new-media Test, 8/13 question types are already seen; new-reasoning-type transfer remains a separate condition.

**Tasks and benchmarks.** gRefCOCO RAS export, ReasonSeg, RefCOCO, MeViS, RefDAVIS, D3, MaskGroups and DanceTrack; ObjevBench Test has 3453 groups, 12321 questions and 8 types.

**Relevant sections.** 2612.04416v1: §3–6, Tables 1–4; built-in §7/9, Tables 8–9, protocol controls and limitations.

## GeoScope: GeoScope: What to Mask and What to Merge in Remote Sensing Reasoning Segmentation

2026-11-26 · first submission · arXiv 2026 · Read version: 2611.35590v1

[Paper](https://arxiv.org/abs/2611.35590) · [PDF](https://arxiv.org/pdf/2611.35590v1) · [Code](https://github.com/YeeCharm/GeoScope) · [Body](https://arxiv.org/html/2611.35590v1) · [Venue](https://arxiv.org/abs/2611.35590)

**Task and protocol:** GeoScope-Bench development contains 701 instruction pairs, 1,392 distinct instructions and 345 images; test contains 150 pairs, 300 instructions and 59 images. Pair Success requires both independently processed requests on the same image to pass mask IoU≥0.5, group-count and target-binding checks, plus the transformation-specific relation. Group IoU uses one-to-one Hungarian matching, and Union IoU measures combined foreground. Report identity, extent, membership and partition changes at these three levels.

**Authors.** Yichang Luo; Shixiong Liu; Kan Wei; Yan Zhao; Boxiang Yang; Lei Wang

**Dates.** First submission: 2026-11-26 · Body updated: 2026-11-26

**Contribution.** Uses paired instructions on the same image to test changes in identity, scope, membership and grouping, jointly reading multiple mask tokens to reduce repeated grounding of similar instances.

**Mechanism.** An independently trained planner generates indexed target descriptions and output groups. A renderer places all target spans and the full original query in one causal sequence, sharing preceding-target context across mask-token states and decoding by dot product with pre-merge visual features. Masks are unioned per group. Independent-readout controls use the same target spans with recomputation per target.

**Models and foundations.** Qwen3.5-4B with a native pre-merge mask decoder and fixed visual encoder.

**Training and supervision.** Text CE trains the planner; LoRA, native-mask BCE/Dice and token CE train the renderer. LoRA r64/α128, effective batch 64 and peak language/decoder learning rates 2e-4/2e-5. GeoScope-Bench and public datasets use their corresponding training sets; zero-shot results remain separate.

**Complete budget.** On one RTX PRO6000 Blackwell, 4-target independent/joint readout takes 432.6/109.1 ms and peaks at 9.534/9.549 GiB. Timing covers preprocessing through rendered logits, excluding planning/grouping. The independent control uses neither caching nor batching, which defines the measured comparison.

**Controlled results.** Test Group g/c is 61.85/60.46 and Pair Success 49.33. Matched-backbone/data planning without joint readout gives Group g 57.26 versus 61.85 full; Membership Pair changes 6.25→40.63. GT plans on Dev change Pair 49.36→54.07; Test 49.33 is a separate cohort.

**Protocol and denominators.** Identical unions can hide group-count or binding errors. Group uses Hungarian matching and unmatched penalties; Pair requires both requests to pass IoU≥.5, count/binding and relation rules. Paired requests run independently. GT-group controls apply only when counts match.

**Output interface.** Target/group planning leads to joint mask-token readout, target masks and grouped unions.

**Comparative setting.** Compare FIRM's cross-target mask-query attention isolation, SegEarth-R2's multiple SEG tokens and GEAR's candidate-ID unions through separate identity-deduplication and grouping tests.

**Conditions and limitations.** Joint readout has the same first-target/single-target input as independent reading; its main speed/deduplication effects concern multiple targets. Timing excludes the planner and the control recomputes inputs. A small EarthReason training-image byte overlap is accompanied by appendix deduplicated scores. Pair/Group and LaSeRS output-order pairing use different rules. Table 3 does not show a gain on every zero-shot dataset: RefSegRS g/cIoU is 16.39/15.30 for GeoScope versus 18.17/20.03 for VisionReasoner-7B. The 46.88 average weights the six g/c scores across three datasets equally.

**Tasks and benchmarks.** GeoScope-Bench: 404 images, 851 pairs and 1692 distinct instructions; EarthReason; LaSeRS; RRSIS-D/RISBench/RefSegRS zero-shot.

**Relevant sections.** 2611.35590v1: §3–5, Tables 1/4–6; built-in Appendix C Table S2 and Appendices E/F.

## RSReasoner: RSReasoner: Reformulating and Auditing Geospatial Reasoning Segmentation

2026-11-24 · first submission · arXiv 2026 · Read version: 2611.32536v1

[Paper](https://arxiv.org/abs/2611.32536) · [PDF](https://arxiv.org/pdf/2611.32536v1) · [Project](https://github.com/Ricardo-XZ/RSReasoner) · [Body](https://arxiv.org/html/2611.32536v1) · [Venue](https://arxiv.org/abs/2611.32536)

**Task and protocol:** RSReasoner pairs 106,610 targets with 213,220 EI/II queries. The training, validation and test counts 95,150, 5,660 and 5,800 are targets. Test holds 5,800 target-associated image/mask records fixed, with 23,200 canonical queries and 52,200 diagnostic queries across four and nine conditions, totaling 13 conditions and 75,400 queries. Group splits by source image and OSM entity, report target, query and condition counts separately, and compare query properties on paired fixed targets.

**Implementation scope:** The author Project organizes 13 query conditions over 5,800 targets, totaling 75,400 queries. Training/validation entries list 95,150/5,660 targets and 190,300/11,320 query-mask pairs, with field descriptions and official data links. Use the project for dataset and protocol navigation.

**Authors.** Xu Zhang; Xinpeng Zhang; Yunrui Zou; Hongliang Chen; Xiaotian Jiang; Yang Zheng; Kaitai Guo; Jimin Liang

**Dates.** First submission: 2026-11-24 · Body updated: 2026-11-24

**Contribution.** Reconstructs remote-sensing queries along explicit/implicit category and perceptual/inferential attribute axes, diagnosing category and mixed-attribute shortcuts at fixed targets.

**Mechanism.** OSM geometry supplies SAM2 prompt priors. Separate geometric/semantic filtering and manual review generate paired EI/II queries. Each of 5,800 same-image, same-mask targets receives EP/IP/EI/II queries; category-only, noun substitutions and template-matched mixed attributes create 13 conditions.

**Models and foundations.** Dataset/protocol work with nine zero-shot configurations and continued training of five representative LISA/PixelLM/LISAt/GeoPixel/SegEarth models.

**Training and supervision.** 106,610 targets yield 213,220 EI-II queries, split into 95,150 Train, 5,660 Val and 5,800 Test targets, keeping source-image/OSM entities within one split. Manual checks retain 106,610 of 147,472 candidates; 5,000 geometric-calibration and 5,000 quality/semantic annotations add supervision. Evaluator SFT in Table 8 uses LoRA r64/α128, 4 epochs, batch 16 and lr 1e-4; downstream segmenters have their own recipes.

**Complete budget.** Construction uses multistage generation/filtering models including 27B/122B and manual work. Continued-training gains include 95,150 training targets and are separated from zero-shot configurations.

**Controlled results.** Nine-model mean EP/IP/EI/II gIoU is 57.04/50.79/47.66/41.90. Think2Seg7B II scores 41.73 with same-class competition versus 76.25 without it. Fixed-syntax Ctrl-EI 47.6 changes to mixed-attribute 56.4/55.1, near Ctrl-EP 56.4.

**Protocol and denominators.** Control attribute type and noun granularity separately. Queries sharing an image represent repeated target conditions. Auditing 90,708 original queries gives .61% pure EI and 31.98% mixed attributes under this paper's definitions and model/manual audit.

**Output interface.** Category visibility, attribute type and same-class competition define controlled queries over the same target masks.

**Comparative setting.** Adds reasoning-demand diagnostics to GeoScope/FIRM/SegEarth protocols. Category-name omission and the need for inference require separate controls.

**Conditions and limitations.** OSM functional attributes can involve noisy external knowledge; high IoU can reflect perceptual shortcuts. Source-image/OSM grouping reduces identity leakage while geographical overlap remains a separate question. Training on the new dataset jointly changes data and learned models.

**Tasks and benchmarks.** RSReasoner-Bench has 75,400 queries: 23,200 four-type queries plus 52,200 controlled variants; 2,784 same-class-competition and 3,016 no-competition targets.

**Relevant sections.** 2611.32536v1: §3–5, Tables 1–5; built-in §7 geometric/quality construction details.

## HISD: Hint-Informed Self-Distillation for Reasoning Segmentation

2026-11-11 · first submission · arXiv 2026 · Read version: 2611.14931v1

[Paper](https://arxiv.org/abs/2611.14931) · [PDF](https://arxiv.org/pdf/2611.14931v1) · [Body](https://arxiv.org/html/2611.14931v1) · [Venue](https://arxiv.org/abs/2611.14931v1)

**Task and protocol:** HISD computes SNR/TSNR as the mean of per-example ROI-to-full-image similarity ratios. The teacher and student renormalize over the support formed by Top-K tokens plus the sampled token. Positive-advantage trajectories use weights clipped to 0.9–1.1; nonpositive advantages retain their original values. Training budgets include teacher trajectory scoring, a student signal forward without gradients and a student forward with gradients; inference uses the student.

**Authors.** Kunze Jiang; Yuchen Wang; Kang Li; Qixing Zhang

**Dates.** First submission: 2026-11-11 · Body updated: 2026-11-11

**Contribution.** An EMA teacher conditioned on annotation-derived Segment Hints rescores student trajectories, changing token-update magnitudes only for positive advantages.

**Mechanism.** Offline hints specify targets, attributes, distractors and anchor paths. The stop-gradient normalized probability ratio on the union of teacher Top16 and actual-token support is clipped to 0.9–1.1 to obtain m_t. Positive GRPO advantages are multiplied by (1−λ)+λm_t; nonpositive advantages remain unchanged. λ decays linearly from 0.5 to 0 over the first 25% of training steps.

**Models and foundations.** Qwen2.5-VL-7B-Instruct, fixed SAM2-Large and an EMA teacher from the same model family.

**Training and supervision.** Matches reproduced SegZero/DPAD with 3000 RefCOCOg examples for one epoch. Gemini2.5Pro uses images, GT boxes and 2 positive points to create offline hints. Teacher retention is 0.95 and guidance anneals during the first 25% of training.

**Complete budget.** Group size 8, batch 16 and lr 1e-6. Training includes offline-hint generation, teacher rescoring and student forwards with and without gradients. Inference uses the student without hints or a teacher.

**Controlled results.** Matched-recipe reproduced DPAD→HISD changes ReasonSeg Test gIoU/cIoU 57.45/53.94→60.45/57.49. Mean valid-think length changes 78.69→14.07 tokens; complete responses change 166.55→105.28.

**Protocol and denominators.** #Tok counts successfully parsed, closed think spans. Paired length plots retain 762/779 examples complete for all three models. Equal-budget analysis truncates existing responses and reparses them, scoring failures as 0; native length-constrained decoding is a separate experiment.

**Output interface.** Annotation hints guide EMA scoring of positive-advantage token magnitudes; inference retains spatial prompting.

**Comparative setting.** Report think spans, complete responses, teacher work and annotation budgets separately. Truncated replay and native decoding under a generation budget test different settings.

**Conditions and limitations.** Shorter think spans coexist with additional training work. An increased CLIP ROI/AOI ratio can accompany lower absolute ROI similarity. Thought fidelity, hint-field contributions and scale/domain transfer require their own evaluation.

**Tasks and benchmarks.** ReasonSeg Val/Test; RefCOCO TestA, RefCOCO+ TestA and RefCOCOg Test; ReasonSeg-Diff.

**Relevant sections.** §3.1–3.4, Equations 1–10; §4.1–4.5, Tables 1–5; Appendix A Table A1 and Appendix B Table B1.

## OVB: Open Vision Banana: A Fully Open Recipe for Generative Visual Perception

2026-11-11 · first submission · arXiv 2026 · Read version: 2611.15844v1

[Paper](https://arxiv.org/abs/2611.15844) · [PDF](https://arxiv.org/pdf/2611.15844v1) · [Code](https://github.com/OpenVisionBanana/OpenVisionBanana) · [Body](https://arxiv.org/html/2611.15844v1) · [Venue](https://arxiv.org/abs/2611.15844)

**Task and protocol:** OVB Table 5 reports ReasonSeg val gIoU: 4B ZS scores 41.2 on raw queries and 67.9 after Gemma4 rewriting; nonZS scores 51.2/74.6. Account for the external query rewriter, RGB generation and color readout as separate costs within one system. Legend ensembling fixes the generation seed, changes the legend and votes after R generation passes. Cityscapes 9B rises from 65.4 mIoU at R=1 to 73.9 at R=20, with ground-truth relabeling references 85.9/85.6.

**Implementation scope:** The selected release wrapper explicitly passes the Gemma4-31B rewrite cache; the direct evaluator and shell entry default to Qwen3-VL-32B-Thinking. Fix the entry point and rewriter in comparisons. RGB decoding assigns foreground when its squared distance to the foreground color is strictly below its distance to black, with ties assigned to background; size alignment uses nearest-neighbor interpolation. Evaluation ignores GT255, averages per-sample IoU for gIoU with empty union scored as 1, and pools foreground intersections/unions for cIoU. Defaults use the first expression per ReasonSeg image and every RefCOCOg sentence, 28 generation steps and guidance 3.5, with per-sample color and generation seeds. Rewrite-cache checks report problematic entries while entries containing a target still supply the prompt; fix cache versions and question coverage when comparing results.

**Authors.** Arpit Jadon; Valentinos Pariza; Jona Ruthardt; Ryousuke Yamada; A. Sophia Koepke; Andrei Bursuc; Yuki M. Asano

**Dates.** First submission: 2026-11-11 · Body updated: 2026-11-11

**Contribution.** Uses a public image generator to render perception outputs as RGB, reads masks through deterministic colors and ensembles reordered legends to improve binding.

**Mechanism.** Rectified flow trains the full FLUX2-Klein4B/9B transformer with fixed VAE/text encoders. Class-color mappings are random, background is black, and instance outputs use 32 spatially ordered colors. Gemma4-31B rewrites ReasonSeg queries into explicit references. Legend ensembles retain the seed, vary legends and majority-vote multiple generations.

**Models and foundations.** FLUX.2-Klein-Base4B/9B plus deterministic mask readout; ReasonSeg adds Gemma4-31B and instance tasks add a Qwen3VL presence gate.

**Training and supervision.** Public mixed ZS/nonZS pools contain 2.1M/3.8M pairs, combining perception with generation/editing replay. Uses 100k steps, batch 192, about 19 resampled epochs and 512-base resolution. NonZS 4B uses 16 GH200 for 73 hours; 9B uses 32 GH200 for 79 hours. Each sampling epoch draws 1M rows with replacement, seed 42. The 100k×192 schedule yields about 19.2M draws, not 19 passes over the 3.8M pool. For masked geometry, transform the validity mask with the image and area-resize to the latent grid; positions with ≥50% coverage contribute. Normalize by valid area per sample, exclude samples with no valid positions, and apply no erosion in the final models.

**Complete budget.** Evaluation uses 28 generation steps and guidance 3.5. An R-member ensemble needs R generation passes, with ReasonSeg rewriting costs additional. Cityscapes R=1→20 changes the generation budget.

**Controlled results.** 4B ZS raw 41.2g→Gemma rewriting 67.9; nonZS raw 51.2→74.6. 9B Cityscapes single-pass 65.4→20-pass 73.9; oracle relabeling 85.9→85.6. 9B nonZS ImgEdit UGE changes 4.03→3.68 and GenAI VQAScore −.027.

**Protocol and denominators.** ZS excludes target-benchmark training splits/evaluation images while retaining segmentation training elsewhere. NonZS geometry VKITTI2 uses the same scenes with different Train/Test renders. Set scoring evaluates requested classes and ignores other pixels. Main formal results default to random-draw evaluation.

**Output interface.** Image generation produces RGB masks, followed by color readout and optional external rewriting/legend ensembles.

**Comparative setting.** OVB, UFO and HiMTok replace the SEG-to-SAM projection through different output representations. Compare readout, training and explicit computation budgets.

**Conditions and limitations.** GT-based oracle relabeling is diagnostic. Legend ensembles primarily improve color binding under the recorded tests. Main ReasonSeg scores include an external reasoner alongside the 4B generator. Preserving editing is evaluated separately from retaining every generation capability.

**Tasks and benchmarks.** ReasonSeg Val gIoU; RefCOCOg UMD Val cIoU; Cityscapes/COCO-Object semantics; SA-CoGold instances; depth/normals and ImgEdit/GenAIBench.

**Relevant sections.** 2611.15844v1: §2–4, Tables 3–10; built-in Appendices B/C readout, splits and evaluation configuration.

## PSG: The Target Is a Predicate: Predicate-State Grounding for Semantic-Level Video Reasoning Segmentation

2026-11-10 · first submission · EMNLP Findings 2026 · Read version: 2611.13785v1

[Paper](https://arxiv.org/abs/2611.13785) · [PDF](https://arxiv.org/pdf/2611.13785v1) · [Body](https://arxiv.org/html/2611.13785v1) · [Venue](https://aclanthology.org/2026.findings-emnlp.938/)

**Task and protocol:** PSG outputs query-conditioned active/vacant intervals and masks, allowing the object satisfying the predicate to change over time. PS-Bench reports spatial J, F and J&F separately from interval temporal mIoU: 61.99 J&F and 57.79 temporal mIoU measure different axes. Context at 1 fps and mask supervision at 2 fps are separate settings; report interval matching, complete state-sequence recovery and pixel quality separately.

**Proceedings and version:** The Findings of EMNLP proceedings list 2026-10 and pages 19783–19797; the read v1 is dated 2026-11-10. The proceedings-page metadata form Liu Xingyun and manuscript form Xingyun Liu are retained with their respective sources.

**Authors.** Yuhuan Hong; Yiming Ren; Zhiqiang Lin; Feize Wu; Xingyun Liu; Yitong Xie; Lei Zhou; Lisheng Wu; Junjie Wang; Yujiu Yang

**Formal authors.** Yuhuan Hong; Yiming Ren; Zhiqiang Lin; Feize Wu; Liu Xingyun; Yitong Xie; Lei Zhou; Lisheng Wu; Junjie Wang; Yujiu Yang

**Dates.** First submission: 2026-11-10 · Body updated: 2026-11-10 · Formal publication year: 2026

**Contribution.** Represents video targets as time-varying query predicates, predicts active/vacant states and binds states to frames to decide mask output.

**Mechanism.** Qwen emits ACTIVE/VACANT sequences with SEG for active states. Similarity of projected states/frames drives ordered adjacent competition; a state changes after an advantage persists for w frames. Only active states invoke SAM2; dense frames inherit the nearest context state. Objectives combine CE, state-frame BCE and active-only mask BCE/Dice.

**Models and foundations.** Qwen3.5-4B plus SAM2; LoRA r8/α16 trains new tokens, projections and the SAM2 mask decoder while vision stays fixed.

**Training and supervision.** PS-Bench plus converted MeViS/Ref-YTVOS, 30 epochs on 4×H200. PS-Bench uses a 7:2:1 split over 2,077 videos/16,250 queries, with 46.6% active and 53.4% vacant states.

**Complete budget.** Context runs at 1 fps with at most 120 frames; mask supervision uses 2 fps with at most 240. The appendix reports an approximately 9× relative-runtime comparison with GLUS on matched hardware; absolute seconds are unspecified. Sampling quantizes temporal boundaries at 1 fps.

**Controlled results.** PS-Bench J&F is 61.99, versus 55.97 without the vacant threshold and 31.79 without states. False Active is 19.70% versus GLUS 31.44%; False Vacant is 12.09% versus 5.09%. Mixed-training MeViS gives 57.1; PS-only cross-domain gives 51.5.

**Protocol and denominators.** Temporal mIoU 57.79 uses greedy interval matching. Segment-count accuracy is 40.57% and exact-sequence accuracy 30.50%. Interval overlap, per-frame identity and complete-state recovery remain separate outcomes.

**Output interface.** Predicate states bind to frames; active states emit SEG/SAM2 masks and vacant states emit empty masks.

**Comparative setting.** Persistent object tracking and continued query satisfaction are distinct requirements. A visible object can become ineligible. Report vacant-state behavior alongside active-frame J&F.

**Conditions and limitations.** Lower false-active rates accompany higher false-vacant rates. Fixed 1-fps sampling and adjacent-state order can miss rapid or out-of-order transitions. Formal publication is EMNLP Findings; the Nov10 arXiv upload follows the formal October record.

**Tasks and benchmarks.** PS-Bench VT visibility transitions and TS query-valid target switches; MeViS. Spatial J&F and interval temporal mIoU have distinct units.

**Relevant sections.** 2611.13785v1: §4–5, Tables 2–5; built-in Appendices A/D/E, Tables 6–7.

## DSRS: DSRS: Teaching MLLMs to Perceive, Reason, and Segment in Complex Driving Scenes

2026-11-04 · first submission · arXiv 2026 · Read version: 2611.06160v1

[Paper](https://arxiv.org/abs/2611.06160) · [PDF](https://arxiv.org/pdf/2611.06160v1) · [Body](https://arxiv.org/html/2611.06160v1) · [Venue](https://arxiv.org/abs/2611.06160)

**Task and protocol:** The DSRS training/validation/test splits contain 832/312/417 paired samples, totaling 1,561. Appendix E-B includes ReasonSeg in the initial training list, while Table III separately labels ft as using 239 ReasonSeg training samples. Keep DSRS-specific zs and ReasonSeg data permissions separate. Table XIV is labeled as a three-run DSRS ablation, with full-depth-model gIoU 55.40±0.16; report relative-depth precomputation separately from online MLLM/mask costs.

**Authors.** Sicen Guo; Zhengfei Song; Kuanhsun Chen; Xu Huang; Ping Zhong; Wei Ye; Shaoyi Du; Rui Fan

**Dates.** First submission: 2026-11-04 · Body updated: 2026-11-04

**Contribution.** Injects monocular relative-depth geometry into an MLLM through hierarchical interactions for implicit driving-scene targets and pixel outputs.

**Mechanism.** Offline DepthAnythingV2 relative depth enters ResNet-style GPE. Four-level DHFI uses depth differences/relative positions to generate candidate offsets, then selects offsets for deformable cross-attention. Separate RGB/geometry projections feed the LLM; multiple MASK hidden states query image embeddings and reconstruct masks through dot products/concatenation.

**Models and foundations.** LLaVA1.5-7B or InternVL2.5-8B; CLIP plus GPE; DepthAnythingV2-Large; native similarity-based mask head.

**Training and supervision.** Initial semantic/RES/VQA/ReasonSeg mixtures are retained. DSRS separately reports 832/312/417 pairs and zs/ft conditions. A800 training uses 120k iterations, batch 2/accumulation 16, AdamW 2e-4, LoRA and BF16. Depth precomputation lies outside the online main table.

**Complete budget.** LLaVA/InternVL online measurements are 2.07/3.81 seconds, 17.31/36.06 TFLOPs and 28.43/34.68 GB on one A800 at batch 1. Separate 518² depth inference takes .12 seconds on RTX3090; the different hardware defines a separate measurement.

**Controlled results.** InternVL DSRS Test zs g/c 54.9/53.1→ft 71.2/79.7. Matched LLaVAv1 ft: LISA 56.8/55.1 and DSRS 61.0/65.0. Full-depth g is 55.4±.16 versus RGB 53.0±.18; normalized-depth noise σ=.5 lowers it to 48.8 and σ=.8 to 40.2.

**Protocol and denominators.** zs refers to excluding DSRS task data; the initial training list already includes ReasonSeg. Interpret ReasonSeg results under that initial mixture and Table III's separately reported additional 239-example ft condition. Depth is monocular relative geometry. Keep backbone comparisons and matched-backbone three-run ablations separate.

**Output interface.** RGB plus offline relative depth passes through GPE/DHFI, followed by MASK/image hidden-state similarity masks.

**Comparative setting.** JiT depth-based digital twins, PixDLM high-/low-resolution fusion and Weather stress tests address different inputs. Track modality-error conditions alongside computation.

**Conditions and limitations.** Depth errors can cause negative transfer, while the extra network and offline computation add costs. Pixel overlap on risk/traffic-rule queries measures segmentation; driving safety and rule-reasoning validity have separate endpoints. Preserve zs/ft and backbone conditions.

**Tasks and benchmarks.** DSRS: 1561 RGB-depth-query-mask examples spanning spatial, risk, adverse-condition and traffic-rule tasks; RefCOCO/+/g; ReasonSeg.

**Relevant sections.** 2611.06160v1: §§III/IV, Tables I–V; built-in Appendices E/F, Tables IX–XV.

## EVOG: Beyond Token Representations: Explicit Visual Object Grounding for Video Reasoning Segmentation

2026-11-03 · first submission · NeurIPS 2026 (accepted) · Read version: 2611.04472v1

[Paper](https://arxiv.org/abs/2611.04472) · [PDF](https://arxiv.org/pdf/2611.04472v1) · [Code](https://github.com/viscom-tongji/EVOG) · [Body](https://arxiv.org/html/2611.04472v1) · [Venue](https://neurips.cc/virtual/2026/poster/155293)

**Task and protocol:** EVOG supervises multi-instance expressions using the union of target masks, a shared enclosing box and one point set. ReVOS test contains 4,719 single-instance and 880 multi-instance evaluation samples, scoring J&F 66.5 and 64.6, with overall 66.2. Label training/test point-refinement steps and backbones separately; the appendix Qwen3-VL-8B step study is distinct from the default Qwen2.5-VL results.

**Implementation scope:** In the selected release, train_refinements 4/test_refinements 2 count revisions after the initial prediction, giving 5/3 coordinate generations in the driver. Constrained generation is followed by replay of logits at numeric positions during training. Point-confidence calibration uses a linear GT inside/outside membership error; box L1/GIoU weights are 5/2 and the outer consistency weight is 0.2. Inference decodes and scores every frame with SAM2, then chooses 3 anchors by mean SAM-confidence/geometric scores. Account separately for keyframe counts and SAM calls.

**Authors.** Jun Huang; Junyang Zhang; Zijie Yue; Bingkun Wang; Yong Luo; Miaojing Shi

**Dates.** First submission: 2026-11-03 · Body updated: 2026-11-03

**Contribution.** Combines explicit boxes/confident point sets, multistep point revision and training-time same-target paraphrase consistency for video grounding.

**Mechanism.** Each frame has a box and 7 points, with GT masks calibrating point confidence. Point dialogue uses 4 training/2 Test steps and predicts the box once. Image/GT-mask-generated paraphrases receive box-IoU consistency and symmetric Gaussian KL over point sets. SAM2 confidence plus box/point geometry selects top 3 frames for SAM2 decoding and Cutie propagation.

**Models and foundations.** Qwen2.5-VL-3B/7B with LoRA r16; fixed SAM2 and Cutie.

**Training and supervision.** 4×A40, four sampled frames per training video at interval 10, lr 1e-4 and consistency λ=.2. Mixtures include ReVOS/MeViS/Ref-YTVOS and GT geometric/pixel supervision.

**Complete budget.** Table 4 full system: 212M trainable parameters, 1521 GFLOPs, 32.1 GB and 1.32 FPS. Baseline 2.48→point revision 1.89→SAM2/Cutie 1.32 FPS. QDA is training-only; multistep point revision remains an inference cost.

**Controlled results.** MeViS J&F 60.1; removing SPGR/points/boxes gives 45.5/49.5/57.4. Forced pointwise alignment gives 57.6 versus point-set distribution 60.1. ReVOS reasoning/overall is 63.3/66.2. Further box revision leaves the 60.1 result unchanged.

**Protocol and denominators.** Table 7 and its narrative differ in counting initial/revision steps R. The body default is Train 4/Test 2, corresponding to 59.9 in that table. Appendix cross-backbone reruns use separately recorded conditions, so 60.1 results retain their own protocol labels.

**Output interface.** Video query generates a box/7-point set and revisions, followed by 3-keyframe SAM2 masks and Cutie propagation.

**Comparative setting.** MedSAM/IBIS can correct after mask observations; EVOG mainly self-reviews point sets. Distinguish these feedback interfaces when comparing correction gains.

**Conditions and limitations.** GT-mask-assisted paraphrases add supervision. Points/boxes inside a target still require correct semantic-instance selection. Full speed is below VISA's 1.58 FPS. Readable coordinates and reasoning fidelity are separate properties. The official NeurIPS 2026 poster confirms the title. Its byline is recorded as displayed; the differing manuscript name remains unverified.

**Tasks and benchmarks.** Separate ReVOS referring/reasoning; MeViS, RefDAVIS, RefYTVOS and four image datasets.

**Relevant sections.** 2611.04472v1: §3, Equations 1–10; §4, Tables 1–10; built-in S1, Tables S1–S2.

## DA-CoT: Attention Maps Know When to Think: Training-Free Difficulty-Aware Chain-of-Thought for Reasoning Segmentation

2026-10-30 · first submission · arXiv 2026 · Read version: 2610.41618v1

[Paper](https://arxiv.org/abs/2610.41618) · [PDF](https://arxiv.org/pdf/2610.41618v1) · [Project](https://github.com/chanseul01/DA-CoT) · [Body](https://arxiv.org/html/2610.41618v1) · [Venue](https://arxiv.org/abs/2610.41618)

**Task and protocol:** DA-CoT triggers BiReT on missing JSON structure or coordinate fields, with at most one reasoning-path switch per sample. On ReasonSeg test, 4.6% of samples trigger it; among those triggered samples, valid-format recovery is 97.2% and correct recovery at IoU>0.5 is 22.2%. DA-CoT→BiReT raises test gIoU 64.0→64.6 and time per image 4.4→4.7 seconds. Report conditional recovery, overall segmentation quality and latency separately.

**Authors.** Chanseul Cho; Jaesung Jun; Dongheon Lee; Youngmin Ro

**Dates.** First submission: 2026-10-30 · Body updated: 2026-10-30

**Contribution.** Uses attention entropy to choose CoT or direct answering and switches strategies once when coordinate formatting fails.

**Mechanism.** Computes entropy of head-averaged SOS-to-visual attention. An unlabeled proxy selects the 3 highest-variance layers and uses the second elbow of ranked entropy as a threshold. High entropy selects CoT; low entropy selects direct answers. BiReT swaps paths once for invalid coordinate fields.

**Models and foundations.** Qwen2.5-VL-7B plus SAM2-Large, with additional backbone tests; fixed parameters.

**Training and supervision.** Proxy calibration selects layers 23–25 and threshold 6.21. Difficulty-correlation analysis uses IoU labels for 1000 training examples; deployed layer/threshold selection uses unlabeled distributions. Calibration and parameter training have distinct data requirements.

**Complete budget.** ReasonSeg Test full CoT 9.9 seconds/60.7g→DA 4.4 seconds/64.0g→BiReT 4.7 seconds/64.6g; full NonCoT 3.2 seconds/58.0g. These use the same version, 840² inputs and one deterministic run; complete GPU-timing configuration is unspecified.

**Controlled results.** The second elbow uses CoT for 35% of Test examples and gives 64.0g versus median-threshold 61.9. BiReT triggers on 4.6%; among triggered cases, 97.2% recover valid formatting while 22.2% recover IoU>.5 correctness. Improvement over matched-strategy random retry is at most 2.8%.

**Protocol and denominators.** 97.2% is format validity within triggered cases. Attention entropy correlates with CoT benefit at ρ=.60, or .57 after controlling target area; these are associations under the recorded settings.

**Output interface.** Attention entropy selects CoT/direct answering; invalid coordinates trigger one strategy swap before SAM2.

**Comparative setting.** WISE training compression, DPAD semantic rewards and Dr-Seg training exploration operate at different stages. Compare complete responses, fallback frequency and wall time alongside token counts.

**Conditions and limitations.** Entropy depends on visual-token count, target scale and backbone. Semantically wrong but validly formatted outputs retain their initial path. Calibration-transfer results apply to the tested proxy/backbone settings.

**Tasks and benchmarks.** ReasonSeg Val/Test and RefCOCO/+/g; additional LogicVista/MMVP and cross-proxy calibration.

**Relevant sections.** 2610.41618v1: §3–5, Tables 6–11; built-in A.2–5, B.4, C Tables 18–19 and D.4.

## LLMSeg: LLMSeg: Training-Free Text-Prompted Image Segmentation with B-Splines

2026-10-21 · first submission · arXiv 2026 · Read version: 2610.29409v1

[Paper](https://arxiv.org/abs/2610.29409) · [PDF](https://arxiv.org/pdf/2610.29409v1) · [Body](https://arxiv.org/html/2610.29409v1) · [Venue](https://arxiv.org/abs/2610.29409)

**Task and protocol:** LLMSeg retains the 4/2 empty-GT targets within the complete 200-val/779-test ReasonSeg splits and scores pipeline failures as zero. Matched AP retains only 48/1,449 LVIS and 62/1,304 COCO images meeting category-query coverage requirements. ADE20K evaluates union-IoU per (image,class). The stopping residual divides the XOR pixel count between consecutive masks by the instance-box-union area, with threshold 0.005 for 3 consecutive passes. Dollar costs assume 1,900 input/175 output tokens per call; reasoning-token costs are additional.

**Authors.** Abdullah Hamdi

**Dates.** First submission: 2026-10-21 · Body updated: 2026-10-21

**Contribution.** A fixed general MLLM emits rasterizable B-spline boundaries and revises them over multiple turns, using a deterministic mask backend.

**Mechanism.** Detects boxes, generates batches of outer contours/holes as degree-1/3 splines, rasterizes with even-odd rules and clips to boxes. Each round makes one focus and one spline MLLM call; commitment-style edits constrain repeated changes.

**Models and foundations.** Main experiments use fixed Gemini-3.7-Flash. Two initial calls plus at most 8 rounds give about 18 calls, with at most 200 instances and 6 focus boxes per instance. Main tables disable topology; backend studies use T12 with topology enabled.

**Training and supervision.** Adds no method-specific training. Zero-shot denotes absence of dedicated RES/ReasonSeg fine-tuning; unknown model-pretraining data retain a separate provenance boundary.

**Complete budget.** The cost appendix estimates 1900 input plus 175 output tokens per call, excluding reasoning tokens, yielding a lower-bound estimate. SAM3 local RTX timings are converted using external serverless prices, a different costing setup from directly measured same-machine expenses.

**Controlled results.** Full ReasonSeg Val g/c is 69.6/71.5 and Test 68.3/65.8. Without refinement these are 64.9/64.6 and 62.7/58.2. Cityscapes 53.3m trails matched SAM3 63.7; LVIS cgF1 is higher while mask AP 47.2 trails 62.2.

**Protocol and denominators.** Matched-subset reruns and cited full-split results form separate blocks. ADE uses oracle class unions. T12 ablation Val 74.7±1.62c/14.6 calls retains its configuration separately from main-table T8 71.5c.

**Output interface.** Textual spline coordinates feed a deterministic rasterizer. Curve capacity, detection boxes and call budgets constrain boundary precision.

**Comparative setting.** Compare GenMask's continuous-VAE readout with parameterized curves, and match InstructSAM instance recall, holes and complete call counts.

**Conditions and limitations.** Instances outside initial boxes remain unreachable. Three consecutive union changes below 0.005 define stability, a different property from correctness or monotonic quality. API costs are estimates, and medians condition on answered cases; failures/timeouts and backend differences retain separate accounting.

**Tasks and benchmarks.** Full ReasonSeg 200 Val/779 Test; random 500 examples per referring split at seed 0. Four of ten benchmarks use full splits; others include LVIS/COCO 1500 and ADE 1000 subsets.

**Relevant sections.** §2–4; built-in Appendices C.6/D, Tables 6/12. Repeated experiments and call-cost statistics have separate scopes.

## SurgReasonSeg: Complexity-Aware Surgical Video Reasoning Segmentation with Digital Twin and Context Memory

2026-10-20 · first submission · arXiv 2026 · Read version: 2610.28776v1

[Paper](https://arxiv.org/abs/2610.28776) · [PDF](https://arxiv.org/pdf/2610.28776v1) · [Body](https://arxiv.org/html/2610.28776v1) · [Venue](https://arxiv.org/abs/2610.28776)

**Task and protocol:** SurgReasonSeg constrains each query to one digital-twin candidate instance, outputs its index and retrieves the existing mask. The 10 held-out templates cover 205 of 961 test samples, with semantic/spatial/temporal J&F 0.746/0.692/0.628. The Cholec80 transfer subset contains 10 sequences and 420 queries, evaluated with the original training-case memory. Keep template, video-source and cross-procedure transfer units separate.

**Authors.** Yiqing Shen; Mathias Unberath

**Dates.** First submission: 2026-10-20 · Body updated: 2026-10-20

**Contribution.** Indexes surgical-video digital-twin candidate masks and selects targets using two reasoning-length adapters, temporal windows and case memory.

**Mechanism.** SurgSAM2 masks, DepthAnything2 depth and RASO labels/centroids/boxes form JSON; Qwen returns target indices. Simple/complex LoRAs have different length rewards. A 0.6B router uses accuracy-minus-latency RL, sees the base window, then supplies expanded windows to adapters. A 500-case training library retrieves 3 success/failure records.

**Models and foundations.** Qwen3-4B plus Qwen3-.6B router; digital twins use SurgSAM2/DepthAnything2/RASO.

**Training and supervision.** 8×RTX4090, LoRA r64/α128. Two adapters train sequentially for 3 epochs each; the router uses 2 GRPO epochs. 1,460 Train/961 Test queries derive from 18/7 video sequences. Of 47 templates, 10 are additionally held out. Memory uses training videos and is fixed at evaluation.

**Complete budget.** One RTX4090: current-frame digital twin 10.6 ms, router .8 ms and memory 3.2 ms; simple/complex paths 48.8/63.2 ms. A 69/31% route mixture averages 53.3 ms≈18.8 FPS. Training-memory construction and GPT4o quality judging add costs.

**Controlled results.** Three-task J&F is .771/.717/.654. Without memory: .753/.698/.611 at 20 FPS; without router: .726/.663/.590 at 12.5 FPS. Oracle candidate indices give .852/.841/.829. Template holdout gives .746/.692/.628; Cholec80 transfer gives .721/.665/.583.

**Protocol and denominators.** Each query is constructed for exactly one candidate; set-like wording is rewritten to one instance. Removing the router also removes length specialization. Candidate recall of 90.5–92.4% bounds the reachable targets.

**Output interface.** Video becomes digital-twin candidate JSON plus case history; a routed LLM selects mask indices.

**Comparative setting.** Like FastReasonSeg, it uses an explicit scene intermediary. Compare current-frame cost decomposition and matched candidates while accounting separately for offline libraries and generative teachers.

**Conditions and limitations.** The complex-adapter length bonus has no explicit final-correctness gate. Temporal windows cover a few frames; minute-scale questions are a separate regime. Case memory acts on available candidates. Index selection, boundary generation and cross-institution adaptation are distinct capabilities.

**Tasks and benchmarks.** EndoVis-ReasonSeg semantic/spatial/temporal; RefEndoVis17/18; Cholec80 transfer.

**Relevant sections.** 2610.28776v1: §3–4, Tables 2–5 and limitations.

## TCoVP: Think Visually Across Space and Time: Grounded Reasoning for Video Segmentation

2026-10-18 · first submission · arXiv 2026 · Read version: 2610.25090v1

[Paper](https://arxiv.org/abs/2610.25090) · [PDF](https://arxiv.org/pdf/2610.25090v1) · [Body](https://arxiv.org/html/2610.25090v1) · [Venue](https://arxiv.org/abs/2610.25090)

**Task and protocol:** TCoVP uniformly samples 16 frames across the complete video, generates a time-serialized primitive chain, and passes target boxes from the answer to SAM3 for bidirectional propagation and mask union. General VRS retains full-video output, while GroundMoRe restricts output to the predicted action interval; an empty answer yields an empty trajectory. Table 3 holds Qwen2.5-VL-3B, data and training fixed and weights each of five benchmarks once: Text-CoT 57.8→TCoVP 62.7 J&F. Results from different 4B backbones are listed separately.

**Authors.** Junwei Wen; Deshui Miao; Guangming Lu; Ming-Hsuan Yang; Xin Li; Wenjie Pei

**Dates.** First submission: 2026-10-18 · Body updated: 2026-10-18

**Contribution.** Supervises intermediate evidence and mask execution with explicit video-primitive chains containing entity IDs, states, times, boxes and validity intervals.

**Mechanism.** Serializes spatiotemporal primitives, then selects target primitives in the answer. RL combines structure, soft timestamp precision/recall, nearby-time box IoU and span tIoU. The MLLM sees all 16 frames while generating its ordered chain. SAM3 propagates temporal boxes; GroundMoRe emits masks within action spans.

**Models and foundations.** Qwen2.5-VL3B/Qwen3-VL4B/Molmo2-4B plus SAM3.

**Training and supervision.** Kimi assists annotations using GT boxes/intervals and target counts. TCoVP-SFT15k/RL13k derive from ReVOS/MeViS/LongRVOS/GroundMoRe Train. Uses 1 SFT epoch plus 2 RL epochs, group 8, Qwen LoRA r64 and full Molmo updates, with KL .04/.1.

**Complete budget.** Uses 16 uniformly sampled frames. Complete primitive-chain generation and SAM3 propagation both incur cost. Matched-training/data Text-CoT controls test representation increments; a unified-hardware complete-latency table is unspecified.

**Controlled results.** Matched Qwen3B/data/training: Text-CoT+answer-VP five-dataset macro J&F 57.8→TCoVP 62.7. GroundMoRe SFT-only 43.8→RL 53.7. 4B Molmo gives GroundMoRe 55.37 and MeViS 65.2 under its separate backbone setting.

**Protocol and denominators.** Context objects in entity chains and final targets have different roles. Motion-query propagation is span-limited, while general VRS permits multiple targets. Uniform 16-frame observation fixes the available temporal evidence.

**Output interface.** Video produces entity/time/box/interval primitives, then target selection and SAM3 propagation.

**Comparative setting.** PSG validity states add a complementary control. Identity persistence, event-valid time and empty output are separate layers; chronological text and prefix-only evidence access are distinct conditions.

**Conditions and limitations.** Parsability and GT-grounding rewards assess structure/alignment. Natural-language cross-entity causal validity needs a separate test. Span/box rewards add intermediate GT supervision. Keep SAM3 propagation comparisons separate from older SAM2 backends.

**Tasks and benchmarks.** GroundMoRe action intervals; Long-RVOS, ReasonVOS, ReVOS and MeViS; zero-/multi-target cases account for 2.5%/14.7%.

**Relevant sections.** 2610.25090v1: §3, Equations 1–14; §4, Tables 1–4; built-in A.1–2.

## GeoReason: GeoReason: Bridging Logical Reasoning and Spatial Fidelity in Remote Sensing Segmentation

2026-10-16 · first submission · NeurIPS 2026 (accepted) · Read version: 2610.23416v1

[Paper](https://arxiv.org/abs/2610.23416) · [PDF](https://arxiv.org/pdf/2610.23416v1) · [Code](https://github.com/Fanc0126/GeoReason) · [Body](https://arxiv.org/html/2610.23416v1) · [Venue](https://neurips.cc/virtual/2026/poster/152062)

**Task and protocol:** GeoReason first saves one naturally generated trajectory per EarthReason test instance, retains 0/25/50/75/100% token prefixes, appends the same answer and replays the sequence through both models. Report the resulting image attention and SEG hidden-state drift separately from free-generation latency. Auxiliary GeoChat/VRSBench retain 21.2k/34.7k samples after removing RRSIS-D val/test images and crops; record overlap control at this actual cleaning scope.

**Implementation scope:** The selected training implementation cycles prompt/answer SEG representations into 5 mask slots per image and selects SAM candidates by predicted IoU. PTA uses the GT-foreground patch mean as a stopped-gradient target. Segmentation losses sample 12,544 points, oversample candidates by 3 and select 75% high-uncertainty points, with BCE/Dice weights 2/0.5. Testing decodes all SEG queries and unions logits>0 after bilinear resizing. Evaluation scores empty-union sample IoU as 1 and pools intersections/unions for cIoU. Match slot counts, sampling and output policy to the release version.

**Authors.** Cheng Fan; Han Wu; Tingzhang Luo; Minjing Dong; Yehui Tang; Jianyuan Guo

**Dates.** First submission: 2026-10-16 · Body updated: 2026-10-16

**Contribution.** Places SEG spatial anchors in the question prefix and uses localization CoT with patch-to-token supervision to reduce spatial drift after long generation.

**Mechanism.** Question-side and answer-side SEG hidden states both prompt SAM2 and receive mask/PTA supervision. PTA cosine-aligns mean GT-foreground patch features with GLU-projected SEG states; GT boxes in CoT receive textual supervision. Test output unions every SEG candidate mask.

**Models and foundations.** Qwen3VL-4B plus SAM2, initialized from SA2VA; fixed MLLM visual encoder.

**Training and supervision.** Updates LoRA r128/α256, an MLP and the SAM2 mask decoder. Auxiliary 21.2k GeoChat/34.7k VRSBench VQA/caption data exclude RRSIS-D Val/Test images and crops. One epoch, batch 64, AdamW 4e-5 and three loss weights of 1.

**Complete budget.** 4×RTX Pro6000 for 9 hours. EarthReason Val changes 774.1→1223.6 ms and 45.1→73.3 tokens. The spatial representation adds generation and two-position decoding costs.

**Controlled results.** Matched-backbone EarthReason Test g/c 75.32/70.45→78.61/80.60. Prompt-SEG-only gives 78.02/78.87; AP+PTA 77.39/77.18. Component additions have configuration-dependent effects. RRSIS Test g 67.32 accompanies c 79.39, below GeoPixel 84.90.

**Protocol and denominators.** Keep original implicit queries separate from an oracle diagnostic using a stronger model to rewrite direct references. Unioning all SEG masks changes output policy and costs. Prefix experiments truncate and replay one previously generated GeoReason trajectory; native generation-length interventions are a separate setting.

**Output interface.** Question/answer SEG anchors plus PTA produce a union of SAM2 candidate masks.

**Comparative setting.** Compare AnchorSeg's multiple queries, SegEarth-R2 attention supervision and SELF1E pre-merge recovery under separate evidence-channel, decoding and token-position controls.

**Conditions and limitations.** Attention/hidden-drift statistics characterize representations; textual-step fidelity requires its own test. Short prefixes also change semantic content. Some headline gains use the second-best cIoU method UniGeoSeg as reference; retain full before/after values for matched-backbone comparisons. The official NeurIPS 2026 poster confirms the title and byline; the analyzed manuscript remains arXiv v1.

**Tasks and benchmarks.** EarthReason; RRSIS-D; appendix GeoSeg-Bench; auxiliary GeoChatInstruct/VRSBench.

**Relevant sections.** 2610.23416v1: §3 Equations 1–7; §4 Tables 1–5; built-in Appendices A/B Table 6.

## InstanceBench: InstanceBench: Diagnosing Referential Reasoning and Target Identity in Referring Expression Segmentation

2026-10-07 · first submission · arXiv 2026 · Read version: 2610.09478v1

[Paper](https://arxiv.org/abs/2610.09478) · [PDF](https://arxiv.org/pdf/2610.09478v1) · [Code](https://github.com/aierwaixi/InstanceBench) · [Body](https://arxiv.org/html/2610.09478v1) · [Venue](https://arxiv.org/abs/2610.09478)

**Task and protocol:** InstanceBench contains 6,194 unique images, 9,264 target-centered expression sets (TCESs) and 25,077 human-verified expressions. Train/val/test contain 3,299/895/2,000 images and 4,896/1,450/2,918 TCESs. Default All@0.7 requires both core expressions for a target to pass; dense tracks are separate. Identity assignment uses score threshold 0.10 and margin 0.05. Confidence intervals resample TCESs, preserving dependence among expressions for the same target.

**Authors.** Yuchen Li; Shaoyang Zhou; Yiran Wang; Ruiyi Deng; Haoyu Wang; Ziru Wei; Zhen Zhao; Luping Zhou

**Dates.** First submission: 2026-10-07 · Body updated: 2026-10-07

**Contribution.** Builds TCES evaluation over minimal expressions, paraphrases and alternative referring logic for the same image/target, exposing identity instability beneath pixel scores.

**Mechanism.** Human-reviewed same-target expression sets use GE4 with at least 4 same-class candidates. Normalized overlap |P∩G|/sqrt(|P||G|), score and margin thresholds map predictions to identities. Metrics then compare complete-core success, identity retention and normalized consistency NCI.

**Models and foundations.** Benchmark study with 22 variants from 18 model families and different training provenance. General-MLLM box→shared-SAM3 diagnostics and oracle-candidate diagnostics are separate from native-mask main tables.

**Training and supervision.** 6194 images, 9264 TCES and 25077 human-reviewed expressions;7 annotators perform two review rounds, replacing/adding 40.4% of expressions. Controlled LAVT/DETRIS use the same 930 training images, 1980 sets and 7461 rows, 3 epochs/batch 4 and 3 matched seeds, changing expression supervision alone.

**Complete budget.** The full model table compares heterogeneous supervision/transfer. Matched experiments isolate expression-logic supervision. Review of 300 expressions on 150 images gives κ=.89 within that sample.

**Controlled results.** SAMTok mIoU 67.14/P@.7 71.18/All@.7 59.60; X2SAM65.92/56.60. All@.9 reverses the ordering:32.42 versus 38.73. Across 988 matched triplets, retention changes 97.55→88.47, ΔNCI−.414 with CI[−.621, −.242].

**Protocol and denominators.** All requires both expressions for one target to succeed. Conditional mask IoU 97.48 applies only when both are correct. The 73.45–80.79% identity-failure denominator comprises relational-expression failures with IoU<.7. Bootstrap retains TCES dependence; expressions within a set are repeated conditions.

**Output interface.** Different linguistic paths to one target generate independent masks; identity, boundaries and joint success are scored separately.

**Comparative setting.** InstructSAM instance AP tests finding the full instance set for one instruction; InstanceBench tests returning to one identity through different logic. Union IoU supplies a different outcome.

**Conditions and limitations.** GE4 selects difficult cases. Higher-level same-image TCES dependence and small-class confidence intervals limit extrapolation. NCI adjusts marginal difficulty while full counterfactual identification remains a separate question. Short continued training supports conclusions for the tested models and budgets.

**Tasks and benchmarks.** Deduplicated RefCOCO-family/OpenImages sources. Test has 2000 images, 2918 sets and 7370 expressions:5836 core expressions, 2 per set, plus 1534 dense diagnostic expressions;5 logic families and 9 canonical categories.

**Relevant sections.** §3–5, Equation 2 and built-in E/F: training-source audit, matched triplets, TCES bootstrap and three-seed controls.

## SWiM: Revisit to Segment: Working Memory Distillation for Reasoning Segmentation

2026-09-28 · first submission · arXiv 2026 · Read version: 2609.34863v3

[Paper](https://arxiv.org/abs/2609.34863) · [PDF](https://arxiv.org/pdf/2609.34863v3) · [Body](https://arxiv.org/html/2609.34863v3) · [Venue](https://arxiv.org/abs/2609.34863)

**Task and protocol:** The read SWiM version is v3 (2026-10-03), with first submission 2026-09-28 and intermediate v2 on 2026-09-30. Distillation samples 16 responses per input and selects 8 memories by ground-truth-mask quality. Default testing produces one response from the image and query; WM and MV configurations carry additional budgets. RS/RS-R/RS-X means weight the three benchmarks equally. Warm-up→joint GRPO+OPSD changes average g/cIoU 65.7/60.6→66.5/62.0; retain the per-benchmark results alongside the mean.

**Authors.** Cilin Yan; Yilun Qiu; Wanyang Zhang; Rui Zu; Xiaolong Jiang; Jiayin Cai; Yao Hu

**Dates.** First submission: 2026-09-28 · Body updated: 2026-10-03

**Contribution.** Distills working memory from revisited attempts into a single-pass segmentation policy, combining token-level JSD and pixel-outcome GRPO.

**Mechanism.** For each query, N=16 rollouts are ranked by GT-mask IoU; topK=8 form training memory. A same-parameter fixed-scoring teacher sees memory while the student sees only the original image/query. JSD uses identical student prefixes and top 16 vocabulary entries plus a residual bin. GRPO combines 2×segmentation, format and nonrepetition rewards.

**Models and foundations.** Qwen3-VL-8B/32B with fixed SAM2.1-Hiera-Large; LoRA r64/α64.

**Training and supervision.** Warmup uses 5166 LVIS/RefCOCOg/gRefCOCO examples for 1 epoch; stage 2 uses 869 difficult examples for 2 epochs. Training uses 24×H800 and a 2048-token cap. ReasonSeg/RS-X are excluded; reproduced StAR also excludes its RS-X training data.

**Complete budget.** Default Test is greedy, at most 1024 tokens, 840², without WM or voting. WM-Test uses 8 same-query attempts without GT ranking. WM+MV combines 32 memory-conditioned and 32 ordinary responses, for 64 total responses.

**Controlled results.** 8B reproduced StAR macro g/c 64.6/58.4→WM warmup 65.7/60.6→single-pass distilled 66.5/62.0→WM 67.0/62.9→WM+MV 67.8/63.0. Joint-loss RS-X c 49.3 trails warmup 50.0 despite the higher overall mean.

**Protocol and denominators.** Training memory has privileged GT quality selection; deployed memory lacks that ranking. WM contains candidates for the same question. Separate matched-data/recipe controls from added teacher computation.

**Output interface.** GT-selected working-memory teachers drive JSD/GRPO distillation; ordinary single-pass and additional WM/MV inference have separate budgets.

**Comparative setting.** HISD privileged hints and IC-Seg diagnostic guidance use different privileged contexts, token-weighting rules and deployment budgets.

**Conditions and limitations.** One reference mask can penalize plausible boundary ambiguity. SAM can also fail after plausible localization, with example IoUs 39.8/19.1. Report 24-GPU training and 64-response evaluation separately from single-pass student gains.

**Tasks and benchmarks.** Unweighted macro gIoU/cIoU across ReasonSeg, RS-R and RS-X; additional referring and multitarget evaluation.

**Relevant sections.** 2609.34863v3: §4–5 Table 2; built-in Appendices A/C/E Table 6 and K.

## SegBanana: SegBanana: Steering Unified Multimodal Models into Medical Segmenters

2026-09-28 · first submission · arXiv 2026 · Read version: 2609.34235v1

[Paper](https://arxiv.org/abs/2609.34235) · [PDF](https://arxiv.org/pdf/2609.34235v1) · [Body](https://arxiv.org/html/2609.34235v1) · [Venue](https://arxiv.org/abs/2609.34235)

**Task and protocol:** SegBanana updates its retained best candidate according to model-critic preference; out-of-domain supports come from another dataset with corresponding targets. Table 7 averages are 1.94 iterations, 3.75 valid Nano Banana outputs and 2.32 retrievals. Valid counts successful generations; report full controller/critic and failed-call costs separately. Stop@1/2/3 are 46.0%/14.0%/40.1%; distinguish Accept-action frequencies from termination at the three-iteration cap.

**Authors.** Xiaoye Liang; Ye Yan; Mingze Yin; Shikun Feng; Mai Xu; Haiguang Liu; Lai Jiang; Yiheng Zhu

**Dates.** First submission: 2026-09-28 · Body updated: 2026-09-28

**Contribution.** Combines retrieved medical support examples, fixed image generation/editing and comparative feedback in a state-controlled mask-construction process.

**Mechanism.** Gemini-3.5 ReAct controls Generate/Edit/Accept; Nano Banana2 produces RGB label maps. DINOv3 plus MMR retrieves image-mask support. A pairwise critic selects a champion and can merge labels from candidates. Structured state retains best candidates, errors and retrieval/edit history.

**Models and foundations.** Fixed image generator and multimodal controller/critic; DINOv3 ViT-L/16 and MMR λ=.8. Task-posttraining and labeled support/pretraining are distinct information sources.

**Training and supervision.** Zero-/few-shot paths use on-demand image-mask support. Out-of-domain support comes from different datasets with related targets. Query GT is absent from rewards. Support/Test-case separation details and exact evaluated sample counts are unspecified in the recorded protocol.

**Complete budget.** At most 3 iterations and 2 candidates per Generate. Means are 1.94 iterations, 3.75 valid generations and 2.32 retrievals. Counts include successful outputs with a per-round cap of 2; complete controller/critic calls, retries, API tokens and wall time are additional costs.

**Controlled results.** Mean Dice 77.45 versus raw generation 57.69; removing retrieval gives 72.52, independent critic 72.33 and compact state 72.72. ACDC 61.68 trails BiomedParse 89.03. Without retrieval, TNBC 76.26/RAVIR 81.22 exceed full 74.75/80.93.

**Protocol and denominators.** The critic ablation merges evaluation into the controller; the state ablation supplies full history. Best candidates follow model preferences, while true Dice can change independently. Oracle candidates are diagnostic. Reaching round 3 in 40.1% of cases and actively choosing Accept measure different events.

**Output interface.** Fixed UMM RGB-mask generation/editing feeds model comparisons and retained state; labels can combine different candidates.

**Comparative setting.** OVB/GenMask native generation and VASA deterministic set editing have different interfaces. Like Rea2Seg, this system separates candidate ceilings from deployed choice.

**Conditions and limitations.** Task-training-free operation still uses support masks. Marked benchmark exposure and sample leakage are separate claims; the UMM's full pretraining exposure is unknown. Thin structures, candidate choice and complete failed/API-call costs retain separate evaluation.

**Tasks and benchmarks.** Eight datasets:TNBC/RAVIR/Drishti/ISIC/BUS-UCLM/Kvasir/ACDC/BraTS. Reports mean per-dataset mDice and out-of-domain support diagnostics; complete 3D volumes are a separate setting.

**Relevant sections.** §4–5 and built-in B.1–B.6: support provenance, state projection, RGB conventions, critic, stopping and call counting.

## LIRSeg: Skip the Talk, Re-Focus on Vision: Latent Reasoning for Reasoning Segmentation in Multimodal Large Language Models

2026-09-25 · first submission · arXiv 2026 · Read version: 2609.30783v1

[Paper](https://arxiv.org/abs/2609.30783) · [PDF](https://arxiv.org/pdf/2609.30783v1) · [Body](https://arxiv.org/pdf/2609.30783v1) · [Venue](https://arxiv.org/abs/2609.30783v1)

**Task and protocol:** After its 4 latent tokens, LIRSeg still generates a target description and box, which jointly prompt SAM3 to obtain the mask. Table 1 unstarred rows use 239 ReasonSeg training samples; starred rows use VisionReasoner-7K. With Qwen2.5-VL-7B/SAM3 fixed, the unstarred test result is 70.4/63.8 g/cIoU. The 4-versus-64.8 comparison counts reasoning tokens; record complete descriptions, boxes, SAM3 decoding and training-rollout budgets separately.

**Authors.** Tianhang Guo; Yulin He; Wei Chen; Wenjuan Zhou; Yuhang Li; Xinbiao Gan

**Dates.** First submission: 2026-09-25 · Body updated: 2026-09-25

**Contribution.** Replaces long explicit CoT with 4 learned latent tokens, using spatial alignment and RL for target inference and localization.

**Mechanism.** Latents are followed by target descriptions and boxes for SAM3. Bidirectional BCE/Dice aligns spatial similarity maps. RL uses mask, box, short-description and format rewards with extreme-advantage sampling, gradient projection and latent-diversity regularization.

**Models and foundations.** Default Qwen2.5-VL-7B plus SAM3; additional Qwen3-VL/SAM2 tests.

**Training and supervision.** ReasonSeg 239 and VisionReasoner7K are separately trained settings. Stage 1 updates only the last layer/latent embeddings for 500 steps. Stage 2 uses 5 GRPO epochs, 16 rollouts per question and 4 high/4 low-advantage selections.

**Complete budget.** 4×H100, batch 8 per GPU. Four latent placeholders are separate from descriptions, boxes and visual tokens. Per-example 0.783→0.512 seconds corresponds to about 34.6% lower latency or 1.53× throughput.

**Controlled results.** Matched Qwen2.5-VL/SAM3 ReasonSeg Test gIoU/cIoU 65.5/59.2→70.4/63.8; Val explicit reasoning tokens 64.8→4. At K=0/4/8, Val gIoU is 67.6/71.7/68.1.

**Protocol and denominators.** Unstarred main-table entries use 239 training examples; starred entries use 7K. RES Table 3 retains the paper's gIoU label. Difficulty strata use the explicit baseline's median think length 68, an internal model-derived grouping.

**Output interface.** Latent states produce descriptions/boxes for SAM3 execution.

**Comparative setting.** Match SAM version and training set. 4 latent tokens, complete responses and measured latency describe three different quantities.

**Conditions and limitations.** The system retains description/box-to-SAM3 execution. Its information-theoretic motivation assumes matched computation and Markov structure. Fixed K defines a fixed latent budget; adaptive budgets require their own mechanism.

**Tasks and benchmarks.** ReasonSeg, MUSE, MMR and RefCOCO/+/g.

**Relevant sections.** v1 PDF pages 2–7, Method/Experiments; Tables 1–7; Figures 2/4.

## SIRA: SIRA: Reasoning-Aware Surgical Instrument Segmentation via Query-Anchored Alignment

2026-09-18 · first submission · arXiv 2026 · Read version: 2609.21402v1

[Paper](https://arxiv.org/abs/2609.21402) · [PDF](https://arxiv.org/pdf/2609.21402v1) · [Code](https://github.com/linxir226/SIRA) · [Body](https://arxiv.org/html/2609.21402v1) · [Venue](https://arxiv.org/abs/2609.21402)

**Task and protocol:** SIRA uses SurgRS, approximately 16,000 surgical frames, approximately 41,000 image-text pairs and over 127,000 instance targets from SAR-RARP50 prostatectomy procedures, split 4:1 under the source protocol. Construction decomposes semantic masks by rules and then manually refines instances and image-text alignment; count frames, pairs and instances separately. The paper specifies Nq=64 QUERY tokens, with frozen image backbones and trained alignment modules/mask decoder; retain cIoU under the author-provided column label.

**Implementation scope:** The selected release requires 64 QUERY slots per response; QTrans uses 4 layers, 256 dimensions and 16 heads. QUERY embeddings provide shared cross-attention context for visual positions and SEG targets. The training entry uses CE/BCE/Dice weights 1/2/0.5 and aggregates mask losses by target count. On SurgRS, the paper reports dual-alignment gIoU/cIoU/Dice of 72.24/81.78/80.93 versus 71.93/81.62/80.59 for QVA alone; match the split and target units.

**Authors.** Zhibo Zhang; Qijie Wang; Zengqiang Yan

**Dates.** First submission: 2026-09-18 · Body updated: 2026-09-18

**Contribution.** Separates surgical-target SEG states from 64 global QUERY representations, and aligns each query with both pixel features and target prompts.

**Mechanism.** Chat-UniVi generates explanations, per-target SEG states and a fixed QUERY block. QUERY projection/QTrans cross-attends separately to SAM2 visual features and SEG prompts; QVA/TQA share semantic anchors. BCE/Dice and text CE provide supervision.

**Models and foundations.** Chat-UniVi7B with LoRA r8 and SAM2; alignment modules/mask decoder train while SAM2's visual encoder stays fixed.

**Training and supervision.** SurgRS has about 16k images, 41k text pairs and 127k instances. SAR-RARP50 semantic masks become instances through rules and manual revision. GPT5-mini uses images, GT overlays/actions before manual review. Uses the source 4:1 Train/Test protocol, 2×3090, 10 epochs with 13k iterations each, batch 2 and lr 3e-4.

**Complete budget.** Source images are 1920×1080; training/inference memory is about 24/16 GB. 64 QUERY tokens and cross-attention add cost. Complete FPS and matched-hardware wall-clock controls are unspecified.

**Controlled results.** Matched 7B VRS-HQ baseline g/c/Dice 70.79/80.60/79.61→SIRA 72.24/81.78/80.93. TQA-only gives 71.40/81.23; QVA-only 71.93/81.62.

**Protocol and denominators.** The source calls cIoU complete IoU; retain its metric column separately from box-regression CIoU. The recorded formula detail supports no new cross-study aggregation. Frame-based inputs originate from video; continuous identity is a separate evaluation.

**Output interface.** Global QUERY semantics align jointly with visual and SEG representations before SAM2 multimask decoding.

**Comparative setting.** SPIRE feedback and SurgReasonSeg candidate indices use different mechanisms. Control added parameters, annotations and procedure domain alongside the 7B language-backbone size.

**Conditions and limitations.** OT-query performance 61.61 remains below LT 86.82. Shared-context mask/explanation alignment is an architectural motivation; causal fidelity and surgical safety need independent endpoints.

**Tasks and benchmarks.** SurgRS radical-prostatectomy data with ten query types; complete temporal procedures and transfer across procedure types are separate settings.

**Relevant sections.** 2609.21402v1: §2 Equations 1–6; §3 Tables 2–3.

## AgriScope: AgriScope: Pixel-Grounded Multimodal Understanding for Agricultural Images

2026-09-17 · first submission · arXiv 2026 · Read version: 2609.20325v1

[Paper](https://arxiv.org/abs/2609.20325) · [PDF](https://arxiv.org/pdf/2609.20325v1) · [Code](https://github.com/boudiafA/AgriScope) · [Body](https://arxiv.org/html/2609.20325v1) · [Venue](https://arxiv.org/abs/2609.20325)

**Task and protocol:** AgriGround contains 503,919 images and 11,421,148 task samples across 14 task types. Train/test contain 401,234/102,685 images and 9,095,320/2,325,828 task rows, averaging 22.66 rows per image. Ten experts review a subset. Report RES J&F and the author-labeled cIoU column, semantic mIoU/Dice and negative-absence QA accuracy separately; retain the source-specific condition on cIoU aggregation.

**Authors.** Abderrahmene Boudiaf; Mohamad Alanssari; Irfan Hussain; Sajid Javed

**Dates.** First submission: 2026-09-17 · Body updated: 2026-09-17

**Contribution.** Connects biological semantics, dense spatial features and language SEG states for agricultural images, with domain-specific multitask pixel-language data.

**Mechanism.** BioCLIP2 semantic and DINOv3 dense-visual projections concatenate with Qwen2.5-0.5B. Projected SEG hidden states condition the SAM2 mask decoder; text CE and BCE/Dice train jointly. The 0.5B label describes the language model.

**Models and foundations.** Four pretrained modules:BioCLIP2, DINOv3, Qwen2.5-0.5B and SAM2. Offline CapRL/Gemini3Pro/DeepSeekV4/SAM3 teachers generate descriptions, knowledge, masks and multitask QA.

**Training and supervision.** AgriGround contains 503919 images/11421148 task examples:Train 401234 images/9.095M rows, Test 102685 images/2.326M rows. Ten experts review a subset; complete human coverage is unspecified. Stage 1 updates interfaces/decoder for 60 epochs; stage 2 includes language LoRA r16/α64 for 10 epochs, with vision fixed.

**Complete budget.** A 100 training; stages 1/2 use batch 128/64, lr 1e-4/2e-5 and 448². Reports 177 GFLOPs/6 GB/480 ms; full parameters, inference hardware and generated-length timing conditions are unspecified. The 0.5B language count and deployed whole-system memory have different scopes.

**Controlled results.** Semantic mIoU 66.1/Dice 78.4; RES J&F 67.30 and author-labeled cIoU 72.65. Removing DINOv3 gives RES 65.40c; removing SEG 63.10. Negative-presence QA 87.4 measures answers, with empty-mask rejection evaluated separately.

**Protocol and denominators.** The body first describes cumulative IoU and later class IoU; preserve the RES aggregation label separately from ReasonSeg cIoU. Task rows exceed images by 22.66×. Dataset/case near-duplicate isolation remains incompletely specified.

**Output interface.** Two visual encoders supply semantic/dense tokens to a 0.5B language SEG interface and SAM2; fixed backbones remain computational components.

**Comparative setting.** Match pseudo-label provenance, image/task units and independent external-mask evaluation for MedUP/MedPixel comparisons. Agricultural QA and segmentation retain task-specific generalization outcomes.

**Conditions and limitations.** SAM3 supplies a large fraction of pseudo-masks and expert review covers a subset. Boundary/description agreement has a different provenance from fully manual GT. General-VQA retention and reasoning causality remain independent evaluations.

**Tasks and benchmarks.** AgriGround 14 tasks. External PlantVillage-VQA/AGMMU/CDDM largely measure QA/text; cross-dataset pixel segmentation requires separate evaluation.

**Relevant sections.** §3–4, Tables 3–8: data teachers, update scope, domain-encoder ablations and complexity.

## SCoSeg: SCoSeg: What–Where Specialization with Semantic Conditioning for Reasoning Segmentation

2026-09-08 · first submission · arXiv 2026 · Read version: 2609.08867v2

[Paper](https://arxiv.org/abs/2609.08867) · [PDF](https://arxiv.org/pdf/2609.08867v2) · [Body](https://arxiv.org/pdf/2609.08867v2) · [Venue](https://arxiv.org/abs/2609.08867v2)

**Task and protocol:** SCoSeg was first submitted 2026-09-08; the read v2 is dated 2026-12-02. Appendix A gives approximately 360.03M total trainable parameters in stage 2: 318.5M interface, 17M language LoRA and 24.529M mask decoder. The author-reported 0.38% concerns the language-LoRA component. Table 3 unified/specialized prompts change val gIoU 64.3→66.0 under matched foundations and training recipes; record interface capacities separately. The RefCOCO mean requires all eight splits.

**Authors.** Linnan Zhao; Xu Liu; Lingling Li; Licheng Jiao; Fang Liu; Wenping Ma

**Dates.** First submission: 2026-09-08 · Body updated: 2026-12-02

**Contribution.** Uses semantic prompts in coarse-box prediction and ROI refinement before SAM3 jointly reads semantic/spatial prompts.

**Mechanism.** Reads label/box-span hidden states from completed responses. Semantic queries, grouped prompt banks and geometric projections drive DETR coarse boxes, semantic-conditioned ROI residual boxes and SAM3.

**Models and foundations.** Qwen3-VL-4B/2B and SAM3; same-backbone unified-prompt controls.

**Training and supervision.** Stage 1 fixes MLLM/SAM3, distills semantic prompts and supervises boxes. Stage 2 jointly updates LoRA, connectors and mask decoder; GDPO separately normalizes rewards while retaining supervised box/mask losses.

**Complete budget.** 17M LoRA is 0.38% of the MLLM; stage 2 has about 360.03M total trainable parameters and 318.5M in the interface. One RefCOCO-Val image on A 800 bf16 uses 5 warmups/20 timed repetitions:complete inference 1.5009 seconds, parallel readout 6.4 ms.

**Controlled results.** Matched-backbone/recipe unified→specialized interface changes ReasonSeg Val gIoU 64.3→66.0; Test gIoU/cIoU 59.6/58.8. GSEval versus LENS:gIoU 68.4 exceeds 67.0, while cIoU 75.2 trails 78.3.

**Protocol and denominators.** Unified/specialized interface controls have 741.7M/318.5M parameters. Interventions substitute same-class instance semantics or shift predicted boxes; effects are larger in spatially overlapping-target subsets.

**Output interface.** Separate label/box readout supports semantic-conditioned localization and joint SAM3 prompts.

**Comparative setting.** Matched-backbone controls assess the interface configuration. LENS latency tables change backbones; repeated timing of one image and complete-evaluation throughput are separate workloads.

**Conditions and limitations.** The 0.38% figure covers one update subset. ROI sampling is box-limited, and thin/small/crowded targets are harder. One query produces one selected instance hypothesis.

**Tasks and benchmarks.** RefCOCO/+/g and ReasonSeg; independently held-out GSEval; evaluation-image SHA256 exclusion.

**Relevant sections.** v2 Method/Experiments, Tables 1–5; Appendix A Tables A 2–A 4, B Table B1 and C Tables C1–C4.

## MedREAL: From Reasoning to Pixels: Grounded Medical Multimodal LLMs for VQA and Segmentation

2026-08-27 · first submission · arXiv 2026 · Read version: 2608.26856v1

[Paper](https://arxiv.org/abs/2608.26856) · [PDF](https://arxiv.org/pdf/2608.26856v1) · [Project](https://github.com/NUST-Machine-Intelligence-Laboratory/MedREAL) · [Body](https://arxiv.org/html/2608.26856v1) · [Venue](https://arxiv.org/abs/2608.26856)

**Task and protocol:** MedRAVS-13K contains 13,824 image/QA/mask samples from BUSI, COVID-QU-Ex, ISIC-2018 and Kvasir-SEG; ground-truth-assisted teacher generation is followed by manual checks on a 10% subset. Table 4 jointly reports Box Guidance, SARP and R2V: Box-only gIoU is 45.02, SARP+R2V without Box is 36.24, and the full configuration scores 68.49. Interpret gains through these combinations, retain the Box switch as an explicit comparison condition, with the paper providing limited detail on its origin and wiring, and evaluate text-matching metrics separately from pixel-segmentation metrics.

**Authors.** Haowen Gu; Gensheng Pei; Junzhu Mao; Qiong Wang; Mingwu Ren; Yazhou Yao

**Dates.** First submission: 2026-08-27 · Body updated: 2026-08-27

**Contribution.** Pools reasoning representations from QA hidden states and fuses SAM visual context to produce medical answers and evidence masks jointly.

**Mechanism.** SARP uses the SEG-position hidden state as a query for attention pooling over previous states. R2V concatenates this vector with globally pooled SAM image features and forms mask conditions through an MLP. Ablations also identify Box Guidance as a key component, with box provenance/wiring incompletely specified.

**Models and foundations.** Default Qwen3-VL-2B-Instruct plus SAM, with 4B tests; two 48 GB A 6000 GPUs and AdamW lr 2e-4. SAM variant/update scope, epochs, batches and complete runtime budgets are unspecified.

**Training and supervision.** MedRAVS-13K contains 13824 examples from BUSI/COVID-QU-Ex/ISIC/Kvasir. A 235B teacher sees GT masks when generating SEG QA; model filtering and 10% manual sampling follow. Text/pixel weights are 1; mask BCE 2/Dice.5.

**Complete budget.** Agent baseline Qwen3-VL-8B-Thinking permits 20 turns; nonagent structured models receive oracle GT-category prompts. These settings differ in supervision, backbone and prompt access. Complete inference latency is unspecified.

**Controlled results.** 2B overall 68.49g/70.47c versus LISA 55.70/56.05; GT-category-prompted MedSAM3 gives 70.99/78.28 under different access. 4B raises g to 75.96 while c decreases to 70.26. SARP+R2V without Box gives 36.24g versus full 68.49.

**Protocol and denominators.** Box-only gives 45.02g; Box+R2V without SARP 23.22, showing strong interactions. GT-category prompts and autonomous QA have different access. BLEU-4 96.26/ROUGE-L 96.69 measure dataset-specific textual matching.

**Output interface.** SEG-anchor pooling of preceding language states plus global vision conditions SAM; added Box Guidance has incompletely specified input provenance and connections.

**Comparative setting.** MedUP uses four-checkpoint factorial controls. Interpret Box/SARP/R2V interactions separately, and test joint correct answers with independently valid evidence alongside text overlap.

**Conditions and limitations.** Teacher generation and split construction can introduce bias. Independent explanation-causality and external-data tests are separate from textual matching, attention concentration and mask supervision. Box Guidance's incomplete method specification limits component attribution.

**Tasks and benchmarks.** MedRAVS four-modality QA/segmentation; source-specific Train/Val counts are provided, while patient/original-image isolation and multi-QA splitting are incompletely specified.

**Relevant sections.** §3–5, Tables 1–5: approximately parameter-matched SARP/R2V/Box substitutions and 2B/4B aggregate metrics.

## DRAgent: DRAgent: Discriminative Reasoning Agent for Referring Expression Segmentation

2026-08-24 · first submission · arXiv 2026 · Read version: 2608.22885v1

[Paper](https://arxiv.org/abs/2608.22885) · [PDF](https://arxiv.org/pdf/2608.22885v1) · [Body](https://arxiv.org/html/2608.22885v1) · [Venue](https://arxiv.org/abs/2608.22885)

**Task and protocol:** DRAgent first screens candidates, then verifies them individually and passes the selected box to SAM. Training chains are retained when the initial answer matches ground truth and the reconstructed-description check answers Yes; interpret self-consistency under that data permission. Average RefCOCOg cIoU changes single-stage 66.84→two-stage 75.42→filtered-chain SFT 77.16. Report candidate recall, call budgets and K-selection conditions alongside training gains.

**Authors.** Yujie Qi; Luyan Zhang

**Dates.** First submission: 2026-08-24 · Body updated: 2026-08-24

**Contribution.** Uses an MLLM as a two-stage detector-candidate selector and studies filtered reasoning-chain supervision for referring segmentation.

**Mechanism.** An LLM extracts categories for Grounding DINO. Numbered whole-image boxes preselect topK; neighboring boxes with IoU>γ are added. Per-candidate red-box Yes/No first-token relative logits select one box for SAM masks. Scores serve ranking.

**Models and foundations.** Qwen3-VL-8B-Instruct at 4 bit, Grounding DINO and SAM. Visual/language LoRA r/α16 and sequence 2048; SAM variant and complete detection budget are unspecified.

**Training and supervision.** Random 6K RefCOCO-Train instances generate positive/hard-negative CoT. Filtering retains initial GT-correct answers and reconstructed-description checks returning Yes. LoRA SFT uses lr 5e-6/wd.01. The 6K count is original instances; final filtered QA-row count is unspecified.

**Complete budget.** topK=4 is followed by overlap compensation, so verification can exceed 4 calls. Category extraction, detection and SAM add work. Hardware, total training GPU-hours, mean candidates and complete latency are unspecified.

**Controlled results.** Refg Val/Test cIoU 76.78/77.54. One-stage mean 66.84→two-stage 75.42→filtered SFT 77.16. No-CoT SFT 72.51/raw CoT 74.59 trail SFT-free 75.42. K=3 Test 77.83 exceeds selected K=4 Test 77.54.

**Protocol and denominators.** Candidate prescreening and individual verification use a different budget from one coordinate-generation pass. K=4 is selected using Val/Test averaging; retain its selection conditions separately from peak Test scores. Self-consistency filtering also accesses GT correctness.

**Output interface.** Detection candidates pass through SoM prescreening and per-instance decisions before SAM boundary decoding.

**Comparative setting.** Match candidate recall, representations and extra-model budgets for Objev single-prefill and Rea2Seg mask-ranking comparisons.

**Conditions and limitations.** Missing detector targets remain unreachable. Target absence/open multitarget behavior, candidate recall and equal-call controls have separate evaluation needs. Additional SFT can lower scores under the recorded recipes.

**Tasks and benchmarks.** RefCOCO/+/g cIoU. Main training uses RefCOCO; original-MLLM pretraining provenance remains unknown for transfer claims.

**Relevant sections.** §§III–IV, Tables I–IV: no-CoT/raw-CoT/filtered-CoT controls, candidate K and overlap thresholds.

## FloodReasonBench: FloodReasonBench: Benchmarking VLM Reasoning Segmentation for Embodied Flood Response at the Edge

2026-08-15 · first submission · arXiv 2026 · Read version: 2608.15410v1

[Paper](https://arxiv.org/abs/2608.15410) · [PDF](https://arxiv.org/pdf/2608.15410v1) · [Body](https://arxiv.org/html/2608.15410v1) · [Venue](https://arxiv.org/abs/2608.15410)

**Task and protocol:** FloodResponseSeg contains 532 original training samples plus 1,596 augmented variants, totaling 2,128 training instances, with 100 unaugmented evaluation samples. FP16/CR=0.1 profiling on Jetson AGX Xavier measures the edge-side TinyViT prefix and compression. At 30W_ALL and Qmin=0.79, Block1 scores gIoU 0.7941 with 50.1 ms, 0.461 J/frame and 0.125 MiB. Record remote computation and complete communication-chain costs under separate boundaries.

**Authors.** Rajat Bhattacharjya; Yoomee Jung; Minwoo Kim; Sing-Yao Wu; Eli Bozorgzadeh; Nalini Venkatasubramanian; Nikil Dutt

**Dates.** First submission: 2026-08-15 · Body updated: 2026-08-15

**Contribution.** Separates flood-language segmentation from Jetson prefix computation, compressed-feature communication and remote processing to expose split-point quality/cost tradeoffs.

**Mechanism.** LISA 7B uses SAM-H or MobileSAM TinyViT. Each TinyViT split point has an independently trained ADE20K-feature reconstruction autoencoder; a fixed AE then supports split-aware flood adaptation. Evaluates 12 split points with main compression ratio CR=.1.

**Models and foundations.** LISA 7B plus SAM ViT-H/MobileSAM TinyViT; Jetson AGX Xavier prefix at FP16/1024².

**Training and supervision.** 532 original Train examples each receive 3 photometric geometry-preserving augmentations, giving 2128 training instances;100 unaugmented evaluation examples. GroundingDINO/SAM2 candidates receive manual quality review and human queries. TinyViT is fixed; lr 1e-4, batch 4.

**Complete budget.** 30W_ALL Block 1 prefix+AE takes 50.1 ms/.461 J/0.125 MiB. Remote LLM, wireless transfer/queues and returned masks are additional stages. At 10W, the same point takes 142.8 ms/.947 J. The 20-FPS interpretation covers only the prefix; complete-system FPS also depends on the additional stages.

**Controlled results.** Flood unadapted SAM g/c .7223/.7385→fine-tuned .8423/.9013; MobileSAM fine-tuned .8202/.8572. Split-aware flood g ranges .7599–.8025. At Qmin=.79, Block 1 gives .7941g, loses .84pp versus Block 9 and reduces prefix latency by 50.5%.

**Protocol and denominators.** Augmentation expands training instances to 2128; independent-scene counts remain a separate unit. ReasonSeg split-point spread 18.24pp and adapted-flood 4.26pp concern different evaluation sets.

**Output interface.** Image/query passes through edge TinyViT prefix/AE, feature transmission and remote segmentation.

**Comparative setting.** Adds a system boundary beyond token compression. Quality-constrained split selection and STAC retaining 15% of tokens measure different savings.

**Conditions and limitations.** Evaluation covers three classes and 100 examples. Real closed-loop UAV rescue and full communication chains are separate tests. Compression, split point and power mode change costs; edge energy is one component of total-system energy.

**Tasks and benchmarks.** FloodResponseSeg people/buildings/vehicles; ReasonSeg 200-Val for generic split references;100 flood examples from a separate task distribution.

**Relevant sections.** 2608.15410v1: §§II–V, Tables I–III and Figures 4–6.

## FIRM: FIRM: Fine-Grained Intra-Token Representation of Masks for Remote Sensing Reasoning Segmentation

2026-08-14 · first submission · arXiv 2026 · Read version: 2608.13980v1

[Paper](https://arxiv.org/abs/2608.13980) · [PDF](https://arxiv.org/pdf/2608.13980v1) · [Code](https://github.com/earth-insights/FIRM) · [Body](https://arxiv.org/html/2608.13980v1) · [Venue](https://arxiv.org/abs/2608.13980)

**Task and protocol:** FIRM reads a fixed-lookup discrete mask and differentiable soft field from the same code distribution, then uses a trained PACR residual to refine boundaries. At fixed r=2 in LaSeRS Table 4, with/without PACR average g/cIoU is 70.5/80.5 versus 59.1/73.7, time 1.43/1.40 seconds and peak memory 10.35/9.91 GB. Benchmarks use separately trained checkpoints; jointly report granularity, renderer, supervision and budget.

**Authors.** Weidong Tang; Kaiyu Li; Yikai Wang; Yanan Wu; Haotian Gan; Shihong Wang; Xiangyong Cao

**Dates.** First submission: 2026-08-14 · Body updated: 2026-08-14

**Contribution.** Predicts binary subgrid-pattern codes within each visual token and restores boundaries with a continuous residual renderer.

**Mechanism.** Autoregressive target SEG generation precedes one parallel mask pass over N codes. An r×r subgrid has 2^(r²) possible pattern codes, decoded by fixed lookup or probability marginalization into a soft field. Mask queries attend bidirectionally within targets and are blocked across targets. PACR combines pre-merge/RGB details and adds local soft-field logit residuals.

**Models and foundations.** Qwen3-VL-4B with fixed vision; added code tokens, projections and PACR form a native mask backend.

**Training and supervision.** Each benchmark receives separate SFT. Objectives combine code CE, expected Hamming/structural Dice, pixel BCE/Dice and text CE. Uses 4×A800 with 80 GB, 5 epochs, batch 64, LoRA r64/α128, AdamW 2e-4 and 2^18–2^20 input pixels. AdamW uses β=(0.9,0.95), zero weight decay and gradient clipping at 1. After 3% warmup, cosine decay reaches 2e−6.

**Complete budget.** Default r=2 has 16 codes, κ=4 and PACR width 256. One A 800/batch 1 gives r=1/2/3 runtime 1.42/1.43/1.46 seconds and 9.95/10.35/12.01 GB. r=3 has 512 codes; codebook size grows exponentially with finer subgrids.

**Controlled results.** LaSeRS r=2 g/c 70.5/80.5 versus 59.1/73.7 without PACR; r=3 with PACR gives 76.1/83.0. LHRS Base 74.54→tuned 68.25, a 6.29-point decrease. EarthReason Test 76.2/75.9.

**Protocol and denominators.** LaSeRS aligns generated order, repeats the last mask for missing predictions and truncates excess predictions; Avg equally weights nine slices. These rules differ from GeoScope Hungarian Group/Pair Success and affect missing/excess-target penalties.

**Output interface.** Target SEG states produce parallel subgrid-pattern codes, a soft field and PACR masks.

**Comparative setting.** STAMP uses one token per binary unit, Text4Seg++ autoregressive blocks, SELF1E continuous dot products and GeoScope cross-target context. Compare their readout and attention conditions.

**Conditions and limitations.** PACR is a supervised pixel renderer with a substantial measured contribution. Report fixed-lookup native r=2 and PACR results separately. Matched-backbone granularity/renderer ablations isolate mechanisms more directly than cross-backbone totals.

**Tasks and benchmarks.** Nine LaSeRS slices; EarthReason; DRSeg; RRSIS-D/RISBench; LHRS-Bench general-capability retention.

**Relevant sections.** 2608.13980v1: Method Equations 1–12; Experiments Tables 1–6; built-in Appendices B/D/E.

## MedUP: MedUP: Bridging Medical Understanding and Perception with Adaptive Region Tokens

2026-08-11 · first submission · arXiv 2026 · Read version: 2608.10635v3

[Paper](https://arxiv.org/abs/2608.10635) · [PDF](https://arxiv.org/pdf/2608.10635v3) · [Body](https://arxiv.org/html/2608.10635v3) · [Venue](https://arxiv.org/abs/2608.10635)

**Task and protocol:** MedUP selects the shortest offline 1/2/4/8-code prefix whose ground-truth reconstruction IoU is at least the eight-code IoU minus 0.01; deployment uses VLM-generated termination. Adaptive-auto averages 3.32 codes, with delimiters counted separately, and Dice 63.36 versus 64.01 at fixed 8 codes. Evidence QA weights three datasets equally, reporting answer accuracy 70.89% and Joint.5 7.55%. The 383-question physician-freehand-mask subset scores 81.20%/7.05%; report answer success separately from joint answer-and-evidence IoU≥0.5 success.

**Authors.** Yuan Wang; Hualiang Wang; Yixin Chen; Songtao Jiang; Shujian Gao; Zhixiong Hu; Fucheng Niu; Xiaotian Zhang; Siming Fu; Jian Wu; Zuozhu Liu

**Dates.** First submission: 2026-08-11 · Body updated: 2026-12-01

**Contribution.** Uses fidelity-constrained adaptive region codes for medical region inputs, segmentation, QA and multiregion output, with separate joint-evidence success evaluation.

**Mechanism.** UniMedTok is an image-conditioned residual-mask codec with 8 levels and 256 entries each. Training decodes 1/2/4/8-code prefixes; offline GT selects the shortest prefix within .01 IoU of the 8-code reconstruction. Test VLMs generate an end marker to choose length.

**Models and foundations.** Qwen3-VL-4B plus MedSAM2-style image-mask tokenizer. The downstream codec is fixed and image-conditioned. Region-code counts exclude delimiters and explanatory text.

**Training and supervision.** Three supervised stages:tokenizer data cover 123 sources/11 modalities and 1.46M image-mask pairs per epoch for 10 epochs; stage 2 about 2.10M instructions for 1 epoch; stage 3 about 410K for 1 epoch, including description→mask and evidence-region→answer supervision.

**Complete budget.** Adaptive-auto averages 3.32 region codes versus 8, a 58.5% reduction. Complete-system latency/GPU-hours are unspecified; code counts, all output tokens and total costs retain separate scopes.

**Controlled results.** Adaptive Dice 63.36 versus fixed 8-code 64.01, QA 64.75 and 3.32 mean codes. Evidence-QA answer accuracy 70.89% accompanies Joint.5 of 7.55%. In 383 physician-freehand cases, answers are 81.20% correct while Joint is 7.05. External macro 41.54 includes US 4.67 versus MedPLIB 33.94.

**Protocol and denominators.** NSD tolerance is 5 pixels. Multiregion AllC.5 requires correct count and every mask IoU≥.5; relation text is outside that score. Keep physician masks separate from box-derived masks. Offline 2791 regions/4056 queries give 40.30 Dice under a different protocol from main 63.36. Table 3 compares 2,791 reference regions and 4,056 downstream queries. Shuffling adaptive lengths preserves the 4.612-code mean but violates fidelity tolerance for 37.76% of masks. Reconstruction Dice falls 91.19→87.43 and downstream Dice 40.30→30.48. This offline comparison is separate from Table 4’s 3.32 generated codes.

**Output interface.** Variable-length residual mask codes interleave with text/multiple regions, sharing a decodable representation for inputs and outputs.

**Comparative setting.** MedPixel fixed SEG/SAM and MedREAL one-way reasoning pooling use different interfaces. Match reconstruction fidelity, complete outputs and independently assessed medical joint success when comparing region-code efficiency.

**Conditions and limitations.** Code savings accompany a 0.65-Dice tradeoff. Same-checkpoint evidence corrects 842 wrong answers and overturns 364 correct ones. Region descriptions lower Dice by more than 1 point in 13.71% of cases. QA accuracy, evidence generation and explanation fidelity are distinct outcomes; ultrasound anatomical transfer has a measured failure case.

**Tasks and benchmarks.** MedGround-Bench 84 datasets and 260280 class-union queries; five combined tasks. External MeCoVQA retains 1243 cases after identifiable overlaps, using five-modality macro averages. MD5 matching leaves near-duplicate-case control as a separate condition.

**Relevant sections.** §3–4, Tables 1–6: oracle prefixes/generated length, fixed budgets, four-checkpoint controls with matched background tasks/updates, and same-checkpoint inference.

## MedPixel: MedPixel: A Unified Pixel-Language Model for Medical Reasoning and Segmentation

2026-08-10 · first submission · arXiv 2026 · Read version: 2608.09818v1

[Paper](https://arxiv.org/abs/2608.09818) · [PDF](https://arxiv.org/pdf/2608.09818v1) · [Body](https://arxiv.org/html/2608.09818v1) · [Venue](https://arxiv.org/abs/2608.09818)

**Task and protocol:** MedPixel T1 evaluates one representative frame for each of 24,391 clips: 17,489 single-frame and 6,902 multi-frame clips. If the middle frame lacks the target, it selects an annotated frame from the same clip. NSD tolerance is 5 pixels. PLPO samples 8 candidates per input and retains 1,786 pairs using chosen Dice≥0.30 and gap≥0.10. It freezes the mask projector and complete SAM2 branch, optimizing the response distribution with DPO plus chosen NLL.

**Authors.** Haoyu Yang; Meixing Shi; Zengjie Chen; Haoran Sun; Haitao Leng; Xiaoming Shi; Yuxiang Cai; Yankai Jiang

**Dates.** First submission: 2026-08-10 · Body updated: 2026-08-10

**Contribution.** Combines medical pixel-language alignment and offline pixel preferences for explicit/implicit, explanatory and interactive segmentation.

**Mechanism.** Qwen2.5-VL-3B/7B SEG projections connect to SAM2. Optional REF injects GT-derived points/boxes into the MLLM. Stage 2 ranks candidate masks by Dice and trains DPO plus chosen NLL with the entire SAM2 and mask projector fixed.

**Models and foundations.** Language/visual LoRA r128/α256 and SAM2. Stage 1 can train SAM image/prompt/mask components; stage 2 updates LoRA, merger, tokens and related interfaces.

**Training and supervision.** MedPLG has 444297 unique records. T1/T2/T3/T4 templates include GT geometry/intensity-derived explanations;1.84M sampled rows are a separate unit. S1:1 epoch, batch 1, accumulation 4. S2 generates 8 candidates/input and retains 1786 pairs, with Dice floor .30/gap .10, β=.25/NLL=.05, 3 epochs and lr 1e-6.

**Complete budget.** RTX PRO6000 with complete GPU-hours unspecified. Reference log-probabilities are cached offline; DPO cap 2048 and candidate generation 1024. A fixed stage 2 head still receives updated hidden states. Report 1786 preference pairs separately from original 444K supervision.

**Controlled results.** 7B T1 Dice 85/NSD 61.7; T2 Dice 66.7/TGA 70.8/MET 51.3. SFT→PLPO 3B T2 Dice 58.2→62.7 while MET 50.5→50.2. External micro/macro Dice 41.1/47.4. U-MRG 37.91 versus MedReasoner 37.78 uses different decoder conditions.

**Protocol and denominators.** T1 clips score one representative frame; target-absent middle frames can be replaced by annotated frames. T3 points/boxes derive from GT; real clinician click difficulty is separate. NSD uses pixel tolerance, with metric physical distance a different unit. Appendix D evaluates 24,391 T1 clips with one middle or annotated fallback frame each. Dataset-balanced single-frame T2/3/4 sets contain 2,500/2,000/2,500 samples; T3 is half point and half box, averaged in the main table. TGA requires all reference target-phrase tokens in the response. PLPO ranks candidate responses offline by Dice against the ground-truth mask.

**Output interface.** SEG pixel output and REF spatial prompts; offline Dice preferences affect fixed mask heads through shared hidden states.

**Comparative setting.** R2-Seg rejection costs and CG centroid proxies supply complementary controls. Test real negatives, lesion sensitivity, patient splits and independent explanation evidence alongside Dice.

**Conditions and limitations.** Explanations derive from GT-statistic templates and consistency uses a model judge. Dice correlation and clinical reasoning fidelity require separate evidence. Longitudinal, multiturn and full-volume settings remain separate tests; the 0.13 external-point difference has no reported CI.

**Tasks and benchmarks.** T1:one frame from each of 24391 clips. T2/T4:2500 each; T3:2000, with 1000 point/1000 box cases. T5 QA:10267. External MeCoVQA-G+2719 and U-MRG 2480.

**Relevant sections.** §3–4, built-in Appendices C/D, Table 11 and explanation alignment. NSD tolerance 5 pixels; clip construction can replace target-absent middle frames.

## EgoAfford: EgoAfford: A Dataset and Benchmark for Role-Structured Egocentric Affordance Grounding

2026-08-05 · first submission · arXiv 2026 · Read version: 2608.04533v2

[Paper](https://arxiv.org/abs/2608.04533) · [PDF](https://arxiv.org/pdf/2608.04533v2) · [Body](https://arxiv.org/html/2608.04533v2) · [Venue](https://arxiv.org/abs/2608.04533)

**Task and protocol:** EgoAfford scores masks in fixed O/I/D role order: gIoU assigns 1 to empty–empty pairs, cIoU adds nothing for such pairs, and NE-mIoU includes only nonempty ground truth. LIBERO 41/51→45/51 refers to 51 validation steps also used for perception-checkpoint selection. Physical-robot full-task successes are Luna 5/30→14/30 and Astra 21/30→22/30; report these separately from partial-action completion scores.

**Authors.** Xinyuan Guan; Feifan Chen; Xinyu Zhan; Fu-Cheng Zhang; Cewu Lu; Lixin Yang

**Dates.** First submission: 2026-08-05 · Body updated: 2026-11-27

**Contribution.** Jointly annotates action-related objects, tools, destinations and functional regions, connecting static masks with manipulation diagnostics.

**Mechanism.** One egocentric image plus an action produces fixed O/I/D role masks, with empty masks for absent roles. Roles can identify tool working parts or receiving regions. Video aids annotation while Test models receive a single image.

**Models and foundations.** Adapted Sa2VA, LENS, UniPixel, Qwen3-VL-SAMTok and three affordance-model types, with different query/token/JSON interfaces.

**Training and supervision.** 26250 real plus 13706 synthetic training pairs;2215 human-reviewed real Test, 488 synthetic Test and 778 Val cases. A 10K subset selects recipes before full training from original initialization for about 40 epochs. Sa2VA and related models use LoRA 128/256. Real data use video localization/SAM2; synthetic images receive manual interactive annotation.

**Complete budget.** Training microbatch/GPU/accumulation are reported separately; Sa2VA2×8×2 gives batch 32. Full GPU models/hours are unspecified. Robot Luna runtime 321.3→446.7 seconds and Astra 291.8→312.9 seconds accompany success changes.

**Controlled results.** Sa2VA real c 61.12 versus Astra-SAM2 59.78; synthetic 67.16 trails 70.87. Real O/I/D NE-mIoU 68.82/68.16/54.03. LIBERO 41/51→45/51; robot full-task success Luna 5/30→14/30 and Astra 21/30→22/30.

**Protocol and denominators.** Zero-shot general models use three independent role queries; trained models use joint adaptations. cIoU ignores double-empty cases, gIoU gives them 1, and NE-mIoU uses GT-present roles. Action substitutions retain original GT scoring, testing action influence under that reference.

**Output interface.** Action semantics produce role-indexed masks, with image identity, action roles, tool parts and container rules separately defined.

**Comparative setting.** InterRVOS actor/target and HAMMER affordance comparisons require matched temporal evidence and role definitions. Mean pixels, destination localization and complete manipulation success are separate outcomes.

**Conditions and limitations.** LIBERO perception selection/execution share 51 validation steps. Real robot wording can vary, each task has 10 trials and an Astra task decreases. Resource-table N=29/29/28/30 totals less than 120, so its workload differs from all rollout costs.

**Tasks and benchmarks.** EgoAfford role c/g, nonempty NE-mIoU and presence F 1. LIBERO uses 51 validation steps; real robots use 3 tasks×10 setups×4 conditions=120 rollouts.

**Relevant sections.** §3–7, built-in B training/C inference/D diagnostics/E manipulation; main Tables 3–9 and resource Table 35.

## PixVL: PixVL: Self-Supervised Training of Pixel-Level MLLMs via a Unified Mask--Text Consistency Cycle

2026-08-02 · first submission · arXiv 2026 · Read version: 2608.01354v2

[Paper](https://arxiv.org/abs/2608.01354) · [PDF](https://arxiv.org/pdf/2608.01354v2) · [Body](https://arxiv.org/html/2608.01354v2) · [Venue](https://arxiv.org/abs/2608.01354)

**Task and protocol:** PixVL caption reward is 0.25 Box-IoU + 0.25 Mask-IoU + 0.5 choice term; choice correctness gates only the semantic term. After fixing the selected caption, it samples a fresh independent mask group and takes one update after both directions under the same policy snapshot. Mask loss assigns direct credit only to start/code/end support positions. Its ratio exponentiates the mean log-ratio over that support, and clipping acts on this sequence ratio. Interpret shared-parameter updates separately from direct-credit support.

**Authors.** Yicheng Xiao; Haoxuan Ma; Caorui Li; Yucheng Wu; Weijie Wang; Haoxiao Wang; Shuang Chen; Fan Yang; Haiyun Guo; Jinqiao Wang

**Dates.** First submission: 2026-08-02 · Body updated: 2026-10-08

**Contribution.** Combines mask-to-text descriptions with text-to-mask cycle checks to study discriminative language and pixel-output credit assignment.

**Mechanism.** Samples 12 descriptions per mask. A ten-way chooser includes 9 neighboring/containment confusers; region-text, box-IoU and mask-IoU scores receive .25/.25/.5 reward weights. The best description conditions 12 fresh mask rollouts, and both directions update one policy snapshot together.

**Models and foundations.** SAM-Tok-4B initialization already includes mask/track supervision and about 20K choose-one cold-start examples. Qwen3-VL-4B uses LoRA r128/α256.

**Training and supervision.** 250K SA1B/SA-V cycle examples, with image:video 8:2 and inter-frame interval 8. Groups 12/12, AdamW lr 5e-6, 16 GPUs and global batch 128; GPU type/complete GPU-hours are unspecified.

**Complete budget.** Quality weights multiply mask advantages again after standardization. Loss applies only to mask-vocabulary tokens and uses a sequence geometric-mean ratio, which defines a different update from ordinary tokenwise PPO.

**Controlled results.** GS 56.1→64.8; referring Val cIoU 82.2/77.2/78.3→82.7/77.9/78.7. Removing the chooser gives 61.7/57.8/58.0. Training with all 12 descriptions takes about 12× time, gives GS 64.5 versus 64.8 and Ref 82.9 versus 82.7, with equal DLC.

**Protocol and denominators.** An incorrect chooser sets semantic reward to 0 while geometric rewards can remain. The two directions sample separately before a shared update. Mask-only loss still updates shared parameters; language retention is a separate outcome. In Eqs. 3–7, semantic reward is target probability times the correct-choice indicator; box/mask/semantic weights are .25/.25/.5. The best caption’s total reward w multiplies normalized reverse advantages, preserving within-group ranking. Reverse rewards do not recompute caption advantages, and verification and selection carry no gradient.

**Output interface.** Masks and discriminative descriptions form a bidirectional cycle, with mask-token loss and post-normalization quality weights.

**Comparative setting.** GRTO differentiates through tools. Match mask supervision, total rollouts and independent VQA retention when comparing mechanisms; cycle agreement and factual reasoning have separate evaluations.

**Conditions and limitations.** Constructible confusers and GT mask/track dependence define the supervision boundary. GS multitarget 66.1 trails Sa2VA73.7.

**Tasks and benchmarks.** GS, RefCOCO-family, GCG and DLC, with description and segmentation outcomes separate. Low-quality cases, invalid confusers and zero-reward-variance groups are filtered.

**Relevant sections.** §3–4 and built-in Appendices B/D/E; Table 4 rollouts, quality gating, credit assignment and failure conditions.

## VespaSeg: VespaSeg: A Resource-Aware Ground-then-Segment Pipeline for Referring Expression Segmentation

2026-08-02 · first submission · arXiv 2026 · Read version: 2608.01077v1

[Paper](https://arxiv.org/abs/2608.01077) · [PDF](https://arxiv.org/pdf/2608.01077v1) · [Code](https://github.com/Savidilsh/VespaSeg) · [Body](https://arxiv.org/pdf/2608.01077v1) · [Venue](https://arxiv.org/abs/2608.01077)

**Task and protocol:** VespaSeg uses a repository-specific protocol of 3,811 RefCOCO validation image-expression pairs, taking the first expression per record. Its 22.8 q/s is query throughput with cached MobileSAM image embeddings; 2.20 GB is allocated memory. Separately report the 500-pair base/large resource comparison and the 1,000-GT-box mask-adaptation ablation, where mIoU rises 82.22→86.61. Keep the predicted-box pipeline, GT-box component study and physical-device memory boundaries separate.

**Implementation scope:** The selected Florence box-evaluation entry uses the large-model constant and resizes the longest input side to 320. It selects the first expression per record, generates at most 64 tokens greedily and supports OD word-overlap fallback after phrase grounding. MobileSAM receives the box plus its center as a positive point, selects the highest-scoring mask and applies default 3×3 opening for 3 iterations. Image features are cached by consecutive filename. mIoU averages included expressions; overall IoU pools pixel intersections/unions, with empty union scored 0. The native Florence polygon entry uses 3 beams/1024 tokens and times generate; report entry points and timing boundaries separately.

**Authors.** Savindu Dilshan Wickramasinghe

**Dates.** First submission: 2026-08-02 · Body updated: 2026-08-02

**Contribution.** Uses Florence-2 and MobileSAM in a compact ground-then-segment pipeline, reporting mask quality, model memory and cached-image query costs separately.

**Mechanism.** Florence-2 or Moondream2 predicts boxes. MobileSAM TinyViT image embeddings are cached per image; prompt/mask decoders process each query. Grounder and mask adaptation have separate controls, and decoder processing remains conditional on box coverage.

**Models and foundations.** Florence-2-base 231M/large 771M with MobileSAM, plus Moondream2 tests. Component sizes and PyTorch allocated memory use distinct units from total device memory.

**Training and supervision.** Florence LoRA r8/α16 uses 120624 expressions, batch 4/accumulation 4/lr 1e-4; base selects epoch 2 of 3, and large trains 3 epochs. MobileSAM LoRA updates 167936 of 10298028 parameters on 42404 GT-box records for 10 epochs. Moondream2 uses full tuning for 3 epochs.

**Complete budget.** RTX6000Ada FP16, max-side 320, max-new 32 and 5 warmups. Query timing includes VLM processing/generation and mask decoding, while the cached MobileSAM encoder is outside it. The 22.8 queries/s workload reuses one image.

**Controlled results.** Custom 3811-case results:mIoU 73.64, P@.5 84.60, 22.8 queries/s and 2.20 GB allocated. Matched 500 cases:base 73.73/22.2 queries/s versus large 72.82/13.0. In 1000 GT-box cases, MobileSAM changes 82.22→86.61. Reducing 64→32 tokens preserves quality and changes 22.50→22.78 queries/s.

**Protocol and denominators.** GT-box mask ablations and predicted-box complete pipelines have different access. Val supports development/selection; independent holdout and multiple seeds are unspecified. Two Moondream rows change both components. Retain cached-encoder and mean-allocated-memory definitions.

**Output interface.** Compact VLM boxes feed cached MobileSAM mask decoding, a stage-auditable interface.

**Comparative setting.** PAYN reports complete-dataset runtime and AgriScope has incomplete whole-system costing. Match quality, protocols, caching and memory accounting before comparing efficiency.

**Conditions and limitations.** 22.8 queries/s and 2.20 GB describe the stated cached/allocated workload. Video real-time operation, power and physical-device capacity require separate measurements. Improvement-selected illustrations differ from aggregate examples; full-standard-split and edge-device evaluations are separate scopes.

**Tasks and benchmarks.** RefCOCO Val uses the first expression from each of 3811 records, versus 10834 expressions in the standard full set. Matched comparisons use the first 500; TestA/TestB are separate unreported splits.

**Relevant sections.** Main v1 PDF §§3–6, Tables 1–4 and limitations. The current body clarifies artifact-related timing and sample-count definitions; Table page 3 provides the recorded comparison.

## OP-HRG: Reasoning-Guided Part-Level Visual Grounding via Reinforcement Learning

2026-07-16 · first submission · arXiv 2026 · Read version: 2607.15374v1

[Paper](https://arxiv.org/abs/2607.15374) · [PDF](https://arxiv.org/pdf/2607.15374v1) · [Code](https://github.com/sajeedmehrab/op-hrg) · [Body](https://arxiv.org/html/2607.15374v1) · [Venue](https://arxiv.org/abs/2607.15374)

**Task and protocol:** In OP-HRG InstructPart gIoU ablations, plain localization prompting scores 72.39, structured prompting before RL scores 31.45, and full RL scores 75.56: a 3.17 percentage-point gain over plain prompting. The comparison changes output structure and training together; jointly report parsing success, box/point geometric rewards and final SAM mask quality. The PartImageNet values 50.20, 21.95 and 56.87 form a separate comparison. Preserve the main-text clipping expression and appendix configuration as source-specific variants.

**Implementation scope:** The selected training configuration uses GRPO group 4, batch 16, learning rate 1e-6, KL 0.01, temperature 1.2 and a 1300-step cap, with active vision disabled by default. Box-IoU Hungarian matches also serve the L1 and point rewards; IoU is divided by max(prediction count, GT count) and weighted by 2. Improvement adds the positive final weighted-IoU gain above max(initial weighted IoU, 2×SAM3 baseline IoU), positive L1/point gains and the signed IoU drop. Total reward additionally includes initial, final and structural terms, divided by 12/14 for object/part queries. The batch reward manager assigns overall to the last valid response token; final mask IoU is measured separately through the frozen segmenter.

**Authors.** Kazi Sajeed Mehrab; Hani Alomari; Najibul Haque Sarker; Chia-Wei Tang; Zaber Ibn Abdul Hakim; Anuj Karpatne; Chris Thomas

**Dates.** First submission: 2026-07-16 · Body updated: 2026-07-16

**Contribution.** Combines object-to-part hierarchical localization, reflection and optional crop re-encoding with part-specific GRPO and anti-degradation rewards.

**Mechanism.** Generates object/part decisions, parent boxes, initial boxes/points, critiques and final answers. Optional AP sends predicted crops back to vision. Hungarian-matched box IoU/L1/points, compactness/containment and format rewards combine with improvement rewards against the stronger initial-answer/SAM3 baseline, penalizing regressions.

**Models and foundations.** Qwen3VL-Instruct4B/8B full-parameter RL, with fixed SAM2-Large for final decoding; SAM3 tracking is an alternative backend.

**Training and supervision.** Uses an instruction-tuned backbone without added cold-start SFT. VisionReasoner about 7k and InstructPart about 1.2k images supply mask-derived boxes/interior points; external SAM3 computes baseline IoU. The source README lists 7099+1800 training rows, a separate unit from image counts.

**Complete budget.** 4B uses 4 devices with 40 GB;8B uses 2 with 141 GB. Up to 1300 steps, group 4, batch 16, lr 1e-6. L40 batch 32 MLLM timing is 2.87 seconds/564 generated tokens, excluding the complete SAM2 pipeline; the same prompt without RL takes 3.31/607.

**Controlled results.** InstructPart 75.56g/77.01c; removing hierarchy/reflection gives 73.77/73.98g; PartImageNet 56.87g. Plain non-RL prompting already gives 72.39g, while structured non-RL prompting gives 31.45. RefCOCO mean box accuracy changes 89.7→86.5.

**Protocol and denominators.** RL scores boxes/points while final outcomes score masks. SAM3 supplies a training baseline; SAM2 converts predictions at evaluation. Appendix clip .2/.3 configurations and main clip(ρ, −ε, +ε) notation differ; retain built-in Table 9 settings separately.

**Output interface.** Object/part box-point hierarchy and optional crop feedback lead to fixed SAM2 masks.

**Comparative setting.** IBISAgent observes mask corrections and CoPRS uses pixel rewards. Crop feedback, mask feedback, box rewards and pixel rewards are distinct information/control conditions.

**Conditions and limitations.** Removing the external baseline collapses initial IoU to 0, exposing a reward failure mode. AP improves 3/4 splits. The complete hierarchical procedure gains about 3.17g over plain prompting; readable reasoning and the total mechanism increment remain separate quantities.

**Tasks and benchmarks.** InstructPart Train/Test; cross-dataset PascalPart/PartImageNet; PascalObject; RefCOCO box accuracy@.5; ReasonSeg mask gIoU.

**Relevant sections.** 2607.15374v1: §3–4, Tables 1–7; built-in 0.C–0.I, Tables 9–12; fixed-commit reward/README selected source locations.

## CycleGRPO: Actor as Its Own Critic: Unifying Region Understanding and Localization via CycleGRPO

2026-07-13 · first submission · ECCV 2026 (accepted) · Read version: 2607.11581v2

[Paper](https://arxiv.org/abs/2607.11581) · [PDF](https://arxiv.org/pdf/2607.11581v2) · [Code](https://github.com/devinxzhang/CycleGRPO) · [Body](https://arxiv.org/html/2607.11581v2) · [Venue](https://eccv.ecva.net/Conferences/2026/AcceptedPapers)

**Task and protocol:** CycleGRPO samples 6 localizations per description; 6 descriptions produce a nominal budget of 36 localizations and 6 description generations. Its appendix uses hierarchical token rewards of 1.0, 0.8 and 0.4 for full-sequence, first-spatial-token and boundary-anchor matches. Interpret the main-text pixel-IoU illustration and implemented token-matching reward separately. Record GT/no-target supervision, group normalization and placement of parent-description weights when comparing cyclic training, while keeping its current ECCV acceptance identity separate from formal proceedings dates.

**Proceedings and version:** The official ECCV 2026 acceptance list confirms this title and author record; the current status is accepted. Its final authors are Robby T. Tan and Xiangtai Li, whereas the read v2 lists Xiangtai Li and Robby T. Tan. Keep these source-specific sequences and record proceedings dates separately.

**Implementation scope:** Reward implementations include graded mask-token matching, denseworld/dam branches and format/repetition terms; evaluate them separately from actual pixel IoU. The selected release script uses outer n 8, 1 epoch and global batch 128. Its inner helper aggregates 6 localization results per caption and repeats caption UIDs for grouping; runtime generation counts versus driver grouping require separate checks. Spatial segmentation reward is 10×token proxy×parent-caption quality plus repetition and format terms, followed by mean/standard-deviation normalization within UID groups; interpret scaling together with additive terms and epsilon. Caption reward includes a gate against box/Chinese output. Joint task optimization assigns gradient weights of 0.5 to each task. Retain the paper G=K=6 recipe separately from release-entry settings.

**Authors.** Xin Zhang; Haochen Wang; Yikang Zhou; Zhuochen Wang; Xiangtai Li; Robby T. Tan

**Formal authors.** Xin Zhang; Haochen Wang; Yikang Zhou; Zhuochen Wang; Robby T. Tan; Xiangtai Li

**Dates.** First submission: 2026-07-13 · Body updated: 2026-09-02 · Formal publication year: 2026

**Contribution.** Trains region description and reverse localization in one model through a cycle, testing capability tradeoffs against one-direction optimization.

**Mechanism.** Each mask generates G descriptions and each description produces K localizations. Caption rewards aggregate reconstruction scores; localization rewards multiply parent-description quality. The body describes IoU, while the built-in appendix uses graded mask-token matching proxies represented in public reward functions/branches.

**Models and foundations.** SAMTok-pretrained Qwen3-VL-4B, with vision fixed and projector/LLM updated. Existing mask-codec supervision is retained; Qwen box-mode and native-mask results are separate.

**Training and supervision.** 20K DenseWorld image-mask examples plus 1K GRES no-target expressions;1 epoch, global batch 128, AdamW lr 1e-6/wd.01. G=K=6 yields 36 spatial rollouts plus 6 descriptions. Human-caption requirements and GT-mask/rejection supervision are different budgets.

**Complete budget.** G=K=10 yields 100 spatial rollouts. Complete hardware/GPU-hours and end-to-end costs are unspecified. Matched-compute single-task DAM-triplet controls use a different dataset setting from the 20K main training.

**Controlled results.** GS overall 57.5→67.6g; DLC 61.9→67.7. GRES Avg g 71.2→78.2, N-acc 58.7→92.1; ordinary GRPO has higher N-acc 97.9 with g 70.8. GCG Test AP 35.2/mIoU 68.6 slightly trail GRPO 35.3/68.9. GAR Position/Relation also decrease.

**Protocol and denominators.** Appendix full/prefix/boundary token proxies differ from pixel IoU. The function returns 1/.8/.4/0; combined branches add repetition/format terms. A parent-quality constant applied before group standardization can cancel, depending on full configuration and actual grouping.

**Output interface.** Mask codecs generate descriptions and reconstruct masks, with proxy rewards separated from final pixel metrics.

**Comparative setting.** PixVL uses ten-way confusers and explicit post-normalization quality weights. Match cycle structure, annotation sources and group budgets before attributing gains.

**Implementation scope.** Reward implementations include graded mask-token matching, denseworld/dam branches and format/repetition terms; evaluate them separately from actual pixel IoU.

**Conditions and limitations.** One-model cycles can share bias. Token reconstruction agreement, factual text and clinical causal fidelity are separate properties. Some main/appendix GS category headers use different orders; retain explicit main/overall values. The 8B model has task-dependent changes.

**Tasks and benchmarks.** DLC-Bench, GroundingSuite, GRES, GCG and GAR-VQA. Main DLC Llama3.1-8B judging without images and GPT4o judging with images retain separate conditions.

**Relevant sections.** §3–4, Tables 1–10 and built-in A/C/D/E. Author snapshot projects/rl/reward_function/text2mask.py contains selected graded-match and combined-reward implementations.

## SegAnswer: Segmentation before Answering: Pixel Grounding for MLLM Visual Reasoning

2026-07-07 · first submission · arXiv 2026 · Read version: 2607.05798v1

[Paper](https://arxiv.org/abs/2607.05798) · [PDF](https://arxiv.org/pdf/2607.05798v1) · [Body](https://arxiv.org/html/2607.05798v1) · [Venue](https://arxiv.org/abs/2607.05798)

**Task and protocol:** SegAnswer inserts mask-selected patches into the language sequence while retaining original spatial position indices. S2 uses answer supervision from 438k VisualCoT examples with the mask head frozen; S3 applies DAPO to 39k ViRL examples with observation tokens outside the loss mask. The HR4K table values 68.7 and 74.8 imply a 6.1 percentage-point increase; preserve the printed delta of 6.6 as a separate source-table discrepancy. Evaluate answer gains, S1 pixel supervision and S2/S3 language optimization separately.

**Authors.** Yake Wei; Yuan Wang; Fengyun Rao; Jing Lyu; Di Hu

**Dates.** First submission: 2026-07-07 · Body updated: 2026-07-07

**Contribution.** Uses segmentation as a visual-thinking action, reinserting predicted-region patches before answers and post-training on final-answer rewards.

**Mechanism.** Qwen2.5-VL-7B emits SEG, an MLP/SAM2.1 decodes masks, and region patches reenter the sequence with original positional indices. S3 DAPO rewards answers .8 and formatting .2; observation tokens are excluded from loss.

**Models and foundations.** 7B MLLM plus SAM2.1. S1 trains segmentation interfaces; S2/S3 fix mask projections/decoder while upstream hidden states remain trainable.

**Training and supervision.** S1 projector-only 5 epochs at lr 1e-3, then mixed LoRA/decoder/projector training for 3 epochs at 2e-5. S2 uses VisualCoT438K with answer supervision, full MLLM lr 2e-6 for 1 epoch. S3 uses ViRL39K, group 4, lr 2e-5 for 1 epoch.

**Complete budget.** S1 uses GT masks; S2/3 omit intermediate GT-mask rewards. Total GPU-hours, hardware, max tool calls and quantitative complete latency are unspecified.

**Controlled results.** V*77.5→86.4, trailing ChainFocus 88. MMBench 83→87.5; POPE 86→87.8. RefCOCO Val/TestA/TestB 79.9/82.3/76.9 and Refg 76.0/76.4. Table 3 lacks sufficiently explicit aggregation to assign a new cIoU label.

**Protocol and denominators.** Keep S2 answer supervision and S1 pixel supervision separate. The recorded comparisons lack matched-data/budget no-RL and box-versus-mask controls, limiting component attribution.

**Output interface.** SEG produces region-mask patches, which return as original-position visual tokens before answers. Answer rewards provide indirect action credit.

**Comparative setting.** TerraScope GT training feedback, MedPixel Dice preferences and PixVL bidirectional cycles introduce supervision at different steps.

**Conditions and limitations.** HR4K68.7→74.8 is 6.1 percentage points. A fixed head receives changed upstream representations; segmentation and general-VQA retention require separate evaluation.

**Tasks and benchmarks.** V*, HR-Bench, MMBench, POPE and RefCOCO-family. QA accuracy and segmentation tables retain distinct metrics.

**Relevant sections.** §3–4 and main Tables 1–3.

## DGSeg: DGSeg: Dynamic Gating of Semantic–Spatial Guided Predictions for Reasoning Segmentation

2026-07-06 · first submission · arXiv 2026 · Read version: 2607.04779v1

[Paper](https://arxiv.org/abs/2607.04779) · [PDF](https://arxiv.org/pdf/2607.04779v1) · [Code](https://github.com/RZZeng/DGSeg) · [Body](https://arxiv.org/html/2607.04779v1) · [Venue](https://arxiv.org/abs/2607.04779v1)

**Task and protocol:** DGSeg predicts fusion weights per pixel; its soft training target comes from a softmax over two whole-mask global IoUs broadcast across the spatial grid. The 3B gating ablation scores 66.0/60.0 val/test gIoU, versus 65.6/60.6 for MoE; the 7B main results use a different model condition. An arXiv author comment reports acceptance to ECCV 2026. The catalogue retains its preprint classification and separates author reporting from formal conference confirmation; formal proceedings dates remain empty.

**Implementation scope:** The selected 7B fusion trainer broadcasts sigmoid(100×global branch-IoU difference) as the gate target. The union of predicted branch foregrounds receives weight 1.2, with 0.2 elsewhere. The training call uses entropy coefficient 0.01; retain the function default 0.1 separately. Report the spatial granularity of supervision and predicted gates separately.

**Authors.** Ruizhe Zeng; Siyu Cao; Lu Zhang; Zhi-yong Liu

**Dates.** First submission: 2026-07-06 · Body updated: 2026-07-06

**Contribution.** Feeds semantic descriptions and spatial boxes to independent SAM3 branches, then dynamically gates their pixel outputs.

**Mechanism.** An MLLM emits CoT, target descriptions and boxes. Independent semantic/spatial SAM3 branches predict masks. Concatenated pixel-decoder features pass through two convolution layers and sigmoid to mix logits per pixel. Training soft targets derive from whole-image branch-GT IoUs after softmax, combined with segmentation, weight-BCE and entropy terms emphasizing disagreement pixels.

**Models and foundations.** Qwen2.5-VL-3B/7B, dual SAM3 branches and convolutional dynamic gating.

**Training and supervision.** Both stages use 9000 RefCOCOg examples. Stage 1 fixes SAM3 and trains GRPO LoRA with format, box-IoU and semantic-branch mask-IoU rewards. Stage 2 fixes MLLM/SAM3 and trains only the gate for 3 epochs. ReasonSeg exclusion and training box/pixel GT are distinct access conditions.

**Complete budget.** 2×H100-80 GB. Stage 1 per-GPU batch 8 and 8 samples/question; stage 2 batch 1, lr/weight-decay 1e-4. Matched Table 6 pipeline changes 11.75→12.24 GB, 7375.7→7395.1 GFLOPs and 0.280→0.275 FPS.

**Controlled results.** 7B Table 1 ReasonSeg Val g/c 69.6/65.5, Test 67.3/63.6. 3B Table 3 without fusion Val/Test 60.8/55.7, dynamic gating 66.0/60.0, MoE 65.6/60.6; oracle soft weights 67.9/62.8.

**Protocol and denominators.** Keep 3B fusion ablations separate from 7B main results. MoE Test 60.6 exceeds dynamic-gate 60.0. Soft supervision broadcasts whole-image branch-IoU weights; predicted gates act per pixel, with no per-pixel best-branch GT labels.

**Output interface.** Readable descriptions/boxes drive independent SAM3 branches before pixelwise gated fusion.

**Comparative setting.** SCoSeg splits prompt readout before masks; DGSeg fuses independent mask outputs. Use matched-pipeline Table 6 for costs and retain SAM-version changes as a separate factor.

**Conditions and limitations.** Global gate/quality-difference correlation r=0.637 is an association. Branches share foundation models and can share errors. Zero-shot denotes ReasonSeg training exclusion. The main text delegates essential hyperparameters to supplementary material, leaving the main-only recipe incomplete.

**Tasks and benchmarks.** ReasonSeg zero-shot Val/Test; RefCOCO TestA, RefCOCO+ TestA and RefCOCOg Test.

**Relevant sections.** §3.1–3.2, Equations 1–8; §4.1–4.4, Tables 1–6/Figures 3–5.

## STAC: STAC: Selective Spatiotemporal Aggregation and Compression for Video Reasoning Segmentation

2026-07-03 · first submission · arXiv 2026 · Read version: 2607.02922v1

[Paper](https://arxiv.org/abs/2607.02922) · [PDF](https://arxiv.org/pdf/2607.02922v1) · [Code](https://github.com/MCG-NKU/nku-video) · [Body](https://arxiv.org/html/2607.02922v1) · [Venue](https://arxiv.org/abs/2607.02922)

**Task and protocol:** The paper’s Eq. 8 measures STAC compression regularization as retained-token count c divided by the square root of original-token count T, weighted by estimated complexity. Current frames, compressed history and query visibility jointly define inference budgets. ReasonVOS online/offline main results are 48.8/52.3 J&F, while the 32-frame ablation scores 49.6. Report causal temporal scanning, EMA warm-up, complete query-evidence access and online processing latency separately. At the pinned commit, STAC.step raises NotImplementedError pending a causal selector and spatial/temporal Mamba caches; init_state returns an empty state. The inspected selector derives its threshold from context similarity mean and standard deviation. Its training loss pools retained counts across the batch, dividing by the square root of total count in temporal mode and by total count in spatial mode, with complexity weighting in both branches. The paper’s online setting and this interface’s supported behavior have separate scope. Frame-by-frame streaming reproduction remains unverified.

**Authors.** Syed Ariff Syed Hesham; Yun Liu; Guolei Sun; Jing Yang; Henghui Ding; Xue Geng; Xudong Jiang

**Dates.** First submission: 2026-07-03 · Body updated: 2026-07-03

**Contribution.** Combines spatial-bidirectional/temporal-causal Mamba enhancement with redundancy-adaptive history compression and differentiable retention thresholds.

**Mechanism.** Each CLIP frame has 256 tokens. Spatial bidirectional scanning precedes temporal unidirectional state. Current frames remain complete; history uses predict-then-compress, first temporal-similarity EMA merging, then spatial-consistency merging. Threshold MLPs/straight-through estimation train through CE/Dice and complexity-weighted retention regularization.

**Models and foundations.** Fixed CLIP ViT-L/14 at 224², LLaVA-7B LoRA r8/α16 and SAM2.

**Training and supervision.** Trains on MeViS/Ref-YTVOS, excluding reasoning-training data. Random 2–32 frames, 3k iterations, 2×A 40 for about 30 hours, batch 2, lr 3e-4. Reasoning validation also selects ablations.

**Complete budget.** Typical mean retention is about 15% of visual tokens; current frames remain whole and dynamic regions retain 30–50%. The author implementation reports about 200 ms/frame online, with unified SAM/language-regeneration timing scope unspecified.

**Controlled results.** ReasonVOS 32-frame ablation:without enhancement/compression 48.1 J&F→spatial/temporal enhancement+merge 49.6, pruning 47.9, bidirectional time 42.7. Online/offline ReasonVOS 48.8/52.3 and RefDAVIS 72.5/73.6.

**Protocol and denominators.** Fixed 32-frame ablation 49.6 and main offline 52.3 use different configurations. Causal features and complete answers to future-dependent queries have separate evidence requirements. Retain complete-video offline access and online latency separately.

**Output interface.** Spatial/temporal state enhancement and adaptive history compression feed TRK/SAM2.

**Comparative setting.** PSG/TCoVP use sparse temporal sampling. Compression of observed history and capture of unobserved events are different controls. Match hardware, resolution and full-pipeline latency.

**Conditions and limitations.** Equation 8 normalizes retained count as c_i/√T_i; the c_i/T_i retention fraction defines a different penalty. Online operation depends on history-only statistics throughout the pipeline. Event-level recall is evaluated separately from retained-token importance.

**Tasks and benchmarks.** RefDAVIS, MeViS, RefYTVOS, ReVOS and ReasonVOS; referring-to-reasoning transfer with online/offline conditions separate.

**Relevant sections.** 2607.02922v1: §3 Equations 1–8; §4 Tables 2–4 and online comparisons; Equation 8 retention normalization.

## PanoSeeker: Seek to Segment: Active Perception for Panoramic Referring Segmentation

2026-07-02 · first submission · ECCV 2026 (accepted) · Read version: 2607.02497v1

[Paper](https://arxiv.org/abs/2607.02497) · [PDF](https://arxiv.org/pdf/2607.02497v1) · [Body](https://arxiv.org/pdf/2607.02497v1) · [Venue](https://eccv.ecva.net/Conferences/2026/AcceptedPapers)

**Task and protocol:** PanoSeeker APRS contains 7,420 samples across 4,971 static panoramic scenes with a 7:3 split. A 20-step search budget covers camera-orientation changes followed by SAM-3 center alignment. SR jointly requires termination, a great-circle orientation-distance threshold and mask IoU of at least 0.5. AS averages successful episodes only; SPL uses great-circle distances along orientation trajectories, and failed episodes receive IoU 0. Interpret 75.4% SR, 4.8 AS, 0.57 SPL and 55.8% mIoU together under this active-search protocol.

**Proceedings and version:** The official ECCV 2026 acceptance list confirms this title and ordered authors. The current conference status is accepted, with proceedings dates recorded separately.

**Authors.** Song Tang; Shuming Hu; Xincheng Shuai; Henghui Ding; Yu-Gang Jiang

**Dates.** First submission: 2026-07-02 · Body updated: 2026-07-02 · Formal publication year: 2026

**Contribution.** Studies active panoramic referring segmentation under restricted fields of view, using spatial-canvas memory and SFT/GRPO for search before segmentation.

**Mechanism.** Observed perspective views back-project to a fixed ERP EgoSphere with crosshairs, a 30° grid and trajectories. Qwen3-VL predicts relative camera actions/STOP, then a box. SAM3 recenters and decodes the final mask.

**Models and foundations.** Qwen3-VL-8B-Instruct LoRA r/α64, dropout .05, and SAM3. EgoSphere 1024×512, observation 1024×768 and 120°×90° FoV. Fixed-canvas size and complete trajectory costs have different scopes.

**Training and supervision.** 7420 expressions over 4971 panorama scenes with a 7:3 Train/Test split. Human SFT actions use 30° multiples; overstep/deviation trajectories are relabeled. Four 48 GB A 6000 GPUs; SFT 3 epochs/lr 2e-4/batch 16; GRPO group 8/6000 steps. GT-distance efficiency and GT-location/IoU terminal rewards are training-only.

**Complete budget.** At most 20 search steps versus 9 for heuristics. Success combines angular distance with mask IoU≥.5; AS conditions on successful episodes. Complete wall time, GPU-hours and final-alignment costs are unspecified;4.8 search steps are one part of all calls.

**Controlled results.** Full SR 75.4%, AS 4.8, SPL .57, mIoU 55.8. Zero-shot 41.6/12.4/.14/28.5→memory 56.5/8.7/.26/39.9→SFT 70.3/6.2/.40/50.7→full RL.

**Protocol and denominators.** Failed episodes receive IoU 0, so mIoU includes search failure. SPL also depends on relative shortest geodesic paths. SR requires both angle/IoU conditions; successful-only AS and all-episode costs retain different denominators.

**Output interface.** Local observations form geometric ERP memory, followed by camera actions and SAM3-aligned masks. Privileged training positions enter rewards.

**Comparative setting.** Complete-video access, VASA same-image turns and MV-GEL renderable candidate views provide different observations. Match visibility, action budgets and failure denominators before comparing memory/RL increments.

**Conditions and limitations.** Fixed-pose panoramic rotation simulates a different environment from physical translation, depth and dynamic robotics. Final alignment adds an adjustment stage. General-capability retention and long-range cross-scene memory require separate tests.

**Tasks and benchmarks.** APRS EGO/UNIQ/ALLO/MULTIHOP with targets initially outside FoV. Full-panorama and active-local access differ. The stated 7:3 split has incompletely specified scene isolation and τ.

**Relevant sections.** Main 14-page PDF §§3–5, Tables 1–4; Tables 3/4 on page 11. Main-text experiment and metric conditions are retained.

## GEAR-Seg: GEAR-Seg: A Grounded Explainable Agent for Reasoning Segmentation and Data Engine

2026-07-01 · first submission · arXiv 2026 · Read version: 2607.00544v1

[Paper](https://arxiv.org/abs/2607.00544) · [PDF](https://arxiv.org/pdf/2607.00544v1) · [Code](https://github.com/AgRoboticsResearch/GEAR-Seg) · [Body](https://arxiv.org/html/2607.00544v1) · [Venue](https://arxiv.org/abs/2607.00544)

**Task and protocol:** GEAR-131K derives 131k base QA-mask pairs from 39,017 images and expands them to over 656k pairs through 5-fold linguistic augmentation. Preserve the data-section count of 35.4k training images and experimental count of 37.4k separately with inherited source/split checks. The 2,000-pair manual error analysis samples 1,000 pairs each from GEAR and StrawDI; 78.93% denotes the DAM share of attributed StrawDI errors. Separate the approximately 34.3-second visual-cache construction cost for 60 masks on a 4090 from subsequent same-image language-query decisions.

**Authors.** Yanan Wang; Wen Li; Yibin Ying; Zhenghao Fei

**Dates.** First submission: 2026-07-01 · Body updated: 2026-07-01

**Contribution.** Separates SAM candidates, dense mask descriptions and text-only reasoning, and uses generated QA/masks to supervise student models.

**Mechanism.** SAM2 Everything plus mask NMS supplies candidates; DAM describes each mask and an LLM chooses IDs/unions for implicit queries. Image semantics can be cached across questions. A data engine combines global-VLM/local descriptions into reasoning chains and pseudo-masks.

**Models and foundations.** SAM2, DAM and DeepSeek-R1, with Qwen3-32B/Gemini3.1-Pro alternatives and LISA/YOLO students.

**Training and supervision.** The agent has no task-specific fine-tuning, while foundation supervision remains. GEAR-131K contains 39017 images and 131k base pairs, expanded through five rewrites to 656k. Filters remove masks<1/600 and LLM confidence<6/10. Students use native text/pixel supervision.

**Complete budget.** An RTX4090 image with 60 masks takes about 34.3 seconds; the SAM2 stage is 2.3 seconds/image and DAM .5 seconds/mask. Cached descriptions still require per-query LLM inference. API/total-GPU cost for generating 656k examples is unspecified.

**Controlled results.** ReasonSeg Val g/c/nc 57.5/47.5/54.0 versus fine-tuned LISA 13B56.2/62.9/52.8. On 239 images, human labels give 55.6g and pseudo-labels 51.4; expanding pseudo-labels to 1.2k images gives 57.2. Gemini raises ReasonSeg to 58.2g while LLM-Seg 48.5 trails DeepSeek 52.2.

**Protocol and denominators.** ncIoU size normalization differs from g/cIoU. Fruit mAP has a different task denominator. DAM's 78.93% in cascade analysis is the composition of StrawDI errors. Image-level data splitting and Test GT review have separately recorded conditions.

**Output interface.** Candidate masks become dense textual attributes, then LLM mask-ID selections/unions.

**Comparative setting.** Compare JiT digital twins and FastReasonSeg student distillation with separate cache amortization, online-query calls and supervision scale.

**Implementation scope.** Candidate generation, description and ID selection define the implementation; candidate recall constrains the full task.

**Conditions and limitations.** Candidate masks, complete descriptions and actual ID selection jointly determine target coverage. The body reports training-count variants of35.4k/37.4k. On ReasonSeg val, LISA-13B trained on the same239 images obtains51.4/55.6 gIoU with GEAR/human labels;1.2k generated images give57.2. Compare annotation sources and training volumes separately, checking expanded source-image provenance and val/test isolation.

**Tasks and benchmarks.** ReasonSeg Val; LLM-Seg 40k Val; GEAR-131K; three long-tail fruit-instance datasets; LISA 13B distillation.

**Relevant sections.** 2607.00544v1: §3–4; §5 Tables 1/3–7; cascade errors and efficiency §5.3.

## MV-GEL: MV-GEL: Language-Driven Multi-View Geometric Entity Localization on Meshes

2026-06-30 · first submission · ECCV 2026 (accepted) · Read version: 2606.31533v2

[Paper](https://arxiv.org/abs/2606.31533) · [PDF](https://arxiv.org/pdf/2606.31533v2) · [Code](https://github.com/kbali1297/MV-GEL) · [Body](https://arxiv.org/html/2606.31533v2) · [Venue](https://eccv.ecva.net/Conferences/2026/AcceptedPapers)

**Task and protocol:** MV-GEL evaluates 655 face and 880 edge queries within 1,535 test queries across 218 CAD meshes, using triangle-area or edge-length weights for geometric intersections/unions. Each instance has 60 candidate views. GTviews supplies the single annotated reference view aligned with the query orientation. FiLM with LISA-CAD obtains face/edge IoU of 0.501/0.284, versus 0.529/0.311 with GTviews. Ablate view ranking, CAD domain adaptation and topology-aware pixel-to-mesh lifting separately, retaining target-visibility and viewpoint information used in query construction.

**Proceedings and version:** The official ECCV 2026 acceptance list confirms this title and ordered authors. The current conference status is accepted, with proceedings dates recorded separately.

**Implementation scope:** The selected inference entry maps corrected-view filename azimuths through (360−az)%360 before back-projection, accumulates the entity union in top-K order and scores every K. Face IoU/precision/recall use triangle-area weights; edges use unique mesh-edge lengths, with empty denominators scored as 0. The back-projection helper fixes 1024×1024 images and a 30° field of view and defaults to 1 edge-mask dilation iteration; fix camera, topology and dilation settings in comparisons. ViewNMS defaults to 30° in the helper and is called at 45°. Recorded network time adds view-selection time to the full LISA batch time apportioned by view count up to K, with back-projection recorded separately; preserve this allocation convention when interpreting per-K timing.

**Authors.** Kartik Bali; Roland Aydin

**Dates.** First submission: 2026-06-30 · Body updated: 2026-07-23 · Formal publication year: 2026

**Contribution.** Uses text-conditioned view ranking and an adapted 2D segmenter to ground CAD mesh faces/edges.

**Mechanism.** GELviews ranks 60 views through CLIP dual-encoder LoRA, positional tokens, FiLM/cross-attention and a view transformer. LISA-CAD predicts pixel masks; known rendering/mesh maps lift them to faces/edges.

**Models and foundations.** LLaVA-7B/SAM-based LISA-CAD and a CLIP view ranker. Clean meshes, controlled rendering and calibration are required, with B-Rep excluded from inference inputs.

**Training and supervision.** More than 5000 ABC CAD geometries generate 54K query-mask pairs. Ranker and LISA train separately; CLIP LoRA r8/α16, 4×H100 and lr 1e-4. Complete epochs/GPU-hours are unspecified.

**Complete budget.** 60 views on a 30° grid, selecting top 1/3/5. On H100, one GEL view takes about 0.25 seconds versus 5 random views 0.6 seconds at similar face recall. Full rendering inclusion is unspecified; memory is 17 GB versus 16 GB.

**Controlled results.** FiLM top 1 face/edge IoU .501/.284 versus CLIP .305/.160 and random .196/.071; GT-view .529/.311. Vanilla LISA with FiLM gives .293/.046, showing a separate domain-adaptation contribution.

**Protocol and denominators.** Query captions include GT best-visible-view hints. GT-view is a candidate-limited oracle. Top3 ViewNMS face .372 trails .419 without NMS, so nearby alternatives can help.

**Output interface.** Text ranks candidate views;2D masks map to mesh entities using known geometry.

**Comparative setting.** HAMMER has different input priors and affordance outputs. Like Rea2Seg, MV-GEL has candidate ceilings; GT-view/best-top 3 are diagnostic interfaces.

**Conditions and limitations.** Reaching 95% of oracle F1 characterizes the tested view setting. Directional caption hints, clean meshes and thin-edge projection constrain transfer. Complete rendering/candidate-construction costs remain a separate accounting component.

**Tasks and benchmarks.** 218 meshes and 1535 queries:655 faces plus 880 edges. Face IoU is area-weighted and edge IoU length-weighted.

**Relevant sections.** §3–4, Tables 1–2 and Figures 5–6; main-text view/adaptation ablations.

## CCRC: CCRC: A Change-Aware Captioning and Reasoning Chain for Image Change Captioning and Segmentation

2026-06-27 · first submission · arXiv 2026 · Read version: 2606.28724v1

[Paper](https://arxiv.org/abs/2606.28724) · [PDF](https://arxiv.org/pdf/2606.28724v1) · [Project](https://github.com/user-jinhong/CCRC) · [Body](https://arxiv.org/html/2606.28724v1) · [Venue](https://arxiv.org/abs/2606.28724)

**Task and protocol:** CCRC ICCS takes an aligned image pair and outputs a change caption, segmentability flag and changed-region mask. CLEVR-Change has 39,803 segmentable plus 39,803 remaining samples, totaling 79,606; Image-Editing-Request has 2,046/1,893, totaling 3,939. Correct empty targets receive gIoU 1 and leave cIoU accumulation; false-mask area enters the cIoU denominator. LISA/CoReS use fewer than 50 foreground pixels to detect emptiness, while CCRC controls output through its SF flag. Jointly report empty-target decisions and pixel overlap, with proceedings year, platform-online date and arXiv date separate.

**Implementation scope:** The author Project links CLEVR-Change segmentation results and the paper protocol. The proceedings volume is ECAI 2025; the publisher platform lists 2026-08-25 online, and the arXiv first submission is 2026-06-27. These dates describe conference identity, platform metadata and preprint chronology separately.

**Authors.** Jinhong Hu; Xiaoping Wang; Shuyin Huang; Guojin Zhong; Kaitai Liu; Kai Lu

**Dates.** First submission: 2026-06-27 · Body updated: 2026-06-27

**Contribution.** Separates two-image change descriptions and pixel localization into semantic/segmentation chains, using a segmentability flag for nonlocalizable changes.

**Mechanism.** LLaVA first emits SF/descriptions. YSF adds LOC/SEG; LOC prompts coarse SAM masks, then mask encoding and cross-image region pooling update SEG for refinement. NSF skips masks for unchanged or nonlocal changes such as global brightness.

**Models and foundations.** LLaVA1.5/Vicuna-7B, CLIP-L336 and SAM ViT-H. Single-layer intra/inter change attention uses 256 dimensions/8 heads; change attention and CATRefiner add spatial evidence.

**Training and supervision.** Language LoRA and new fusion modules train from initialization. SAM image/prompt encoders are fixed, projector/decoder trainable. Final-mask Dice .5+CE 2 and overall text/segmentation weights .5 each. Positive/negative in-context examples include GT captions.

**Complete budget.** Complete epochs, batch, learning rates, GPU-hours and latency are unspecified. The base ablation describes direct segmentation-encoder training, with an update-scope difference from the main method.

**Controlled results.** CLEVR g/c 54.4/48.7; IER 54.7/49.1. IER base 50.8/45.3→CCC 51.2/46.1→ICL 51.4/46.3→fusion 52.1/46.7→CCS 54.2/48.3→refiner 54.7/49.1. Caption CIDEr 139.4/55.8 is separate.

**Protocol and denominators.** Correct empty outputs receive gIoU 1 and leave cIoU; erroneous masks get g 0 and contribute area to c. LISA/CoReS use an empty threshold below 50 foreground pixels, while this method uses SF. Nearly half the data are nonsegmentable, so empty decisions affect aggregate gIoU.

**Output interface.** Change captions/SF gate LOC coarse masks, mask prompts and cross-image SEG refinement.

**Comparative setting.** MTRS segments language-specified changes. For R2-Seg/MedPixel rejection comparisons, match emptiness, positive/negative prevalence and complete output units.

**Conditions and limitations.** Independent flag rejection, true-positive costs and explanation-causality controls are unspecified. Structured text/attention and faithful explanations are separate outcomes. Two-chain computation and GT annotation scope remain additional conditions.

**Tasks and benchmarks.** CLEVR-Change has 39803 segmentable/39803 nonsegmentable cases, total 79606. Image-Editing-Request has 2046/1893, total 3939. Splits and original-image grouping are incompletely specified; text/pixel metrics remain separate.

**Relevant sections.** §3–5, Tables 1–4: segmentability, two-image coarse/fine masks and incremental ablations.

## PAYN: Position Is All You Need: A Free Lunch Token Compression Strategy for MLLM-based Referring Expression Segmentation

2026-06-26 · first submission · arXiv 2026 · Read version: 2608.26142v1

[Paper](https://arxiv.org/abs/2608.26142) · [PDF](https://arxiv.org/pdf/2608.26142v1) · [Code](https://github.com/YuhanLiu231/PAYN) · [Body](https://arxiv.org/html/2608.26142v1) · [Venue](https://arxiv.org/abs/2608.26142)

**Task and protocol:** PAYN preserves selected visual-token position indices and shifts subsequent instruction/output positions accordingly. Interpret position-based selection separately from semantic propagation in the visual encoder. Under the source-table single-A6000 TestA setting, Text4Seg goes from 576 to 192 tokens and 11:18:42 to 8:06:35, a 1.39-fold speedup; InstructSeg goes from 729 to 72 tokens and 28:12 to 19:38, a 1.44-fold speedup. Compare each backbone with its own baseline and read tiny-object results at actual token budgets. The official arXiv page gives submission date 2026-06-26 and an author comment reporting ICML 2026 acceptance. Date ordering follows that page; author reporting and formal conference confirmation remain separate.

**Implementation scope:** The selected call path samples positions on a 24×24 grid of 576 patches, with defaults of 192 retained patches and phase 0. Checkerboard selection uses integer-stride modulo; FPS starts randomly, selects farthest spatial coordinates and sorts the indices. The vision layer retains CLS, the projection path handles CLS according to configuration, and retained_indices are passed into the language model. Match actual retained counts, original indices and text-offset settings across compression ratios.

**Authors.** Yuhan Liu; Yixiong Zou; Yuhua Li; Ruixuan Li

**Dates.** First submission: 2026-06-26 · Body updated: 2026-06-26

**Contribution.** Studies spatial distortion under visual-token compression, using spatially uniform selection and original position IDs for referring-segmentation quality/compute tradeoffs.

**Mechanism.** After visual encoding, checkerboard or spatial FPS retains dispersed tokens and their original position IDs, shifting following text positions accordingly. Selection uses geometry while existing encoder semantics and RES parameters remain.

**Models and foundations.** Text4Seg/LLaVA1.5-7B, InstructSeg/Mipha-3B and DeepSeekVL-7B tests; each backbone retains its text/embedding-mask output and pixel decoder.

**Training and supervision.** Adds no task training/calibration while retaining pretrained-backbone costs. Spatial perturbations test local-position sensitivity; aggregate curves alone leave semantic/target-transform matching as a separate control.

**Complete budget.** One A 6000, complete RefCOCO TestA runtime:Text4Seg576→192 tokens, 11:18:42→8:06:35, about 1.39×; InstructSeg 729→72 tokens, 28:12→19:38, about 1.44×. The 90% visual-token reduction has a different scope from whole-system latency reduction.

**Controlled results.** Text4Seg mean 74.9→192-token 66.4, retaining 88.6% quality. InstructSeg 81.9→145-token 77.7 or 72-token 71.7. At 192 tokens, removing position IDs changes 66.4→10.2; checkerboard 66.4 exceeds random 60.8.

**Protocol and denominators.** Position-only describes selection criteria; encoders still supply semantics and neighboring information. Pre-encoder compression drops to 9.9. Quality-retention ratios and absolute percentage-point gains are different quantities.

**Output interface.** Retained visual tokens keep spatial positions before native RES execution; input compression is separate from think/mask-code compression.

**Comparative setting.** VisHarness visual history, MedUP region codes and LIRSeg latents compress different input/output/reasoning units. Compare complete wall time and quality loss.

**Conditions and limitations.** Single-patch small targets can be lost at low budgets. Transfer across MLLMs/dense tasks requires its own evaluation. Backbones have different original speeds and output lengths.

**Tasks and benchmarks.** Eight RefCOCO/+/g splits averaged in cIoU. MME/ScienceQA/TextVQA diagnose positional perturbations, with general-capability retention a separate scope.

**Relevant sections.** §3–5, Tables 1–9 and small-target/failure analysis; matched-token original-position controls and pre/post-encoder comparisons.

## Rea2Seg: Reason Twice: Segmentation via Candidate Discovery and Comparative Reasoning

2026-06-08 · first submission · arXiv 2026 · Read version: 2606.09303v1

[Paper](https://arxiv.org/abs/2606.09303) · [PDF](https://arxiv.org/pdf/2606.09303v1) · [Body](https://arxiv.org/html/2606.09303v1) · [Venue](https://arxiv.org/abs/2606.09303)

**Task and protocol:** Rea2Seg SGDR contains 1,190 evaluation samples: 279 discriminative, 396 geometric, 270 spatial and 245 multi-step. Groupwise predicted IoUs rank candidate masks; selection scores are estimates, with candidate oracles reported separately. The 8B evaluator ablation scores 54.6/55.7 gIoU and 48.2/46.7 cIoU with/without CoT on SGDR, yielding different rankings across aggregations. Preserve the main/candidate-ablation value 56.6 gIoU and evaluator-ablation value 54.6 as separate source-table entries. Match candidate composition, evaluator, training data and CoT budget for comparisons.

**Authors.** Xinyan Gao; Haoran Hao; Xiangyu Yue

**Dates.** First submission: 2026-06-08 · Body updated: 2026-06-08

**Contribution.** Expands mask candidates through attention/semantic diversity and uses a multimodal evaluator to rank estimated candidate IoU.

**Mechanism.** LLaVA/SAM or Qwen2.5-VL/LENS plus original SAM2 generates masks. Attention top 50 becomes 30 logit-selected points for 9 AMG candidates; semantic-graph k-core adds 3 and original outputs 3, up to 15. InternVL3-8B scores autoregressive groups of 5 before ranking.

**Models and foundations.** A generator plus an extra 8B evaluator. LLaVA has a two-layer MLP; Qwen uses attention from the first of 64 LENS query tokens. The fixed SAM is one part of a trained system.

**Training and supervision.** LLaVA trains 14 epochs/about 25 hours on one A 800, batch 16/accumulation 6/lr 3e-4, with referring/semantic/ReasonSeg/VQA mixtures. Evaluator LoRA r128 uses two-stage pretraining followed by about 16K complex reasoning/CoT examples. Main thresholds are fixed across datasets.

**Complete budget.** Up to 15 candidates require repeated groups of 5 evaluations, plus evaluator training/inference. Complete training GPU-hours and end-to-end latency are unspecified. Compare the complete budget separately from the 3B generator.

**Controlled results.** Qwen Top1 SGDR 56.6g/48.2c versus best-of-Top3 64.5/55.2. ReasonSeg Test Top1 62.1g/62.3c versus best-of-Top3 66.6/65.5. Best-of-Top3 uses GT selection and represents a candidate ceiling.

**Protocol and denominators.** LLaVA AMG IoU/stability .88/.9; Qwen .8/.88; semantic τ .8/.7. SGDR main 56.6g and ablation 54.6g use incompletely aligned reported settings. Removing CoT gives 55.7g above 54.6 while c is lower.

**Output interface.** Attention/graph candidates pass to 8B group evaluation and deployed Top1 ranking; oracle best-of 3 has a different selection rule.

**Comparative setting.** Match Objev candidate recall, same-box distinguishability and multimodel costs. MV-GEL ranks views rather than masks; oracle ceilings remain diagnostic.

**Conditions and limitations.** Ranking acts within candidate coverage. Predicted evaluator IoU and GT IoU are distinct inputs. Main/ablation conditions and Top3 oracle selection remain explicit; the extra 8B evaluator has separate computation from the 3B generator.

**Tasks and benchmarks.** SGDR 1190=279 discrimination+396 geometry+270 spatial+245 multistep cases. ReasonSeg Val/Test are separate; training includes ReasonSeg.

**Relevant sections.** §3–5 and built-in Appendix B: AMG thresholds, groups of 5, LENS checkpoint, main tables and CoT ablations.

## VideoSEG-O3: VideoSEG-O3: A Multi-turn Reinforcement Learning Framework for Reasoning Video Object Segmentation

2026-06-05 · first submission · ICML 2026 · Read version: 2606.06819v1

[Paper](https://arxiv.org/abs/2606.06819) · [PDF](https://arxiv.org/pdf/2606.06819v1) · [Code](https://github.com/Dmmm1997/VideoSEG-O3) · [Body](https://arxiv.org/html/2606.06819v1) · [Venue](https://proceedings.mlr.press/v306/dai26j.html)

**Task and protocol:** VideoSEG-O3 inference allows at most 3 turns and 20 sampled frames. Spatial sampling uses 8 frames versus 5 in RL training, an increase of 3, and spatial max-pixel budget grows from 128×28×28 to 256×28×28. Progressive reward compares current keyframe IoU with the previous best: gains above 0.1 use min(10×(gain−0.05),2.0), while gains between 0.05 and 0.1 receive 0.5. Separate added evidence-acquisition budgets, keyframe quality and final whole-video propagation quality, retaining the distinction between main-text probability notation and selected-source negative-BCE calibration.

**Proceedings and version:** The formal record is ICML 2026, PMLR volume 306, pages 22590–22616. Proceedings metadata gives the conference range 2026-07-06 to 2026-07-11; the read preprint v1 is dated 2026-06-05. Record conference ranges separately from individual-paper publication dates.

**Implementation scope:** The released RL entry uses Qwen3VLGRPOTrainer. With use_mask_logps enabled, the active helper bilinearly resizes keyframe forward/rollout masks to 32×32, binarizes rollout masks at >0.5 and averages negative BCE per target. Matching mask/SEG counts enable addition to the corresponding token log-probabilities. Rewards are grouped; the ordinary branch divides by group standard deviation plus 1e-4, while fullkimi centers rewards. Record the switch, keyframe-mask semantics, group size and auxiliary segmentation paths for comparisons.

**Authors.** Ming Dai; Sen Yang; Boqiang Duan; Boyuan Tong; Jiedong Zhuang; Wankou Yang; Jingdong Wang

**Dates.** First submission: 2026-06-05 · Body updated: 2026-06-05 · Formal publication year: 2026

**Contribution.** Requests temporal intervals/high-resolution keyframes over multiple turns and adds mask-confidence feedback to the SEG-position GRPO surrogate alongside pixel supervision.

**Mechanism.** Starts with low-resolution whole-video context, selects intervals/keyframes and terminates with answer/SEG. SEG text log-probabilities receive a replay-confidence term from rollout binary masks, allowing RL gradients into the decoder. Spatial/keyframe GT segmentation losses remain. Rewards combine format, time, mask quality and improvement over historical-best IoU. Equation 4 adds the current-minus-old mask log-score only at [SEG] positions to the text log-ratio. Replay uses the rollout binary mask; the prose describes a spatial mean of negative pixel BCE. Equation 3 labels the quantity P_mask while Eqs. 2/4 use log P_mask, so verify the reduction and exponent convention for reproduction.

**Models and foundations.** Qwen3-VL-2B/4B plus SAM2, with SEG-hidden-state mask decoding.

**Training and supervision.** Three stages:multitask SFT, 6K VTS-CoT cold-start and GRPO. SFT includes VideoQA100K, TimeLens100K, RES 56K, GCG214K and video data. VTS-CoT uses ReVOS/MeViS/Long-RVOS with large Qwen3VL teachers and GT-mask checks. RL uses difficult ReVOS/MeViS cases.

**Complete budget.** 8×H20. SFT/CoT LoRA r128 and 8192-token sequences; RL fully updates MLLM/SAM2 decoder, group 4, 1000 steps, about 24 hours for 4B/16 hours for 2B. Inference permits 3 rounds, 20 sampled frames and 8 spatial frames; spatial resolution doubles from RL training.

**Controlled results.** Table 4 CoT→RL six-dataset mean J&F 57.07→60.29, with mean turns 2.79→2.23. Table 2 4B ReVOS overall 67.7 and ReasonVOS 62.9 J&F.

**Protocol and denominators.** Turns acquire finer visual evidence; IBISAgent mask-overlay click correction is a different feedback interface. Initial complete-video context and keyframe propagation provide offline access. Table 4 gives the explicit overall comparison; Table 5's task/column correspondence remains ambiguous for component attribution.

**Output interface.** Global context supports multi-turn interval/keyframe selection and SEG/SAM2 execution, with RL calibration plus pixel supervision.

**Comparative setting.** Account separately for complete-video access, resolution, teachers/GT and decoder updates when comparing RL or turn-count changes.

**Conditions and limitations.** CoT changes Ref-SAV 51.97→50.11. Fewer turns and complete latency have separate costs. The body calls the mask term mean log-likelihood while Equation 3 uses spatially averaged probability; retain the author's calibration formulation without assuming a standard normalized joint policy.

**Tasks and benchmarks.** MeViS Val/val_u, Ref-YTVOS, Ref-DAVIS17, Ref-SAV, Long-RVOS and ReVOS; out-of-domain ReasonVOS/GroundMoRe.

**Relevant sections.** §3.1–3.4, Equations 1–8; §4 Tables 1–5; Appendix A Tables 6–9, B data generation, C rewards and E Table 14.

## MTRS: An Open-Source Benchmark and Baseline for Multi-temporal Referring Segmentation

2026-05-31 · first submission · arXiv 2026 · Read version: 2606.00987v1

[Paper](https://arxiv.org/abs/2606.00987) · [PDF](https://arxiv.org/pdf/2606.00987v1) · [Body](https://arxiv.org/html/2606.00987v1) · [Venue](https://arxiv.org/abs/2606.00987)

**Task and protocol:** MTRefSeg-21K contains 9,521 bi-temporal image pairs and 20,924 expressions: train has 5,646 pairs/12,438 expressions and val has 3,875 pairs/8,486 expressions. NS has 1,396 pairs/4,654 expressions; RS has 8,125 pairs/16,270 expressions. Preserve paired-image units separately from expression counts. MTRefSeg-R1 first pretrains on approximately 20K bi-temporal image pairs with binary change masks, then fine-tunes with language conditioning. Separate pretraining supervision, within-domain evaluation and cross-domain transfer, retaining each method protocol in the combined cIoU/oIoU column.

**Authors.** Bingyu Li; Da Zhang; Tao Huo; Zhiyuan Zhao; Junyu Gao; Xuelong Li

**Dates.** First submission: 2026-05-31 · Body updated: 2026-05-31

**Contribution.** Introduces language-referred change segmentation and MTRefSeg-21K, with a two-stage change-aware MTRefSeg-R1 baseline.

**Mechanism.** Shared four-scale Swin-B features combine signed/absolute differences, global gates and residual context. Phi-1.5 emits SEG queries for pixel/mask decoding. R1 is the method name; training uses supervised objectives.

**Models and foundations.** Swin-B plus Phi-1.5 and a dedicated change-aware pixel decoder; traditional BERT/CLIP segmentation and adapted LVLM baselines retain separate architectures.

**Training and supervision.** About 20K bitemporal vision-only change masks pretrain the model before full multimodal MTRefSeg-21K fine-tuning. Losses combine language/classification CE and masks/Dice. CRAFT-Agent supplies initial masks, iterative refinement and expression rewriting; manual-review scale is unspecified.

**Complete budget.** LoRA r8/16/32/64 and full tuning are separate controls. Complete epochs, hardware, GPU-hours and inference costs are unspecified. Added 20K pretraining and full updates differ from small-LoRA budgets.

**Controlled results.** Three-setting mean mIoU 65.68/Pr@50 71.65. Train→Val 68.24, NS→NS 59.87, RS→RS 68.92. NS trails GSVA-7B61.55/FIANet 61.32. Concat-conv ablation 68.90/68.45 exceeds selected change-aware 68.24/67.82.

**Protocol and denominators.** Mean averages Train→Val, NS→NS and RS→RS configurations. NS→NS/RS→RS are within-domain settings. Combined cIoU/oIoU columns have insufficient aggregation detail for cross-study ranking.

**Output interface.** Bitemporal difference memory and SEG queries produce language-specified change masks.

**Comparative setting.** CCRC also describes change/segmentability, and PanoSeeker actively observes views. Complete paired images, query conditions and acquired viewpoints define different information budgets.

**Conditions and limitations.** The selected fusion has table-level counterexamples. Full tuning exceeds LoRA-r64 by 3.79mIoU while changing update capacity. Attention and architectural adaptation supply different evidence from independently measured reasoning/general-VQA retention.

**Tasks and benchmarks.** 9521 image pairs/20924 expressions:Train 5646/12438, Val 3875/8486. NS 1396 pairs/4654 expressions; RS 8125/16270, with buildings about 64.89% in RS. Uses two time points.

**Relevant sections.** §§III–V, Tables IV–X: change fusion, pretraining, update capacity and NS/RS results; main-text scope.

## FlowSeg: FlowSeg: Dynamic Semantic Guidance for LLM-Conditioned Segmentation

2026-05-28 · first submission · ICML 2026 · Read version: 2605.29461v1

[Paper](https://arxiv.org/abs/2605.29461) · [PDF](https://arxiv.org/pdf/2605.29461v1) · [Body](https://arxiv.org/html/2605.29461v1) · [Venue](https://proceedings.mlr.press/v306/zhang26bb.html) · [Project](https://zkzhang98.github.io/FlowSeg_page)

**Task and protocol:** FlowSeg jointly trains language CE and segmentation objectives; the pixel branch uses Hungarian matching, classification and mask/Dice supervision. Its first Table 6 failure subset lists FlowSeg values 42.9, 46.1 and 51.7, with equal-domain mean 46.9. The printed Avg is 49.2, with aggregation weights retained as an unspecified condition. The printed Avg differs from 4.6 by 44.6 percentage points. Evaluate GT-selected candidate references, failure-subset gains and gBIoU/cBIoU boundary improvements separately, retaining the original validation-unit condition.

**Authors.** Zekang Zhang; Guangyu Gao; Youyun Tang; ChengJing Wu; Xiaochao Qu; Chi Harold Liu; Jianbo Jiao; Yunchao Wei; Luoqi Liu; Ting Liu

**Dates.** First submission: 2026-05-28 · Body updated: 2026-05-28

**Contribution.** Continuously updates language conditions and candidate queries within the mask decoder to reduce semantic target-selection errors.

**Mechanism.** Phrase hidden states and SEG states are projected separately; SEG initializes queries. Each layer follows visual cross-attention with semantic cross-attention/gated fusion, and conditions attend back to updated queries. Final mask-condition matching selects outputs. BAR refines uncertain boundaries; Hungarian/CE/BCE/Dice deep supervision combines with language CE.

**Models and foundations.** Qwen 3-4B, SigLIP2-so400m, SAM-ViT-L pixel encoder and Mask2Former with 200 queries.

**Training and supervision.** Segmenter 36 epochs→vision-language alignment 1 epoch→joint 2 epochs. Uses 8×H20, per-GPU batch 8 and lr 4e-5, with RefCOCO/+/g and ReasonSeg. Complete pretraining provenance is unspecified.

**Complete budget.** Matched complete-pipeline timing on 10268 RefCOCO-Val cases changes 307.20→311.48 ms, +4.28 ms/+1.39%. Total parameters change 4816.7→4822.6M and segmenter 328.9→334.8M. The 5.93M figure concerns additions rather than the whole model.

**Controlled results.** Matched-backbone RES mean c 82.4→SR 82.9→bidirectional 83.9→BAR 84.2. Parameter-matched visual-attention 85.1/78.5/84.3 trails semantic 85.8/80.2/86.5. ReasonSeg Test g/c 60.5/54.7; both candidate oracles are about 91%. In v1 Table 8, epsilon=1.0 denotes no BAR. The selected epsilon=0.1 changes RefCOCO/+/g gBIoU from 70.6/67.4/72.0 to 72.2/68.1/73.5 and cBIoU from 67.8/63.0/68.7 to 70.0/64.1/70.4. At epsilon=0.15, RefCOCO+ gBIoU also reaches 68.1, while cBIoU is 63.7. These are validation-set boundary metrics.

**Protocol and denominators.** Table 6 prints Avg 4.6→49.2, a 44.6 percentage-point difference. Its three FlowSeg columns 42.9/46.1/51.7 have equal-domain mean 46.9; Avg aggregation is unspecified, so preserve the source-table entries separately. Table 5 GT-selected candidate references diagnose generation/selection bottlenecks. Measure failure-subset IoU gains and rescued-example proportions separately.

**Output interface.** Phrase/SEG conditions and mask queries exchange semantics inside the decoder, followed by mask selection/BAR.

**Comparative setting.** SPIRE returns visual feedback to the MLLM; FlowSeg updates conditions inside the decoder. Similar oracle scores support a selection comparison while complete candidate distributions remain a separate control.

**Conditions and limitations.** The reported ReasonSeg-Val count 340 requires its own image/query unit, distinct from common 200-image protocols. Language CE and attention visualizations supply different evidence from general-capability retention or reasoning fidelity.

**Tasks and benchmarks.** RES cIoU; ReasonSeg Test g/c; boundary gBIoU/cBIoU; additional COCO-panoptic evaluation.

**Relevant sections.** 2605.29461v1: §3–4, Tables 2–7; built-in A.2, Tables 9/11–12.

## VisHarness: Train the Agent, Not the Expert: Learning to Harness Heterogeneous Experts for Multi-Turn Visual Reasoning

2026-05-28 · first submission · NeurIPS 2026 (accepted) · Read version: 2605.29894v2

[Paper](https://arxiv.org/abs/2605.29894) · [PDF](https://arxiv.org/pdf/2605.29894v2) · [Code](https://github.com/fyw1999/VisHarness) · [Body](https://arxiv.org/html/2605.29894v2) · [Venue](https://neurips.cc/virtual/2026/poster/148210)

**Task and protocol:** VisHarness replaces old visual feedback with textual placeholders, retains the latest visual feedback and full textual history, and constructs GRPO training samples from each turn actual context. On the GRES validation subset, visual tokens per trajectory fall from 4,608.37 to 1,080.70 and peak active KV per GPU from 7.66 to 5.05 GiB; gIoU changes from 56.24 to 55.82 and cIoU from 55.76 to 56.32. Stabilization near 6 GRES turns and 8 counting turns belongs to the respective interaction ablations. Separate cache savings, completion rates, tool calls and the selected launch-entry configuration of 12 turns/0.2.

**Implementation scope:** The selected release script overrides YAML defaults of 10 turns and reward-standard-deviation threshold 0.3 with 12 turns and 0.2, enabling equal trajectory weighting; distinguish bare configuration from the script entry. Segmentation reward unions masks and returns 8IoU−3 over valid regions; null targets require a finished, valid explicit empty result. Trajectory advantages are centered and normalized within prompt groups, then trajectory weights depend on trainable turn counts. Local errors use mutually exclusive precedence of truncation, format and arguments, with default costs 0.5/0.2/0.2; per_event_floor constrains effective advantages by the negative cost. Step cost defaults off. Offline ReasonSeg iterates the full manifest, retaining missing predictions in the denominator; null-target gIoU assigns 1 to explicit empty predictions and reports N_acc separately.

**Authors.** Yaowu Fan; Tao Han; Dazhao Du; Andy Jin-Hua Ma; Jia Wan

**Dates.** First submission: 2026-05-28 · Body updated: 2026-10-29

**Contribution.** Trains segmentation/counting tool policies through SFT and multiturn GRPO over fixed visual experts, using text placeholders to bound visual-history costs.

**Mechanism.** Six tools include Molmo2-4B point grounding, SAM3 text/point boxes and masks, RealESRGAN, and patch splitting/merging. Only latest visual feedback remains; older images become text placeholders. Per-turn samples reflect actual contexts and share trajectory advantages. Mask reward is 8IoU−3, with multitarget masks unioned first.

**Models and foundations.** Qwen3VL8B-Thinking agent with independently scheduled fixed expert services.

**Training and supervision.** 4499 seeds=1600 gRefCOCO+2660 REC8K+239 ReasonSeg. KimiK2.5 and failure-case Qwen 3.5-397B produce 3033 filtered trajectories/13323 turn samples. Full-agent SFT 1 epoch then GRPO 1 epoch, 8 pairs×8 rollouts, filtering groups with reward std>.2.

**Complete budget.** Policy uses 8×A100 with 80 GB each; experts use another 4×A100 with 80 GB. SFT 2.7 hours/RL 90.4 hours include validation. Up to 12 turns can process multiple images. Visual-token/KV reductions are separate from complete FLOPs/latency.

**Controlled results.** ReasonSeg Test 73.8g/71.8c; Val c decreases SFT 62.7→joint 62.1. GRES visual tokens 4608.37→1080.70 and KV 7.66→5.05 GiB; g 56.24→55.82 while c 55.76→56.32. GRES/counting stabilize around 6/8 turns.

**Protocol and denominators.** The 0.76% figure covers only gRefCOCO's share, with expert pretraining and other seeds separately included. Main-model SFT distills teacher trajectories; RL-only is a distinct setting. Terminal union IoU measures coverage rather than instance splitting/overlap identity.

**Output interface.** Image/text states select expert tools/arguments, receive visible feedback and manage visual-history storage.

**Comparative setting.** Align RSAgent learned SAM actions and Refer-Agent fixed search through total expert resources, terminal rewards, matched turn budgets and retained evidence. Table 5 toggles dynamic visual memory archiving. GRES gIoU/cIoU changes 56.24/55.76→55.82/56.32, mean visual tokens per trajectory 4608.37→1080.70, peak active KV cache per GPU 7.66→5.05 GiB. REC-8K MAE/RMSE changes 7.97/16.27→7.84/15.81, tokens 15253.19→4136.22 and KV 22.03→10.16 GiB. Token averages and peak memory are distinct; GRES gIoU falls slightly.

**Conditions and limitations.** Replacing old visual observations can lose detail. Nonrandom validation and reward filtering influence selection. ReasonSeg rewards ignore designated regions; zero-target (n=0) counting uses a separate branch. Shared trajectory rewards across turn tokens and independently verified process steps are different supervision levels. The official NeurIPS 2026 poster confirms the title. Its byline is recorded as displayed; the differing manuscript name remains unverified.

**Tasks and benchmarks.** gRefCOCO, ReasonSeg and REC8K. Dense200 is held out from its SFT/RL for transfer;300 nonrandom validation cases select checkpoints.

**Relevant sections.** 2605.29894v2: §3–5, Tables 1–5; built-in A.2–A.4/C and fixed-commit reward-function locations.

## MedVol-R1: MedVol-R1: Reward-Driven Evidence Grounding for Volumetric Reasoning Segmentation

2026-05-26 · first submission · arXiv 2026 · Read version: 2605.26621v1

[Paper](https://arxiv.org/abs/2605.26621) · [PDF](https://arxiv.org/pdf/2605.26621v1) · [Code](https://github.com/AdvancingEther/MedVol-R1) · [Body](https://arxiv.org/html/2605.26621v1) · [Venue](https://arxiv.org/abs/2605.26621v1)

**Task and protocol:** MedVol-R1 maps a CT volume and implicit query to a voxel mask by predicting an axial key slice and 2D boxes before frozen MedSAM2 propagation. Rewards use GT foreground-area ratios, Hungarian box IoU and neighborhood Dice. Default Δ=5 denotes up to 5 neighboring slices on each side. AbdomenCT-1K SFT/full DSC is 85.52/89.86; removing spatial reward gives 87.58. The Δ ablation uses CT-ORG and KiTS23 queries receive additional paraphrasing. Separate local reward windows, whole-volume testing and external clinical validation.

**Authors.** Zichun Wang; Hairong Shi; Bingzheng Wei; Yan Xu∗\*; Zihua Wang∗\*

**Dates.** First submission: 2026-05-26 · Body updated: 2026-05-26

**Contribution.** Uses key axial slices and boxes as inspectable evidence anchors, training an LVLM to select them before fixed MedSAM2 propagates volumetric masks.

**Mechanism.** 64 indexed axial slices feed the LVLM, which outputs key-slice/2D-box lists. GRPO combines format, GT-foreground-area visibility, Hungarian box IoU and Dice after local±Δ-slice propagation against GT. Local propagation quality supplies supervised accuracy information.

**Models and foundations.** Qwen 3-VL-4B plus fixed MedSAM2 slice-memory propagation.

**Training and supervision.** SFT 1 epoch with LoRA r128/all-linear; key-slice labels sample GT-area Top-K visible slices. GRPO 3 epochs/group 4, β0.01, learning rates 2e-5/2e-6, AdamW and warmup 0.1. Voxel GT supplies slice/box labels and rewards despite the absence of annotated CoT.

**Complete budget.** Uniform 64 slices per volume at 256²; RTX A 6000, bfloat16 and gradient checkpointing. Per-GPU batches 2/1, max generation 256. Every RL rollout also propagates through MedSAM2 locally. Full training-device count, wall time and realized costs are unspecified.

**Controlled results.** Table 1 SFT→SFT+RL DSC:AbdomenCT-1K85.52→89.86, CT-ORG 83.23→85.43, KiTS23 36.21→45.46. Table 2 removes spatial/cross-slice rewards for 87.58/88.61 versus full 89.86; RL without SFT fails to converge. CT-ORG Δ=2/5/10/15 gives 84.41/85.43/85.16/83.99 DSC.

**Protocol and denominators.** Voxel DSC/IoU, point-cloud scene gIoU and video J&F have distinct units. KiTS23 changes both anatomy/lesions and query rewriting; matched original/rewritten queries on identical cases would separate those factors.

**Output interface.** Volume slices produce key slices/boxes before fixed MedSAM2 builds 3D masks.

**Comparative setting.** R2S point-cloud features/two-stage priors and offline-video keyframe propagation use different inputs. Record GT rewards and foundation-model training budgets separately.

**Conditions and limitations.** Larger propagation windows have task-dependent effects; complete KiTS23 DSC remains 45.46. Inspectable anchors, correct CoT and clinical outcomes are separate evaluations. Patient/center deduplication, confidence intervals and full-resolution costs remain distinct protocol conditions.

**Tasks and benchmarks.** M3D-Seg AbdomenCT-1K, CT-ORG and KiTS23; KiTS23 Test queries additionally rewrite attributes/spatial relations.

**Relevant sections.** §2.3–2.5 evidence anchors/four rewards; §3.1–3.4, Tables 1–2;2605.26621v1.

## InstructSAM: InstructSAM: Segment Any Instance with Any Instructions

2026-05-25 · first submission · arXiv 2026 · Read version: 2605.26102v2

[Paper](https://arxiv.org/abs/2605.26102) · [PDF](https://arxiv.org/pdf/2605.26102v2) · [Code](https://github.com/DCDmllm/InstructSAM) · [Body](https://arxiv.org/html/2605.26102v2) · [Venue](https://arxiv.org/abs/2605.26102)

**Task and protocol:** InstructSAM Inst2Seg training contains 100K images/500K QA pairs; testing contains 986 images/3,328 instructions. Measure instance mAP and union-mask IoU separately. Query counts 10/50/200 take 1.1/1.4/2.1 seconds with overall mAP 31.5/31.3/31.1, showing that expansion mainly adds latency under this data distribution. Preserve ReasonSeg val 65.0 cIoU in the main recipe separately from data-engine-table 63.0 cIoU/61.8 gIoU, together with inherited main/appendix LoRA ranks and selected-source thresholded-set evaluation.

**Implementation scope:** The selected implementation combines BCE, Dice and classification costs for Hungarian matching. Matched queries receive mask-Dice score targets with a 0.1 floor, and unmatched queries receive 0. Segmentation BCE/Dice are normalized by matched-mask counts and classification by object-group counts. Training-entry weights are BCE 2/Dice 0.5/classification 1, with the SAM3 image encoder under no_grad. ReasonSeg evaluation keeps candidates at scores strictly>0.3, resizes mask logits bilinearly, thresholds at>0 and unions masks, excluding GT ignore regions; empty-union IoU is 0. The demo exports the highest-scoring slot per object, so compare demo exports and thresholded-set evaluation under their respective protocols. The Stage2 script explicitly enables LoRA; retain the paper rank 256/64 specifications separately.

**Authors.** Yuqian Yuan; Wentong Li; Zhaocheng Li; Yutong Lin; Juncheng Li; Siliang Tang; Jun Xiao; Yueting Zhuang; Wenqiao Zhang

**Dates.** First submission: 2026-05-25 · Body updated: 2026-05-31

**Contribution.** Uses parallel learned queries and instance-level matching to distinguish single-target, multitarget and absent-target instruction segmentation.

**Mechanism.** Qwen 3-VL expands K parallel queries after mask_start. Queries attend bidirectionally and to context. Queries and generated auxiliary phrases project separately into SAM3 detection/decoding, with Hungarian mask BCE/Dice and presence supervision.

**Models and foundations.** Qwen 3-VL-2B plus SAM3; SAM3 vision stays fixed while MLLM vision/projection train. Phrase generation remains autoregressive before parallel queries.

**Training and supervision.** Two stages use 2.5M/0.5M examples, 1 epoch each, batches 128/64. Inst2Seg Train has 100K images/500K QA generated from Gemini3 Flash boxes and SAM2 masks;986 images/3328 Test instructions are human-reviewed. Body LoRA r256 conflicts with Appendix A r64.

**Complete budget.** K=10/50/200 takes 1.1/1.4/2.1 seconds with AP 31.5/31.3/31.1. SAM3 Agent with the same 2B language size reports 29.6 seconds, under incompletely matched training/hardware conditions.

**Controlled results.** Inst2Seg overall 31.5 AP/60.4 gIoU, single-target 52.6/66.8, multitarget 22.2/44.0. Agent overall 29.7/58.8, but multi AP 24.4 and no-target g 81.3 exceed 22.2/74.3. ReasonSeg Val 62.5g/65c, Test 61.1g/61c.

**Protocol and denominators.** Instance AP measures separation, misses and duplicates; union IoU measures coverage. Table 8 data-engine ReasonSeg 63.0c/61.8g has a separate setting from main 65/62.5.

**Output interface.** Parallel instance queries and auxiliary phrases drive SAM3 instance decoding. Parallel query prediction and complete-system invocation counts are different scopes.

**Comparative setting.** InstanceBench TCES evaluates same-target identity across logic. Match it with instance AP for full sets, and retain union IoU as a separate coverage metric.

**Conditions and limitations.** Increasing K has no measured quality gain here. Multitarget/absent-target subsets favor Agent on some metrics. Body/appendix ranks and main/data-engine table settings retain their conflicting reported configurations.

**Tasks and benchmarks.** Inst2Seg single/multi/no-target, ReasonSeg and RefCOCO-family; instance AP and union-mask gIoU remain separate.

**Relevant sections.** §3–5, Tables 1–10, built-in Appendix A/Table A 1; source training/data-engine configuration differences retained.

## GRTO: GRTO: Group Relative Tool Optimization for Referring Segmentation

2026-05-22 · first submission · arXiv 2026 · Read version: 2605.23500v4

[Paper](https://arxiv.org/abs/2605.23500) · [PDF](https://arxiv.org/pdf/2605.23500v4) · [Body](https://arxiv.org/html/2605.23500v4) · [Venue](https://arxiv.org/abs/2605.23500)

**Task and protocol:** The GRTO read version v4 dates to 2026-11-20 and its first submission to 2026-05-22. Budget ReasonSeg-X 240 training samples, validation selection and 32-sample inference voting separately. Its appendix uses 10,000 paired image-level bootstrap resamples, grouping same-image queries and applying each resample to both seeds. Intervals describe evaluation-sample uncertainty conditional on fixed checkpoints. Interpret ReasonSeg primary gain 0.63, 95% interval [−0.00,1.24] and Holm-adjusted p=0.051 separately from EarthReason 2.63 and [2.03,3.25], retaining training-seed variability and tool-domain conditions.

**Authors.** Mario Markov; Stefan Maria Ailuro; Mohammad Mahdi; Luc Van Gool; Danda Pani Paudel

**Dates.** First submission: 2026-05-22 · Body updated: 2026-11-20

**Contribution.** Jointly optimizes MLLM policies and differentiable segmentation tools, distinguishing fixed-tool GRPO, offline tool bootstrap and joint post-training.

**Mechanism.** Policies emit phrases/boxes or boxes/points for SAM mask rewards. BTO reward-reweights static reference rollout groups to train tools. JPTO trains tools through BCE/soft-IoU surrogates weighted by stop-gradient sequence importance ratios, alongside policy updates.

**Models and foundations.** Camouflage/remote-sensing InternVL3.5-8B plus SAM3; reasoning follows StAR Qwen 3-VL-8B plus SAM2.1. Ideal KL derivations and finite-parameter optimization have different assumptions.

**Training and supervision.** Reward .9 union IoU+.1 format, β=.01. Reason uses 240 Train/156 Val, group 64; REST retains policy top 8/bottom 8 and tool top 8, buffer 128, 10 epochs with an interval of 15 steps. Reason inference uses 32-sample majority voting.

**Complete budget.** Bootstrap rollouts add about one full-data GRPO epoch. Reason 32-vote/max 2048 and single-pass inference have different budgets. Keep fixed-tool and SFT/BTO ordering controls separate.

**Controlled results.** EO 76.49g/78.95c versus GRPO about 74.29/76.15. ReasonSeg+MV 72.7g/67.6c versus 72.3/66.9; X 60.1/53.9 versus 59.9/52.9. Two-seed bootstrapped Reason mean(g, c) gain .63, CI[−.00, 1.24], p=.05 gives borderline evidence.

**Protocol and denominators.** Boxes act as SAM3 prompts and hard crop boundaries. Mask rewards and tool-surrogate losses have different gradients. EO selection overlap, 32 votes, two seeds and paired-bootstrap/Holm conditions remain separate factors.

**Output interface.** MLLM actions and differentiable SAM tools update jointly through policy-reward and mask-surrogate pathways.

**Comparative setting.** PixVL shares cycle optimization but uses a different interface. GRTO uses GT-mask rewards and differentiable tools; MedPixel offline DPO/fixed mask heads have a different update structure.

**Conditions and limitations.** Tool adaptation and extra bootstrap contribute separately. Domain-difference correlation ρ=.62 is observational. Reasoning gains are small and near the stated significance boundary, with domain-specific effects.

**Tasks and benchmarks.** ReasonSeg 779, ReasonSeg-X 773 and ReasonR 968. EO has 2371 Train images/14225 QA;200 of 6802 evaluation cases select validation, so the full EO cohort includes selection exposure.

**Relevant sections.** 2605.23500v4, §3–5 and built-in C/D/F–H. Earlier B-GRTO and current GRTO are one renamed work.

## SegCompass: SegCompass: Exploring Interpretable Alignment with Sparse Autoencoders for Enhanced Reasoning Segmentation

2026-05-21 · first submission · CVPR 2026 · Read version: 2605.22658v1

[Paper](https://arxiv.org/abs/2605.22658) · [PDF](https://arxiv.org/pdf/2605.22658v1) · [Code](https://github.com/ZhenyuLU-Heliodore/SegCompass) · [Body](https://arxiv.org/html/2605.22658v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_SegCompass_Exploring_Interpretable_Alignment_with_Sparse_Autoencoders_for_Enhanced_Reasoning_CVPR_2026_paper.html)

**Task and protocol:** SegCompass main-text top-K activation coverage versus random sampling diagnoses object coverage; keep 65,536-dimensional SAE activation statistics separate from final mask metrics. The appendix describes single-target soft IoU and mean overlap over matched pairs for multiple targets. Selected source instead combines soft IoU, soft Dice and hard IoU with zero-padded matching and max(prediction count,GT count) normalization. Preserve paper reward descriptions, source combinations and empty-set rules by entry point. ReasonSeg zero-shot refers specifically to task-training-data access.

**Implementation scope:** The selected scots reward uses 0.3 format plus 0.7 mask. Single-target mask scoring combines 0.5 soft IoU, 0.2 soft Dice and 0.3 hard IoU; multi-target scoring filters supplied confidence at 0.5, zero-pads Hungarian matches and divides by max(prediction count,GT count). The sparse-querybook constructor defaults to 65536→512 dimensions, 4 slots, 2 Transformer layers and absolute-activation threshold 2. The released 13B script uses group 8; retain source defaults and paper settings separately.

**Authors.** Zhenyu Lu; Liupeng Li; Jinpeng Wang; Haoqian Kang; Yan Feng; Ke Chen; Yaowei Wang

**Dates.** First submission: 2026-05-21 · Body updated: 2026-05-21 · Formal publication year: 2026

**Contribution.** Uses a fixed sparse autoencoder to form concept-slot heatmaps linking CoT hidden states and pixel decoding.

**Mechanism.** An MLLM emits CoT and Ks concentration tokens. SAE maps visual/text hidden states into 65536-dimensional sparse features. A query codebook/Transformer pools and fuses concentration tokens into slots; SAM image keys produce heatmaps/confidence and masks. GRPO combines heatmap BCE, mask Dice and confidence BCE.

**Models and foundations.** LLaVA1.5-7B/13B or Qwen 2.5-VL-7B, fixed SAM ViT-H and a customized Two-Way mask decoder.

**Training and supervision.** SAE pretrains on OBELICS 200k for 10 epochs and then stays fixed. Tasks use RefCOCO/+/g and gRefCOCO, excluding ReasonSeg. GRPO G=8, KL=.2, 24252 steps, 16 inputs×8 rollouts=global 128. Base lr 2e-6 has codebook/slot/decoder multipliers 25/80/10.

**Complete budget.** Prompt 1400/response 2000 caps; Qwen vision 3136–705600 pixels. Fixed visual features are precomputed. Tensor-parallel 4/FSDP describe distribution rather than total GPU/wall-clock budgets. SAE pretraining and feature construction add costs.

**Controlled results.** ReasonSeg Test g/c:Qwen 7B 64.0/64.8, LLaVA13B 64.2/66.5. 13B RL-only 40.1c, supervised-only 59.3, joint 66.5. ViT-B/L/H gives 58.8/63.9/66.5c, with visual capacity changing.

**Protocol and denominators.** Zero-shot refers to ReasonSeg only. SAE/heatmap overlap, OLS and topK coverage versus random provide observable associations. Concept naming accuracy and CoT fidelity are separate questions.

**Output interface.** CoT/visual hidden states produce SAE concept/slot heatmaps before pixel decoding.

**Comparative setting.** AnchorSeg query banks and SCoSeg semantic/geometric readout have different interfaces. Observable spatial pathways and independently verified reasoning are separate evidence levels.

**Conditions and limitations.** Complete concept-permutation/ablation causal controls are unspecified. Heatmaps and final masks share GT-task supervision. Separate RL, SAE, decoder training, visual capacity and precomputation when attributing gains.

**Tasks and benchmarks.** RefCOCO/+/g, gRefCOCO, ReasonSeg zero-shot and OBELICS SAE pretraining.

**Relevant sections.** 2605.22658v1: §3 Equations 1–7; §4 Tables 3–6/Figures 4–6; built-in A/C.

## SetCon: SetCon: Towards Open-Ended Referring Segmentation via Set-Level Concept Prediction

2026-05-19 · first submission · NeurIPS 2026 (accepted) · Read version: 2605.20110v2

[Paper](https://arxiv.org/abs/2605.20110) · [PDF](https://arxiv.org/pdf/2605.20110v2) · [Code](https://github.com/rookiexiong7/SetCon) · [Body](https://arxiv.org/html/2605.20110v2) · [Venue](https://neurips.cc/virtual/2026/poster/150414)

**Task and protocol:** SetCon contains 236,396 samples and 784,809 concept phrases. The mean 2.32 refers to subcategories per sample; training also includes a global set concept. RefCOCO-series/ReasonSeg evaluation takes the highest-confidence mask. After a 0.7 threshold, gRefCOCO uses mask union while MUSE uses Hungarian set matching and reports F1@0.5; video evaluation unions tracked masks per frame and reports J&F. The concept-label judge receives matched GT regions and original closed-set reference labels. Evaluate semantic scores and actual set coverage separately.

**Implementation scope:** The selected training model extracts word-token hidden states between each ref start/end pair and projects them into concept sequences, using the start-tag hidden state for an empty phrase. Video/multi-image training expands concepts and supplied mask supervision across frames; format-fallback paths are recorded separately from valid concepts. Account separately for training fields, inference concept generation and SAM3 backend costs.

**Authors.** Zhixiong Zhang; Yizhuo Li; Shuangrui Ding; Yuhang Zang; Shengyuan Ding; Long Xing; Yibin Wang; Qiaosheng Zhang; Jiaqi Wang

**Dates.** First submission: 2026-05-19 · Body updated: 2026-10-23

**Contribution.** Predicts global and finer set concepts, sharing set scope for open-target-set masks and semantic label assignment.

**Mechanism.** Reads referring-phrase hidden states. Global concepts first decode a main mask set; fine classes fuse global scope to decode subsets, then Hungarian matching attaches labels to main masks. Two-stage semantic labeling uses GT masks/queries. Video concepts generate once per clip before SAM3 detect-and-track.

**Models and foundations.** Qwen 3-VL-8B plus SAM3. Image encoder/detector decoder stay fixed; multimodal decoder, projector and LoRA r128 train.

**Training and supervision.** 236396 examples/784809 concept phrases;8×H200, 1 epoch, batch 64, lr 4e-5. Mixtures include images and MeViS/RefYTVOS/RefDAVIS/ReVOS videos.

**Complete budget.** One H200/14 CPUs/208 GiB:images 878 ms/5.5TF/18.6 GiB; video 10.16 FPS versus native SAM3 11.65 FPS. 1→≥5 targets adds 12% latency, with concept length and grouped decoders remaining costs.

**Controlled results.** Matched-component MUSE Test:baseline 43.6g/F1@.5 59.2→set-level 51.4/67.8→concept 53.2/69.3. Diverse-label-only g 50.0 trails original 50.3; hierarchy gives 53.2.

**Protocol and denominators.** Main MUSE-Val +12.1g and Test ablation 53.2 are separate results. Some of seven video evaluations share training domains. t-SNE clustering is a representation diagnostic; old 7B/SAM3 comparisons change backends and models.

**Output interface.** Natural-language set concepts form global/subconcept masks, Hungarian labels and SAM3 tracking.

**Comparative setting.** GeoScope explicit group indices and STAMPlus dynamic class IDs encode different structures. Evaluate set completeness, instance deduplication and intent separately.

**Conditions and limitations.** Open concept boundaries and relations can correspond to multiple valid mask sets; interpret coverage through the specified GT set and intent. The official NeurIPS 2026 poster confirms the title and byline. The analyzed manuscript remains arXiv v2.

**Tasks and benchmarks.** gRefCOCO/MUSE, referring/ReasonSeg and seven video settings including MeViSv1/v2/Ref-SeCVOS. During no-target training, 50% are changed to no target.

**Relevant sections.** 2605.20110v2: §3–4, Tables 3–5; built-in B/C/E, Tables 8–9/F.

## VASA: Vision Harnessing Agent for Open Ad-hoc Segmentation

2026-05-19 · first submission · arXiv 2026 · Read version: 2605.19410v2

[Paper](https://arxiv.org/abs/2605.19410) · [PDF](https://arxiv.org/pdf/2605.19410v2) · [Code](https://github.com/Wayne2Wang/VASA) · [Body](https://arxiv.org/html/2605.19410v2) · [Venue](https://arxiv.org/abs/2605.19410)

**Task and protocol:** VASA PARS definition generation uses 5 GT-target demonstrations per concept, followed by manual checking and cross-image reuse. Demonstration images overlap evaluation images; the segmentation agent receives definition text separately from demonstration GT masks. Distinguish controller turns in the paper algorithm, auxiliary per-mask inspection and the selected-source shared VLM-generation budget. The working mask changes only through explicit Add/Remove/Replace actions; interpret normal termination and budget-exhaustion candidate fallback under inherited source conditions. Jointly report common/ad-hoc groups of 1,084/937 and annotation-demonstration permissions.

**Implementation scope:** The selected release core stores candidate masks separately from a persistent working mask. Add/Remove/Replace implement union, set difference and replacement. Per-mask inspection uses the latest SAM phrase as its query, retaining Accept verdicts and removing Reject verdicts; uninspected candidates are retained when the budget is exhausted. The default budget of 20 VLM generations includes inspections and empty-response recovery attempts, with at most 3 recovery attempts. Normal termination prefers an existing working mask and falls back to the latest SAM candidates while the working RLE is uninitialized; report_no_mask explicitly returns an empty result. Public-entry defaults are max_tokens 10000 and image downscale 2. Fix termination reasons, state initialization, inspection prompts and actual call counts in comparisons.

**Authors.** Zilin Wang; Stella X. Yu

**Dates.** First submission: 2026-05-19 · Body updated: 2026-09-29

**Contribution.** Uses fixed VLM/SAM3 experts, persistent working masks, deterministic set editing, planning and recovery for ad-hoc visual concepts.

**Mechanism.** Candidate and working masks are separate. segment_phrase updates candidates; Add/Remove/Replace update retained results. Each turn takes one tool action, with mask inspection, plan revision and recovery. Compact state replaces complete old-image/free-text history.

**Models and foundations.** Main Qwen 3-VL-32B-Thinking plus SAM3; six VLM comparisons without task post-training. Fixed parameters retain multiturn computation.

**Training and supervision.** PARS derives from PartImageNet Val. 5 GT-mask demonstrations per concept guide Qwen 8B definitions, which receive manual review and cross-image reuse. Demonstration/evaluation images overlap, but segmentation agents lack demonstration GT. Common/ad-hoc labels also use a GT-overlay-aware VLM.

**Complete budget.** At the same 20-turn cap, Agent averages 3.8 turns/3.1 SAM calls/5.2 seconds; VASA 7.9/3.4/9.3. Qwen deploys on 8 A 40 GPUs. Realized work, API decoding and backend token limits differ despite matched caps.

**Controlled results.** Qwen overall 56.9g/66.5c/22.9x. Short→long queries change VASA 51→56.9g and SAM3 Agent 46.4→24.3. Working-mask-only 40g→strategy 44.9→inspection 48.3→full 56.9. ReasonSeg Test 70.6g versus Agent 69.4.

**Protocol and denominators.** Table 3 Agent 46.4 matches Table 4's short-query row. Keep it separate from long-query full configurations. Recovery/inspection count toward 20 turns; network/rate-limit retries are outside that count. AS and actual calls/costs retain different scopes.

**Output interface.** Visual candidates receive deterministic edits into a persistent working mask, with inspection/stopping and compact history.

**Comparative setting.** Compare VisHarness trained policies, IBISAgent point correction and SegBanana generated masks through action state, candidate quality and complete calls.

**Conditions and limitations.** Adding only working masks lowers gIoU; components interact. Across six models, capability correlation r=.88 and multistep gains are observational. PARS concepts/demonstrations depend on teacher choices.

**Tasks and benchmarks.** PARS 2021 images:937 ad-hoc/1084 common; complete RefCOCOm Val/Test and ReasonSeg. xIoU measures predicted regions falling into other annotated concepts, so conservative outputs require joint g/c interpretation.

**Relevant sections.** §3–4, Tables 1–5, built-in B/C/D: action budgets, compact state, query construction and same-cap cost comparisons.

## IC-Seg: Don't Guess, Just Ask: Resolving Ambiguity in Referring Segmentation via Multi-turn Clarification

2026-05-17 · first submission · arXiv 2026 · Read version: 2605.17531v2

[Paper](https://arxiv.org/abs/2605.17531) · [PDF](https://arxiv.org/pdf/2605.17531v2) · [Project](https://github.com/iSEE-Laboratory/IC-Seg) · [Body](https://arxiv.org/html/2605.17531v2) · [Venue](https://arxiv.org/abs/2605.17531)

**Task and protocol:** IC-Seg evaluation with 5 independent human users on 150 test samples is a small user-study protocol. Control training and inference simulator quality separately. The efficiency-table full model uses 1.8/2.6/3.0 turns and 2.0/2.2/2.5 seconds on simple/medium/difficult cases. Removing step-level optimization gives 1.6 simple-case turns while J&F changes from 63.3 to 58.7. Training-step times 333.5 versus 295.0 seconds describe additional log-probability computation; measure these separately from inference turns, simulator calls and real-user time.

**Implementation scope:** The author Project provides GT-mask-to-box/interior-point preprocessing, Qwen3VL coordinate scaling, Parquet samples and user-interaction fields, plus ic_seg training/evaluation launch configurations. Its preprocessing entry defaults to 6 frames. Resources are listed as data-preprocessing and launch configurations.

**Authors.** Yuting Yang; Haichao Jiang; Tianming Liang; Quan Zhang; Jian-Fang Hu

**Dates.** First submission: 2026-05-17 · Body updated: 2026-05-24

**Contribution.** Clarifies the user's intended target before grounding/segmentation, training when to ask and stop with trajectory, turn and step signals.

**Mechanism.** A GT-target-aware 32B simulator answers questions. Trajectory rewards score keyframe boxes/points; turn rewards use candidate-entropy reduction and valid-question ratios. Privileged diagnostics reweight the same token probabilities according to advantage sign while retaining update directions. Final keyframe boxes/points feed fixed SAM2.

**Models and foundations.** Qwen 3-VL-Instruct4B/8B policies, 32B simulator and SAM2-Large.

**Training and supervision.** 120 manually collected Train cases, 100 RL steps, 8×A 6000, lr 1e-6, up to 5 questions. Six 448² frames and an 864² selected keyframe. A fixed rescoring copy synchronizes every 10 steps, with λ .5→0; rescoring differs from generating extra teacher responses.

**Complete budget.** 4B Ambi-RVOS averages 2.5 questions/2.2 seconds versus trajectory-only 3.8/3.0. Training steps change 221→333.5 seconds. Simulator response time and real human deliberation/waiting have different scopes.

**Controlled results.** 4B trajectory RL 46.4 J&F→turn 48.9→step 52.0;8B baseline 36.5→55.1. The 150-case human subset gives IC 55.1 versus simulator 53.6, with separate conditions from full 1500-case 52.0/55.1 configurations.

**Protocol and denominators.** Main methods all access the user simulator and choose whether to ask. Efficiency baseline 25.1 is a noninteractive setting, distinct from main 4B 30.4. GLUS/UniPixel SFT controls change backbones/optimization.

**Output interface.** Ambiguous queries trigger model questions/user feedback, then clarification stopping and box-point SAM2 masks.

**Comparative setting.** MedSAM mask-error clicks correct pixels; IC-Seg adds intent information. Match feedback information as well as action counts.

**Conditions and limitations.** The same simulator/judge estimates candidates under uniform priors, defining an entropy proxy. Test simulators 8B 47.9 versus 32B 52.0 demonstrate feedback sensitivity. Complete human time and cognitive burden are separate measurements.

**Tasks and benchmarks.** Ambi-RVOS 1500 Test:400 two-candidate, 600 three-to-five and 500 six-plus cases; ReasonSeg/ReasonVOS;150 cases×5 human participants.

**Relevant sections.** 2605.17531v2: §3–5, Tables 1–9; built-in A/D–F/J.

## SteerSeg: SteerSeg: Attention Steering for Reasoning Video Segmentation

2026-05-14 · first submission · arXiv 2026 · Read version: 2605.14908v1

[Paper](https://arxiv.org/abs/2605.14908) · [PDF](https://arxiv.org/pdf/2605.14908v1) · [Body](https://arxiv.org/html/2605.14908v1) · [Venue](https://arxiv.org/abs/2605.14908)

**Task and protocol:** SteerSeg prompts SAM2 with keyframe attention peaks, deduplicates candidate masks at IoU threshold 0.7 and propagates them bidirectionally. It selects tracklets through a weighted combination of frame/video Pearson correlations. The chosen configuration has 64 soft-prompt tokens. On DAVIS/ReasonVOS, the same-table baseline with soft prompts and CoT both absent scores 65.7/60.6 versus full-model 81.4/65.9 J&F; attention correlations 0.19/0.25 versus 0.47/0.45 are alignment diagnostics. The approximately 0.3 ReVOS fusion weight comes from its task ablation. Separate training supervision, candidate coverage and proxy-selection quality.

**Authors.** Ali Cheraghian; Hamidreza Dastmalchi; Abdelwahed Khamis; Morteza Saberi; Aijun An; Lars Petersson

**Dates.** First submission: 2026-05-14 · Body updated: 2026-05-14

**Contribution.** Learns soft prompts to align fixed-MLLM attention with targets, combining CoT attributes and dual-granularity attention for SAM2-track selection.

**Mechanism.** Response-word attention rollout uses 16 independent-frame and 8 joint-video frames. 64 soft prompts receive GT-mask BCE/Dice. CoT adds attributes; per-frame argmax points feed SAM2, NMS .7 and bidirectional track propagation. Frame/video Pearson correlations rank tracks with α=.3.

**Models and foundations.** Four backbones including Qwen2.5VL7B plus SAM2-Hiera-Large, with learned soft prompts and fixed backbone weights.

**Training and supervision.** RefYTVOS Train only, 6500 steps, batch 4, lr 5e-4 and 2×A 6000. Soft prompts initialize from natural-language embeddings and train with GT.

**Complete budget.** 16 framewise rollouts, 8 joint-frame rollouts, CoT, candidate masks and bidirectional propagation add work. Complete matched-hardware latency is unspecified;64 prompts describe one component.

**Controlled results.** Without soft prompts/CoT:DAVIS 65.7 and ReasonVOS 60.6 J&F. CoT-only 66.6/63.6, soft-only 80.9/64.1, joint 81.4/65.9. Prompt 64→128 changes 81.4→81.3.

**Protocol and denominators.** Attention/GT correlation .19→.47 measures grounding alignment. α is selected through ablations; optimal weights can differ across backbones/tasks. Fixed-backbone and unsupervised adaptation are distinct conditions.

**Output interface.** CoT attributes and soft prompts generate rollout hotspots, SAM2 tracks and correlation-based ranking.

**Comparative setting.** DA-CoT uses attention for difficulty gating; SteerSeg supervises attention as a geometric intermediary. Posthoc mask explanations use a different evidence interface.

**Conditions and limitations.** Uniform sampling can miss brief targets, and track selection depends on correlation proxies. Fixed weights limit one update source; general-VQA retention requires before/after tests.

**Tasks and benchmarks.** RefDAVIS, ReasonVOS, ReVOS, RefYTVOS and MeViS; transfer from RefYTVOS-only training remains separately labeled.

**Relevant sections.** 2605.14908v1: §3–5, Tables 3–4; built-in D Table 5 and §7.

## Seg-Agent: Seg-Agent: Test-Time Multimodal Reasoning for Training-Free Language-Guided Segmentation

2026-05-13 · first submission · arXiv 2026 · Read version: 2605.12953v1

[Paper](https://arxiv.org/abs/2605.12953) · [PDF](https://arxiv.org/pdf/2605.12953v1) · [Project](https://github.com/Fanye12/Seg-Agent) · [Body](https://arxiv.org/html/2605.12953v1) · [Venue](https://arxiv.org/abs/2605.12953)

**Task and protocol:** Seg-Agent Various-LangSeg has 244 evaluation samples: 20 categories with 7 images each give 140 explicit-semantic cases, 4 tasks with 16 each give 64 generic-segmentation cases, plus 40 reasoning cases. gIoU equally averages sample IoUs; cIoU pools pixel intersections/unions. Interpret Overall using the actual sample composition. With matched Qwen2.5-VL-7B/SAM2-L, reasoning-subset gIoU rises from 70.1 to 75.2. Report the 5.1 gain with added generation/selection/refinement calls; keep its identity and mechanism separate from the unhyphenated 2025 SegAgent and its PRM-guided clicks.

**Implementation scope:** The author-named Project and paper provide method navigation: explicit multimodal reasoning feeds visual evidence from candidate segmentations back into reasoning. Compare feedback rounds, visual prompts and final mask quality while recording the base MLLM, SAM version and test-time call budget.

**Authors.** Chao Hao; Jun Xu; Ji Du; Shuo Ye; Ziyue Qiao; Xiaodong Cun; Guangcong Wang; Xubin Zheng; Zitong Yu

**Dates.** First submission: 2026-05-13 · Body updated: 2026-05-13

**Contribution.** Uses multiview box proposals, visual selection and revision to improve segmentation with fixed models and no added task training.

**Mechanism.** Flipped/scaled images receive separate MLLM box predictions. Inverse transforms and IoU .8 NMS merge candidates. SoM-overlaid boxes support selection and coordinate revision before one SAM2-Large decoding call. Revisions operate on boxes. Eqs. 1–8 generate boxes on flipped/scaled views, invert them to original coordinates, then apply NMS at IoU 0.8. The MLLM selects from a marked-up image and refines the selected box in a further call. SAM2-Large receives the original image and refined box.

**Models and foundations.** Qwen 2.5-VL-3B/7B plus fixed SAM2-Large; additional InternVL3/SAM-L tests.

**Training and supervision.** No task-specific parameter updates; foundation pretraining remains. Various-LangSeg has 244 evaluation cases:140 explicit-category, 64 general-target and 40 implicit-reasoning queries.

**Complete budget.** Runs on one RTX4090 with 24 GB. The body adds 3–5 MLLM calls; complete latency, tokens, image re-encoding and matched-work measurements are unspecified. Similar output lengths can accompany different prefill/multi-image/serial costs.

**Controlled results.** 7B ReasonSeg Test g/c 50.1/41.2→57.6/51.8. Various-LangSeg 7B g 68.2→70.6, c 65.4→68.5;3B g 64.7→68.8 while c 61.3→60.9. GM+SM 68.8g, GM+RM 69.0, full 70.6.

**Protocol and denominators.** The one-box-generation control matches backbone/SAM but changes calls. Overall follows an imbalanced 140/64/40 composition. Training-free denotes no added method training, with pretrained supervision and inference cost separately retained.

**Output interface.** Augmented-image boxes pass through SoM selection/revision and SAM2 masks.

**Comparative setting.** FFSeg revisits global/zoom mask views and IBIS uses signed clicks. Count added observation and calls for each interface.

**Conditions and limitations.** The 244-case/40-reasoning-query denominators constrain interpretation. Box revision and correction of arbitrary mask boundaries are separate capabilities. This hyphenated Seg-Agent differs from the 2025 SegAgent PRM-click method.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg and Various-LangSeg explicit/salient/camouflaged/shadow/tampered/reasoning targets.

**Relevant sections.** 2605.12953v1: §3/4, Equations 1–8; §5 Tables 1–5 and limitations.

## RCoT-Seg: RCoT-Seg: Reinforced Chain-of-Thought for Video Reasoning and Segmentation

2026-05-08 · first submission · arXiv 2026 · Read version: 2605.07334v1

[Paper](https://arxiv.org/abs/2605.07334) · [PDF](https://arxiv.org/pdf/2605.07334v1) · [Project](https://github.com/Victor-wjw/RCoT-Seg) · [Body](https://arxiv.org/pdf/2605.07334v1) · [Venue](https://arxiv.org/abs/2605.07334v1)

**Task and protocol:** RCoT-Seg trains binary AKS visibility decisions separately from KTG box/point grounding. Valid training keyframes maximize GT mask area; negative frames have zero area. KTG uses Hungarian assignment and normalizes summed matched scores by max(predicted target count,GT target count), before frozen SAM2 propagation and multi-target mask union. Separate first-pass whole-video evidence, later reselection counts, frame-selection proxies and whole-video J&F. Record the 7B training teacher separately from the initial 3B RL actor.

**Implementation scope:** The author-named Project and paper provide method navigation: TVR reselects keyframes through self-evaluation, and KTP performs high-resolution target perception on the selected frame before SAM2 propagates masks through the video. Compare temporal localization, keyframe masks and sequence propagation with separate quality and budget records.

**Authors.** Junwei Wen; Deshui Miao; Guangming Lu; Xin Li; Wenjie Pei

**Dates.** First submission: 2026-05-08 · Body updated: 2026-05-08

**Contribution.** Unifies video descriptions, keyframe generation/self-checking and high-resolution grounding in one multitask MLLM, with fixed SAM2 propagation.

**Mechanism.** Reads the full video to describe and propose frames. AKS checks target visibility as a binary decision; failures exclude chosen frames and resample up to λ rounds. KTG predicts multitarget boxes/points from frames, description and query. AKS rewards GT visibility; KTG uses Hungarian box-IoU and box/point-L1 threshold scores.

**Models and foundations.** Main Qwen 2.5-VL-3B, with 7B results and fixed SAM2.

**Training and supervision.** Qwen 2.5-VL-7B uses GT maximum-area frames, boxes/interior-circle points to synthesize 28K CoT examples:20K grounding/8K checking. Negative AKS frames have zero mask area. SFT 1 epoch with LoRA r8, then separate 4K AKS/6K KTG GRPO for 500/1000 steps. Videos derive from Ref-YTVOS/MeViS/ReVOS.

**Complete budget.** 4×L20 for about 3 days. GRPO batch 16, group 8, lr 1e-6, prompt 3000/response 2000 caps. Inference uses full-video 448² and keyframes 840², default up to 5 checks. Table 11 reports 31 seconds/video=12 frame-selection+19 segmentation seconds.

**Controlled results.** 3B ReVOS overall 61.2 and ReasonVOS 58.2 J&F. Table 4 λ0→5 gives ReVOS 60.3→61.2, ReasonVOS 55.7→58.2; λ10 gives 61.2/58.2. Table 15 matched-interface Answer-Only→CoT gives ReasonVOS 55.1→58.2 and ReVOS 58.3→61.2.

**Protocol and denominators.** Self-checking learns visibility and GT largest-area frames provide a selection proxy. An appendix configuration samples 16 frames after a full-video pass, changing additional time 81%→40% while retaining initial full access. Keep its budget separate.

**Output interface.** Whole-video description/frame selection leads to visibility checks, multitarget boxes/points and fixed SAM2.

**Comparative setting.** VideoSEG-O 3 acquires finer observations; IBISAgent uses pixel feedback. The 31-second measure covers a video pipeline.

**Conditions and limitations.** Larger visible area and complete temporal-query satisfaction are distinct properties. Benefits largely saturate beyond 5 checks. Controlled CoT ablations support this training recipe; textual-step fidelity and matched-total-call policy comparisons remain separate tests.

**Tasks and benchmarks.** ReVOS referring/reasoning/overall; ReasonVOS; Ref-DAVIS 17, Ref-YTVOS and MeViS.

**Relevant sections.** §3 Equations 1–15; §4 Tables 1–6; Appendix A Table 7/C Tables 10–12/D Tables 13–15; PDF pages 4–9 and 13–18.

## Qwen3-VL-Seg: Qwen3-VL-Seg: Unlocking Open-World Referring Segmentation with Vision-Language Grounding

2026-05-08 · first submission · arXiv 2026 · Read version: 2605.07141v1

[Paper](https://arxiv.org/abs/2605.07141) · [PDF](https://arxiv.org/pdf/2605.07141v1) · [Body](https://arxiv.org/html/2605.07141v1) · [Venue](https://arxiv.org/abs/2605.07141)

**Task and protocol:** Qwen3-VL-Seg ORS-ID contains 9,055 samples: 2,465 single-instance category, 1,823 multi-instance category, 2,946 phrasal and 1,821 descriptive instructions, using the same construction pipeline as training. Stage one updates LoRA, the vision encoder and mask decoder. Stage two merges LoRA, updates the full LLM and decoder, freezes the vision encoder, and mixes referring/general-understanding/reasoning data at 3:1:2. Interpret set-matching quality, unmatched-instance treatment and instance AP separately, retaining ID/OOD sources, teacher filtering and measured general-capability conditions.

**Authors.** Yuan Yao; Qiushi Yang; Humen Zhong; Jiangning Wei; Yifang Men; Shuai Bai; Miaomiao Cui; Zhibo Yang

**Dates.** First submission: 2026-05-08 · Body updated: 2026-05-08

**Contribution.** Uses predicted boxes as structural priors for a compact native mask decoder and explicitly evaluates recovery of general MLLM capabilities.

**Mechanism.** Spatial adapters fuse multilayer ViT features with multimodal embeddings. Fourier box geometry plus mask tokens form queries;15%-expanded soft box gates add shallow-CNN features. Initial masks pool back into queries for a second prediction.

**Models and foundations.** Qwen 3-VL-4B plus 17M added decoder parameters. The 0.4% figure concerns decoder/MLLM size; native masks retain dedicated pixel decoding and a shallow-image branch.

**Training and supervision.** SA1B-ORS uses about 2M source images for 1.05M category/1.94M descriptive samples, with teacher box/mask checks and saliency filtering. Stage 1 trains LoRA r32, ViT and decoder for 10K steps, lr 1e-4 with ViT 0.01×. Stage 2 merges LoRA, fully tunes LLM/decoder for 5K at 7e-7, fixed ViT and RES/general/reasoning mixture 3:1:2.

**Complete budget.** Complete training GPU-hours, batch and inference latency are unspecified. Box/mask-placeholder sequences remain autoregressive and high-resolution branches add computation beyond the 17M decoder.

**Controlled results.** RefCOCO-Val 82.3c; Refg-Test 78.1c trails MLLMSeg 78.4. ORS-ID multi c 93.2 trails SAM3 94.6;risk-OOD cIoU is 8.64. Original Qwen→stage 2:MMStar 69.8→67.7, AI2D84.1→79.7, MMMU-Pro 53.2→51.3.

**Protocol and denominators.** Multitarget mask metrics follow Hungarian matching, with unmatched-instance penalties incompletely specified. Ref+Val main 76.2 and ablation 76.0, plus REC baselines 91.6/90.7, retain different reported settings.

**Output interface.** Predicted-box geometry and semantic queries drive a 17M native decoder, soft region gates and two-pass feedback.

**Comparative setting.** GenMask/LLMSeg have different native representations. Match InstructSAM instance rules, PAYN positional retention, missing-instance handling and complete update scope.

**Conditions and limitations.** Stage 2 retains declines on some original capabilities. Fixed-ViT Refg c 78.4 exceeds full 78.2 while P@.9 is lower. ID and Train share a generation style; teacher filtering and low risk-OOD performance define transfer conditions.

**Tasks and benchmarks.** RefCOCO-family; ORS-ID 9055 cases/four instruction types; six ORS-OOD categories with 200 each. Description filtering uses teacher-box IoU≥.8 and removes tiny targets, while OOD includes extreme sizes.

**Relevant sections.** §3–6, Tables 1–5 and Figure 11; stage-wise capability results, fixed-vision and original-image-branch controls.

## AnchorSeg: AnchorSeg: Language Grounded Query Banks for Reasoning Segmentation

2026-04-20 · first submission · ACL 2026 · Read version: 2604.18562v3

[Paper](https://arxiv.org/abs/2604.18562) · [PDF](https://arxiv.org/pdf/2604.18562v3) · [Code](https://github.com/rui-qian/AnchorSeg) · [Body](https://arxiv.org/html/2604.18562v3) · [Venue](https://aclanthology.org/2026.acl-long.938/)

**Task and protocol:** AnchorSeg RefCOCO tables report REC Precision@0.5; ReasonSeg tables report segmentation gIoU/cIoU. Total query length N=K+1 contains K contextual queries and 1 anchor. ReasonSeg val with N=4/8/16/32 scores 64.8/68.3/64.1/67.4 gIoU and 73.4/75.9/72.8/71.3 cIoU. Match backbone, supervision and query budget within read version v3, separating formal ACL identity from experimental values across versions. Preserve original mixed-training and selected-release-script step-count conditions.

**Proceedings and version:** The ACL proceedings list 2026-07 and pages 20490–20505; the read preprint v3 is dated 2026-04-22. Preserve formal-author records separately from the read version, and compare experimental values within their version and setting.

**Implementation scope:** The selected released model includes language/pixel losses, bidirectional cycle supervision and a policy term weighted 0.2; cycle alignment uses a 24×24 grid. The selected single-device EMA script trains on ReasonSeg with batch 2, accumulation 10, 500 steps per epoch and 120 epochs. Retain the mixed-data and step settings in paper Table 10 as a separate configuration, alongside the correspondence between policy branches and the paper recipe.

**Authors.** Rui Qian; Chuanhang Deng; Qiang Huang; Jian Xiong; Mingxuan Li; Yingbo Zhou; Wei Zhai; Jintao Chen; Dejing Dou

**Dates.** First submission: 2026-04-20 · Body updated: 2026-04-22 · Formal publication year: 2026

**Contribution.** Separates SEG spatial anchors from multiple context queries and aligns language/pixels with token-mask cycle consistency.

**Mechanism.** K latent context queries plus one SEG anchor form a query bank. SEG/image similarity maps become spatial priors through interpolation/convolution and add to SAM features; context queries supply semantics. TMCC aligns token→mask and mask→token alongside language CE/BCE/Dice.

**Models and foundations.** LLaVA1.5-7B/13B, CLIP ViT-L/14 at 336 and SAM ViT-H.

**Training and supervision.** LoRA r8 for 7B/r64 for 13B, on one H800-80 GB. Main text describes about 10k mixed images; Appendix Table 10 samples ReasonSeg/referring/semantic 1:1:1, with 7B120 epochs×10k steps and 13B30 epochs×10k, batch 2/accumulation 10. Unique images and repeated exposure have distinct units.

**Complete budget.** Matched A 100-SXM4-40 GB Table 7:training batch 2 takes 2.94 seconds/29.89 GB with 306.29M trainable parameters versus LISA 1.26 seconds/23.68 GB. Inference batch 1 gives 4.00 FPS versus LISA 4.68 FPS.

**Controlled results.** v3 Table 1 7B(ft239) ReasonSeg Val g/c 68.3/75.9, Test 64.6/65.9. Total queries N=4/8/16/32 give Val g 64.8/68.3/64.1/67.4. Bidirectional TMCC 68.3/75.9 exceeds one-direction 67.4/73.8 or 64.4/68.2.

**Protocol and denominators.** Table 2 referring experiments use REC Precision@0.5. N=K+1 is total queries and gains are nonmonotonic. Formal ACL abstract values differ from corresponding v3 results; preserve versions separately.

**Output interface.** Context query banks and SEG spatial anchors condition SAM through bidirectional TMCC.

**Comparative setting.** LENS 64 post-CoT queries and SCoSeg split readout differ in training objectives and SAM versions despite adding interface capacity.

**Conditions and limitations.** Fixed query counts have a fixed difficulty budget. Similarity maps and faithful discrete reasoning have different evidence requirements. Main/appendix training-scale descriptions and version-specific accuracies remain separately recorded.

**Tasks and benchmarks.** ReasonSeg; RefCOCO/+/g REC; gRefCOCO GRES; mixed semantic/referring data.

**Relevant sections.** §3 method/TMCC; §4 Tables 1–7; limitations; Appendix B Table 10/C implementation.

## PixDLM: PixDLM: A Dual-Path Multimodal Language Model for UAV Reasoning Segmentation

2026-04-17 · first submission · CVPR 2026 · Read version: 2604.15670v2

[Paper](https://arxiv.org/abs/2604.15670) · [PDF](https://arxiv.org/pdf/2604.15670v2) · [Code](https://github.com/XIEFOX/PixDLM) · [Body](https://arxiv.org/html/2604.15670v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Ke_PixDLM_A_Dual-Path_Multimodal_Language_Model_for_UAV_Reasoning_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** PixDLM DRSeg has 10,000 UAV images, 10,000 target masks and 10,000 QA pairs, with 1 annotated target per image; 58.08% of targets occupy less than 2% of image area. Report spatial/attribute/scene reasoning with their respective gIoU/cIoU. Method equations align high-resolution SAM structural features and inject them into intermediate CLIP layers; distinguish residual gates from later enhancement stages. Retain unknown source-video/scene isolation versus image-level splitting, and count annotated targets separately from scene distractors.

**Authors.** Shuyan Ke; Yifan Mei; Changli Wu; Yonghan Zheng; Jiayi Ji; Liujuan Cao; Rongrong Ji

**Dates.** First submission: 2026-04-17 · Body updated: 2026-07-24 · Formal publication year: 2026

**Contribution.** Introduces UAV implicit-query DRSeg and hierarchically injects high-resolution structure into low-resolution semantics for pixel decoding.

**Mechanism.** SAM detail and CLIP semantic paths align through three gated-residual stages before final fusion. Mask hidden states decode the last three high-resolution layers; intermediate masks amplify shallower features through 1+sigmoid before learned weighted fusion.

**Models and foundations.** LLaMA2-13B, CLIP/SAM dual-vision paths and a three-layer hierarchical decoder.

**Training and supervision.** CODrone rotated boxes→SAM2→manual ISAT boundaries supply DRSeg GT. GPT5 uses masks/categories for queries/CoT with manual review. Uses 8×RTX3090, batch 2/accumulation 10, 10 epochs×200 steps, AdamW 3e-4 and CE/BCE/Dice weights 1/2/.5.

**Complete budget.** DRSeg contains 10000 image/target-mask/QA cases, split 3:2:5. Targets below 2% of image area comprise 58.08%. Dual encoders add work beyond visual-token counts; unified complete latency is unspecified.

**Controlled results.** Three-layer overall g/c 62.35/63.23 versus two-layer 56.43/58.01; spatial 62.51/62.80. Hierarchical SAM→CLIP fusion exceeds direct addition. Masking/shuffling/corrupting 10% CoT has limited effects under these tests.

**Protocol and denominators.** One target per image defines the evaluation. A 2000-image audit gives 95% uniqueness, CoT 2.83/3 and 97% mask alignment within that sample. Original-video/scene grouping of image splits is incompletely specified.

**Output interface.** High-/low-resolution alignment supplies Mask hidden tokens and three-layer mask reconstruction.

**Comparative setting.** Separate FIRM zero-shot from DRSeg-specific SFT. Added visual detail and longer reasoning measure different mechanisms.

**Conditions and limitations.** Body/appendix prose reverses CLIP→SAM/SAM→CLIP directions; equations/tables support high-resolution SAM injection into CLIP. The 1+sigmoid range 1–2 amplifies features. Better masks and causal CoT use require separate tests.

**Tasks and benchmarks.** DRSeg spatial/attribute/scene axes; RRSIS-D mixed-training ablations; RefCOCO/+/g transfer.

**Relevant sections.** 2604.15670v2: §3–5, Tables 1–4; built-in A.3/B, Tables B.3/B.4.

## ORVOS: Online Reasoning Video Object Segmentation

2026-04-13 · first submission · arXiv 2026 · Read version: 2604.11411v1

[Paper](https://arxiv.org/abs/2604.11411) · [PDF](https://arxiv.org/pdf/2604.11411v1) · [Body](https://arxiv.org/pdf/2604.11411v1) · [Venue](https://arxiv.org/abs/2604.11411v1)

**Task and protocol:** ORVOS predicts the current mask at time t from a fixed query and the visible prefix. Correct referents can change with events, while past outputs stay fixed under the online protocol. Implementation uses 4 context frames, 32 learnable reservoir queries and at most 32 historical tokens, jointly training language CE and mask BCE/Dice. Its 9,000-step recipe uses 8 GPUs, batch 1 per GPU and accumulation 16 for effective batch 128. Separate context frames, compressed history tokens, post-event recovery and whole-sequence quality, retaining ORVOSB counts of 210 videos/512 queries/12,907 frames and inherited source-video deduplication conditions.

**Authors.** Jinyuan Liu; Yang Wang; Zeyu Zhao; Weixin Li; Song Wang; Ruize Han

**Dates.** First submission: 2026-04-13 · Body updated: 2026-04-13

**Contribution.** Introduces an online protocol with no future frames and event-dependent targets; framewise prompt updates and a temporal token reservoir adapt to referent shifts.

**Mechanism.** For a fixed query, each step receives the current image, the past K frames and aggregated memory. Cosine-weighted fusion of TGT and historical SEG tokens produces the prompt. Dense recent and sparse distant history is aggregated through learnable queries and a Transformer to condition the SAM2 decoder; the fused prompt is written back each frame.

**Models and foundations.** Chat-UniVi-7B-v1.5 with the SAM2 mask decoder, an MLP and a 2-layer, 8-head memory aggregator.

**Training and supervision.** The backbone is frozen; LoRA r8 and task modules use language CE plus BCE/Dice. Training mixes image/video referring segmentation, semantic segmentation, ReasonSeg, ReVOS, MeViS and QA data: 9000 iterations, AdamW lr 3e-4, 8 × RTX4090, per-GPU batch 1 and accumulation 16, for an effective batch of 128.

**Complete budget.** K=4 context frames; at most 32 historical tokens are read and aggregated with 32 queries. This bounds the current input. The body describes retaining all history in Bt and resampling it, with the discard/reconstruction policy unspecified, so total storage has no established constant bound. Complete wall-clock latency is unreported.

**Controlled results.** Table 2, ORVOSB: baseline 52.4 → CUSP 58.1 → uniform history 60.9 → dense-to-sparse history 61.3 J&F. ReVOS counterparts are 52.0/53.7/54.1/54.3. Table 1 reports 61.3 overall, with interaction 40.0 versus attribute 63.8.

**Protocol and denominators.** At time t only the prefix is visible, and past outputs stay fixed. For example, a watermelon described as already cut becomes eligible only after cutting. The correct object for the same text may change over time, in contrast to offline fixed-identity tracking. Evaluation source videos overlap with training data sources; cross-source video deduplication is insufficiently documented to determine whether leakage occurs.

**Output interface.** Current/history frames plus a structured token reservoir → continuously updated SEG prompt → SAM2.

**Comparative setting.** Check both strict prefix access and dynamic target ground truth. Framewise processing, memory use and an online label each leave protocol equivalence to be established.

**Conditions and limitations.** Full CUSP is 58.1 in Table 2; the nearby 55.1 describes w/o AGAF, so retain the table configurations separately. Conventional ReVOS is 54.3 versus offline GLUS 54.8 and VRS-HQ 59.1: the stricter protocol has its own accuracy trade-off. J/F does not separately measure recovery latency or erroneous switching after a shift.

**Tasks and benchmarks.** ORVOSB: 210 videos, 512 queries, 12907 annotated frames and 5 reasoning categories, with a mean of 3.66 referent shifts; also ReVOS.

**Relevant sections.** Section 3: protocol/data; Section 4, Equations 1–11 and Algorithm 1; Section 5, Tables 1–3; PDF pp. 5–14.

## WISE: Efficient Reasoning via Thought Compression for Language Segmentation

2026-04-02 · first submission · arXiv 2026 · Read version: 2604.02040v1

[Paper](https://arxiv.org/abs/2604.02040) · [PDF](https://arxiv.org/pdf/2604.02040v1) · [Code](https://github.com/mrazhou/WISE) · [Body](https://arxiv.org/html/2604.02040v1) · [Venue](https://arxiv.org/abs/2604.02040)

**Task and protocol:** WISE generation-order ablations compare short rationale→answer→long rationale with alternative orders. On ReasonSeg, the selected order uses 38.8 reasoning tokens and scores 58.5 cIoU, versus 106.5 tokens and 55.4 cIoU for long→short→answer. Separate extra training-time long traces and similarity scoring from deployment short-trace costs; WISE-S also changes the brevity-preference prompt. Token counts cover reasoning text, so jointly report box/point output, SAM backend and actual prompts when comparing complete budgets.

**Method and resource protocol:** The paper orders training outputs as concise reasoning, geometric answers and a detailed explanation. Geometric IoU>0.5 activates a distillation reward combining short/long-rationale semantic similarity with length compression, using max(0,1−Lshort/Llong). Inference generates concise reasoning and answers; WISE-S adds a brevity preference. Account separately for the extra training rationale, sentence-embedding similarity scoring and inference-token budget.

**Authors.** Qing Zhou; Shiyu Zhang; Yuyu Jia; Junyu Gao; Weiping Ni; Junzheng Wu; Qi Wang

**Dates.** First submission: 2026-04-02 · Body updated: 2026-04-02

**Contribution.** Trains a sequence of short thought, answer and subsequent long explanation; self-similarity/length feedback compresses reasoning, and inference omits the long explanation.

**Mechanism.** GRPO retains GT box/point geometry and format rewards. Only box IoU > .5 activates the short/long SentenceTransformer similarity multiplied by a length ratio. Training follows τc → A → τd; inference removes τd and may add a one-sentence instruction in WISE-S. SAM2 executes only at inference.

**Models and foundations.** Qwen2.5-VL-7B/3B and Qwen2-VL-7B, with frozen SAM2-Large and SentenceTransformer.

**Training and supervision.** Uses 2k RefCOCOg image/referring-expression/GT-geometry examples. Human rationale labels are absent, while geometry is derived from GT masks. GRPO uses batch 16, AdamW lr 1e-6 and decay .01; training generates an additional detailed explanation and computes its similarity score.

**Complete budget.** ReasonSeg test reasoning tokens fall from 111.9 to 22.7. The body reports total evaluation time of 50.0 m → 10.4 m, approximately 4.81×; a 5× description is rounded. The 10.4 value is minutes for the evaluation, not seconds per image. GPU model, SAM timing boundaries and all response tokens are incompletely itemized.

**Controlled results.** ReasonSeg test g/c: reproduced Seg-Zero 57.7/54.4 → WISE 60.3/58.5 → WISE-S 60.3/58.3; the original Seg-Zero 57.5/52.0 is a separate result. A brevity-only baseline uses 57.9 tokens with 55.0 cIoU, versus WISE-S 22.7/58.3; aggressive L1-Max reaches 12 tokens but 49.7 cIoU.

**Protocol and denominators.** Table 3 default WISE RefCOCO+ cIoU is 74.0 versus baseline 74.8, showing a task-specific trade-off. Reasoning-token counts exclude the complete box/point output. Treat training order and inference-prompt changes as separate variables.

**Output interface.** Short think → box/points → SAM2; training additionally generates a long explanation.

**Comparative setting.** Separate this approach from HISD token credit, LIRSeg latent placeholders and StAR parallel voting. Compare complete costs alongside accuracy losses.

**Conditions and limitations.** The subsequent detailed explanation remains conditioned on the image, question and answer; sufficiency of the short thought is unestablished. Sentence-vector similarity and a correct box also leave reasoning faithfulness open. Removing future autoregressive outputs preserves probabilities for a fixed prompt prefix; the observed distribution change also includes prompt modification, so a causal compression claim requires further control.

**Tasks and benchmarks.** Zero-shot ReasonSeg; RefCOCO/+/g; additional unified-task validation with VisionReasoner.

**Relevant sections.** 2604.02040v1: Section 3, Equations 1–8; Section 4, Tables 1–9; embedded Appendix A.

## GenMask: GenMask: Adapting DiT for Segmentation via Direct Mask Generation

2026-03-25 · first submission · CVPR 2026 · Read version: 2603.23906v2

[Paper](https://arxiv.org/abs/2603.23906) · [PDF](https://arxiv.org/pdf/2603.23906v2) · [Body](https://arxiv.org/html/2603.23906v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_GenMask_Adapting_DiT_for_Segmentation_via_Direct_Mask_Generation_CVPR_2026_paper.html)

**Task and protocol:** GenMask v2 ablations at a=0.05/0.1/0.5 score 82.2/78.1/66.0 mIoU and 81.3/77.6/66.0 oIoU on RefCOCO. Keep these table entries separate from ReasonSeg gIoU/cIoU. Compare the literal Eq.7 range under full U(0,1) sampling with the stated time domain, retaining existing conditional P(t>1) calculations. Actual clipping/resampling and the applicability of the printed 90% distribution description remain source uncertainties. Compare inference fixed at t=1, training distributions, VAE-space MSE and pixel supervision under their respective settings.

**Proceedings and version:** The CVPR 2026 main proceedings directory lists GenMask under the same title with 9 ordered authors. Methods and numerical analysis retain the read 2603.23906v2; the sampling domain and conditional probability analysis for Equation 7 remain tied to that version. Proceedings identity and formula verification are recorded separately.

**Implementation scope:** Evaluating printed Eq.7 literally with u∼U(0,1) gives P(t>1)=a²/(1+a²). For a=0.05/0.1/0.5, the respective probabilities are approximately 0.2494%/0.9901%/20%. These values are conditional calculations from the formula. Record the domain of u, boundary handling for t and a together when comparing training configurations; report fixed inference t=1 separately from the training sampling distribution.

**Authors.** Yuhuan Yang; Xianwei Zhuang; Yuxuan Cai; Chaofan Ma; Shuai Bai; Jiangchao Yao; Ya Zhang; Junyang Lin; Yanfeng Wang

**Dates.** First submission: 2026-03-25 · Body updated: 2026-03-26

**Contribution.** Adapts an image-generation DiT to deterministic one-step mask generation, retains joint image generation and compares VAE mask readout with a dedicated segmentation head.

**Mechanism.** WAN2.1 DiT-1.3B replaces umT5 conditioning with frozen Qwen2.5-VL-7B. It concatenates an image-VAE latent shortcut with noise, decodes masks through the frozen VAE and trains with flow MSE. Sampling uses one step at t=1 with no CFG.

**Models and foundations.** Alongside the approximately 1.3B trainable DiT are a frozen 7B vision-language conditioner and a VAE. Removing external SAM retains a pixel readout and the costs of these components.

**Training and supervision.** Trains the full DiT with a 1:1 segmentation/generation mixture: COCO-Stuff/ADE/PASCAL, the RefCOCO family and DiffusionDB/BLIP3o, among others. Uses 8K iterations, batch 1024 and lr 5e-5 → 1e-5; complete GPUh is unreported.

**Complete budget.** One step refers to DiT sampling. ReasonSeg additionally uses a VLM to clarify the query first, adding a separate pipeline stage. Noise-sampling a=.05/.1/.5 and the VAE shortcut have substantial effects.

**Controlled results.** ReasonSeg val is 51.1 gIoU/50.9 cIoU and test 52.3/45.8. RefCOCOg val/test is 77.2/78.2 mIoU and 75.6/76.5 oIoU. The a=.05/.1/.5 ablation gives 77.7/73.7/57.5; removing the latent shortcut gives 72.4. Mixed generation gives 77.7 versus 76.7.

**Protocol and denominators.** Equation 7 defines t=a*sqrt(u/(1-u)). A full uniform u in [0,1) permits t>1, whereas the body describes t in [0,1]. Actual truncation/resampling remains unspecified; this is a formula/implementation condition.

**Output interface.** MLLM conditioning → continuous DiT latent → frozen VAE raster. Count generator steps separately from query-reasoning calls.

**Comparative setting.** Compare with OVB RGB-color readout and LLMSeg spline rasterization, checking structural error sources, external query rewriting and separately retained generation capability.

**Conditions and limitations.** Some ReasonSeg columns are below LISA. Small-sample PCA illustrations leave general mask linear separability unestablished. Full-system latency, training hardware and sampling-range handling are unspecified.

**Tasks and benchmarks.** ReasonSeg, RefCOCO/+/g, semantic segmentation and image generation; retain mIoU/oIoU and gIoU/cIoU separately for their respective tables.

**Relevant sections.** Sections 2–3, Tables 1–6 and sampling Equations 6–7; the documented formulation leaves handling of the full t range unspecified.

## TrajSeg: Learning Trajectory-Aware Multimodal Large Language Models for Video Reasoning Segmentation

2026-03-23 · first submission · arXiv 2026 · Read version: 2603.21488v1

[Paper](https://arxiv.org/abs/2603.21488) · [PDF](https://arxiv.org/pdf/2603.21488v1) · [Code](https://github.com/haodi19/TrajSeg) · [Body](https://arxiv.org/html/2603.21488v1) · [Venue](https://arxiv.org/abs/2603.21488)

**Task and protocol:** TrajSeg Bi-Align alone changes ReVOS referring/reasoning J&F from 53.0/42.8 to 54.4/43.5. Preserve the source paragraph trend description separately from its table entries. With keyframes KF=1/5/10, adjacent-mask IoU is 67.9/62.6/58.8 and J&F is 50.9/51.0/50.7, showing separate changes in temporal-consistency proxies and segmentation quality. Retain whole-video context access, image/video supervision, captioning GT trajectories and memory-retention scope when comparing keyframe counts and complete inference costs.

**Authors.** Jingnan Luo; Mingqi Gao; Jun Liu; Bin-Bin Gao; Feng Zheng

**Dates.** First submission: 2026-03-23 · Body updated: 2026-03-23

**Contribution.** Adds trajectory-to-text training to text-to-trajectory learning, converts trajectory tokens to framewise prompts and unifies keyframe and memory-propagation decoding.

**Mechanism.** TRJ hidden states represent a target trajectory. ROI-Align features from GT trajectories supervise caption training; inference needs no GT trajectory. FCI cross-attends to framewise visual features. A SAM2-style unified decoder uses semantic prompts on keyframes and memory on other frames. All keyframe predictions are retained, alongside only recent non-keyframes. Training combines CE, pixel BCE/Dice and presence BCE.

**Models and foundations.** LLaVA-7B with a SAM2-style mask decoder, vision/trajectory encoders, FCI and a memory generator.

**Training and supervision.** Image training lasts 10 epochs and video training 14 epochs, with 4 GPUs, batch 80 and lr 3e-4. In video training, 20% tracking bypasses the MLLM; the remainder is split equally between grounding and captioning, with ReVOS used only for grounding. Image data include ReasonSeg, and video data include RefYTVOS/MeViS/ReVOS, so ReVOS evaluation uses task training.

**Complete budget.** MLLM image/frame resolution is 224². Main experiments use 5 keyframes; the 10-epoch ablation differs from full 14-epoch training. The unified design is listed as 224 MB smaller; the source mixes parameter and MB units, so retain 224 MB without converting it to 224M parameters. Complete FPS, GPU models and costs are unreported.

**Controlled results.** With the same 10-epoch setting in Table III, the two components change ReVOS referring 53.0 → 55.0 and reasoning 42.8 → 45.5. Full Table II reports reasoning 46.1/overall 51.1. With 1/5/10 keyframes, reasoning is 46.2/46.1/45.6 and adjacent-frame IoU is 67.9/62.6/58.8.

**Protocol and denominators.** The text describes a referring loss from Bi-Align, while Table III shows Bi-Align alone increasing 53.0 → 54.4; preserve each table/configuration separately. Adjacent-mask IoU measures stability, with target-identity correctness requiring its own measure. Whole-video context followed by framewise memory gives an offline-context protocol.

**Output interface.** TRJ trajectory token → FCI framewise semantics → unified mask/memory decoding.

**Comparative setting.** Compare GLUS global context, TCoVP explicit entity/temporal chains and PSG predicate states. Measure trajectory continuity, correct identity and current predicate satisfaction separately.

**Conditions and limitations.** Sampling may miss short events. Memory retains every keyframe prediction, leaving a constant total-storage bound unestablished. Caption training uses GT trajectories and text, adding supervised data costs. Ambiguous, similar objects remain localization failures.

**Tasks and benchmarks.** ReVOS referring/reasoning; RefYTVOS, RefDAVIS and MeViS; text, trajectory and first-frame-mask supervision are distinct.

**Relevant sections.** 2603.21488v1: Sections III–IV, Tables I–V; Bi-Align/FCI and failure analysis.

## SELF1E: Rethinking MLLM Itself as a Segmenter with a Single Segmentation Token

2026-03-19 · first submission · CVPR 2026 · Read version: 2603.19026v1

[Paper](https://arxiv.org/abs/2603.19026) · [PDF](https://arxiv.org/pdf/2603.19026v1) · [Code](https://github.com/ANDYZAQ/SELF1E/tree/4b9c56557600a06f04afe973ab23e378c091e379) · [Body](https://arxiv.org/html/2603.19026v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Rethinking_MLLM_Itself_as_a_Segmenter_with_a_Single_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** SELF1E uses InternVL3-2B/8B, with bidirectional image-token/SEG interaction for segmentation. Record segmentation attention and VQA input templates by task. The 2B/8B recipes use LoRA ranks 128/64, learning rates 1e-4/6e-5 and total accumulated batch 160. Separate vanilla one-epoch mixed training from the SEG resampling version, jointly reporting per-class query counts, effective training samples, pixel resolution and measured general VQA results. Measure the single-SEG interface separately from complete system computation.

**Authors.** Anqi Zhang; Xiaokang Ji; Guangyu Gao; Jianbo Jiao; Chi Harold Liu; Yunchao Wei

**Dates.** First submission: 2026-03-19 · Body updated: 2026-03-19 · Formal publication year: 2026

**Contribution.** Multiplies a single SEG representation by high-resolution image features to produce masks; residual feature restoration and amplification address localization losses from visual compression.

**Mechanism.** RFR restores spatial resolution with uncompressed encoder features and fuses residual compressed visual features from before and after the LLM. RFA reconstructs and amplifies residuals through an MLP plus Pixel-Unshuffle. Matrix multiplication of SEG with fused pixel features predicts the mask. Custom attention allows bidirectional image interactions and access to SEG.

**Models and foundations.** InternVL3-2B/8B, with RFR/RFA and pixel supervision in place of an external dedicated mask decoder.

**Training and supervision.** LoRA r=128 for 2B and 64 for 8B, AdamW with cosine scheduling, lr 1e-4/6e-5, total batch 160, on A100/4090. The base version uses approximately 561k mixed examples for 1 epoch. The SEG-specific version upsamples RES 20×, semantic segmentation 6× and ReasonSeg 6× to approximately 2.4M effective examples. The pinned example launcher uses four GPUs, per-device batch 5 and 8 accumulation steps, totaling 160; its 2B LoRA rank/alpha are 128/256. The Python entry defaults to 8/16, so launcher overrides matter. The enabled evaluation-script splits are a subset of the paper tables.

**Complete budget.** Table 12, on the same RTX4090: 8B uses 105 ms, 9.52 FPS and 17.7 GB; LISA-7B uses 250 ms/4 FPS/19.2 GB and UFO-7B 961.5 ms/1.04 FPS/14.4 GB. Model and input-processing differences remain, so these are system comparisons with multiple changed components.

**Controlled results.** Table 3, SELF1E-8B ReasonSeg val is 65.9/69.7 and test 65.7/67.0 gIoU/cIoU. Table 4 A150 is 50.2 mIoU with target-data training and 24.0 for the version excluding it. Table 9, InternVL3-8B → SELF1E: TextVQA 78.9 → 72.3, MMB-en 83.4 → 74.6 and VizWiz 63.4 → 69.9.

**Protocol and denominators.** Separate base and SEG-resampled versions. In open-vocabulary tables, the asterisk marks exclusion of target data from training. Independent class queries followed by maximum similarity require a class-dependent call budget. A single SEG still relies on the complete output pathway and high-resolution feature processing.

**Output interface.** Single SEG × residual-restored high-resolution image features → pixel mask.

**Comparative setting.** Distinguish UFO continuous multi-mask retrieval and STAMP parallel patch classification. The system retains added feature modules, pixel supervision and multi-turn constraints while removing the external dedicated decoder.

**Conditions and limitations.** The authors state that custom attention obstructs autoregressive and multi-turn reasoning, requiring predefined text templates or separate text generation and segmentation. OCR/complex-knowledge reasoning declines; finer spatial alignment has a task-specific VQA trade-off.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg, gRefCOCO, A150/Pascal and other open-vocabulary settings, plus VQA.

**Relevant sections.** Sections 3.2–3.4, Equations 1–6; Sections 4–5, Tables 1–4; Section 8.1, Table 9; Tables 8/12 for training/speed; Limitations.

## TerraScope: TerraScope: Pixel-Grounded Visual Reasoning for Earth Observation

2026-03-19 · first submission · CVPR 2026 · Read version: 2603.19039v1

[Paper](https://arxiv.org/abs/2603.19039) · [PDF](https://arxiv.org/pdf/2603.19039v1) · [Body](https://arxiv.org/html/2603.19039v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Shu_TerraScope_Pixel-Grounded_Visual_Reasoning_for_Earth_Observation_CVPR_2026_paper.html)

**Task and protocol:** TerraScope-Bench has 3,837 items: coverage, absolute area, area ranking and boundary relations each contribute 855, distance contributes 129 and building change 288. GT masks derive spatial quantities and multiple-choice questions before language rewriting and human checks. Report answer accuracy separately from grounding IoU. The model reinjects visual tokens when predicted masks cover over 50% of their spatial cells. Preserve optical/SAR fusion and the Softmax normalization/averaging axes as source-specific formula conditions; interpret actual routing within the recorded implementation uncertainty.

**Authors.** Yan Shu; Bin Ren; Zhitong Xiong; Xiao Xiang Zhu; Begüm Demir; Nicu Sebe; Paolo Rota

**Dates.** First submission: 2026-03-19 · Body updated: 2026-03-19 · Formal publication year: 2026

**Contribution.** For remote-sensing spatial QA, iteratively feeds visual evidence from segmented regions back into the MLLM and combines optical/SAR semantic routing.

**Mechanism.** InternVL3 produces SEG and SAM2 generates a mask. Visual tokens with over 50% coverage are inserted into KV, up to 128 tokens per step, without image re-encoding. Training feeds back GT masks; inference feeds back predicted masks.

**Models and foundations.** InternVL3 plus SAM2, approximately 8.3B total including approximately 0.228B SAM parameters; segmentation interaction and dual-modality fusion share a remote-sensing model.

**Training and supervision.** Uses 2M RES plus 1M TerraCoT, including 250K teacher CapCoT examples. GT-feedback training and predicted-feedback inference have a distribution gap. Shared supervision for mask reasoning chains and answers leaves independent faithfulness untested.

**Complete budget.** On one A100 at batch 1, reported latency is 2.48 s versus InternVL3 0.85 s. With 1/2/3 masks plus memory, usage is approximately 22.4/23.1/24.2 GB. The relation between body two-stage lr 2e-5/1e-5 and batches 8/2, and appendix lr 4e-5/overall batch 32, is incompletely specified.

**Controlled results.** TextCoT + Seg achieves 60.6 overall, + Box 62.8, and the full system 68.9; InternVL3 trained on the same TerraCoT achieves 54.9. Mask IoU for correct/incorrect answers is .628/.443 with correlation r=.607. Concatenation CA 74.5/BRD 81.2 is slightly above the selected 74.3/80.7.

**Protocol and denominators.** Report QA accuracy and segmentation IoU separately. Their correlation leaves the mask-to-answer causal explanation open. Equation 4 omits the Softmax axis: normalization along the subsequently averaged text axis would yield a constant mean, making the implemented axis consequential for interpreting the router.

**Output interface.** SEG → mask-selected visual tokens → KV evidence feedback. The 128-visual-token cap applies per step, with total context and system compute counted separately.

**Comparative setting.** Like SegAnswer region-patch feedback, this interleaves visual evidence. Compare GT-feedback training, supervision stages and complete call costs.

**Conditions and limitations.** The unspecified formula axis and differing training configurations limit interpretation of the stated recipe. Selected test fusion CA is 72.3 versus optical-only 73.2, showing a setting-specific fusion trade-off.

**Tasks and benchmarks.** TerraScope evaluation contains 3,837 items across 6 spatial tasks; some MCQs derive from GT masks. Evaluate optical and SAR fusion separately.

**Relevant sections.** Sections 3–5 and embedded Appendices C/F/G; Equation 4, fusion ablations, mask quality for correct/incorrect answers and efficiency.

## WeatherReasonSeg: WeatherReasonSeg: A Benchmark for Weather-Aware Reasoning Segmentation in Visual Language Models

2026-03-18 · first submission · arXiv 2026 · Read version: 2603.17680v1

[Paper](https://arxiv.org/abs/2603.17680) · [PDF](https://arxiv.org/pdf/2603.17680v1) · [Body](https://arxiv.org/pdf/2603.17680v1) · [Venue](https://arxiv.org/abs/2603.17680)

**Task and protocol:** WeatherReasonSeg counts 44,721 image-query pairs. Synthetic rain/snow/fog each have 2,937 pairs; real rain/snow/fog/night have 8,680/9,545/7,465/10,220. Stratify real/synthetic data, weather severity and five query types. gIoU averages item overlaps and cIoU pools pixel intersections/unions. Interpret same-image queries and shared synthetic sources as dependent groups. The arXiv journal-reference field lists ECCV 2026 as author-supplied conference information, kept separate from formal confirmation and the current preprint classification.

**Authors.** Wanjun Du; Zifeng Yuan; Tingting Chen; Fucai Ke; Beibei Lin; Shunli Zhang

**Dates.** First submission: 2026-03-18 · Body updated: 2026-03-18

**Contribution.** Uses controlled synthetic weather and real adverse weather to test implicit-query segmentation robustness across reasoning dimensions.

**Mechanism.** Generates rain/snow/fog at 3 intensities on original ReasonSeg images while retaining queries and masks. For real ACDC data across 4 weather conditions, existing masks guide LLM query generation across 5 dimensions; human/model filtering selects visible, unambiguous, same-target queries. This is a benchmark without a new trained model.

**Models and foundations.** Evaluates Grounded-SAM, LISA, Seg-R1 and Seg-Zero; GT-position-prompted SAM2 is a separate conditional reference.

**Training and supervision.** Benchmark construction/evaluation retains original synthetic annotations; real data use ACDC masks and query generation/filtering. The 44,721 count denotes image-query pairs, with unique images counted separately.

**Complete budget.** Synthetic data contain 8,811 pairs and real data 35,910 pairs. Weather/intensity variants of the same image and multiple queries for a target are correlated. Complete LLM annotation costs and same-hardware whole-system latency are unreported.

**Controlled results.** Table 2, Seg-Zero-7B clean test 57.5/52.0 g/c → heavy fog 49.9/44.0 and heavy snow 45.7/39.7. Seg-R1 fog test gIoU rises from light 46.9 to medium 47.8, demonstrating a nonmonotonic cell. Table 3 night Seg-Zero is 28.9/29.4 versus GT-prompted SAM2 74.8/84.4.

**Protocol and denominators.** Separate real/synthetic data, weather/intensity, 5 query dimensions and g/cIoU. Bbox-only Seg-Zero* measures GT-box IoU, a distinct endpoint from mask IoU and from an isolated semantic-reasoning test. GT-position SAM2 receives privileged localization information. The paper defines gIoU as mean per-image IoU and cIoU as cumulative intersection divided by cumulative union. Its 44,721 image–query pairs comprise 8,811 synthetic and 35,910 real pairs. Queries about the same target are dependent.

**Output interface.** Image plus implicit query → original-model mask; weather/dimension stress testing.

**Comparative setting.** Treat it as an out-of-domain robustness benchmark in the annual collection. Keep model evaluation distinct from the GT-prompted reference.

**Conditions and limitations.** Weather-related decline alone leaves CoT logic damage unidentified. A GT-position tool reference also leaves visual-representation bottlenecks open. Rainy Function/Requirement cIoU is 41.2/31.8, a 9.4-percentage-point gap. Multiple correlated queries require care when defining independent statistical units.

**Tasks and benchmarks.** Synthetic rain/snow/fog each have 2,937 pairs; real rain 8,680, snow 9,545, fog 7,465 and night 10,220. The 5 dimensions are function/application/structure/relationship/requirement.

**Relevant sections.** 2603.17680v1 PDF: Section 3, dataset construction; Section 4, Tables 1–4; main-text pp. 5–14.

## StAR: StAR: Segment Anything Reasoner

2026-03-15 · first submission · arXiv 2026 · Read version: 2603.14382v2

[Paper](https://arxiv.org/abs/2603.14382) · [PDF](https://arxiv.org/pdf/2603.14382v2) · [Code](https://github.com/ysj9909/StAR) · [Body](https://arxiv.org/html/2603.14382v2) · [Venue](https://arxiv.org/abs/2603.14382)

**Task and protocol:** StAR ReasonSeg-X has 1,169 samples with train/val/test counts 240/156/773; its four test reasoning categories contain 201/181/253/138. ReasonSeg-R combines original val/test and revises masks/queries with exclusions; report it separately from original test. Read version v2 dates to 2026-07-26 and first submission to 2026-03-15. The arXiv ECCV 2026 comment is author-reported, with existing formal fields retained. Preserve RES-then-ReasonSeg-X training, 32-response MV, all-rollout generation and selective-backpropagation budgets separately.

**Implementation scope:** Released star/star_s2 training entries route to the SAM worker, whose mask-IoU thresholds 0.3/0.5/0.7/0.8/0.9 define score levels 0–5. Stage2 accuracy is 2×matched-mask score, followed by format and non-repetition terms. The MV entry defaults to 32 responses and greedy IoU≥0.85 clustering, counting distinct response IDs. Within each cluster, default best selects by SAM score/area; consensus is a separate option.

**Authors.** Seokju Yun; Dongheon Lee; Noori Bae; Jaesung Jun; Chanseul Cho; Youngmin Ro

**Dates.** First submission: 2026-03-15 · Body updated: 2026-07-26

**Contribution.** Builds ReasonSeg-X/R and scales prompt-based reasoning segmentation through graded pixel rewards, extreme-advantage sampling and multi-response mask aggregation.

**Mechanism.** Outputs labels, bounding boxes and representative points for frozen SAM2. GRPO retains box/point and format rewards and bins GT-mask IoU into 0/1/2/3/4/5 rewards. REST generates 256 responses per question and updates on the highest/lowest 8 each. MV defaults to 32 responses, clusters masks at IoU 0.85 and selects with the modal instance count and SAM quality scores. Eq. 5 assigns 0–5 to IoU ≤.30, (.30,.50], (.50,.70], (.70,.80], (.80,.90], and >.90 respectively.

**Models and foundations.** Qwen2.5-VL-7B or Qwen3-VL-8B/32B with frozen SAM2-Large.

**Training and supervision.** First trains on 5k RES for 1 epoch, then 240 ReasonSeg-X examples for 10 epochs, excluding LISA++ reasoning-training data. LoRA rank 64/all-linear, no KL, lr 1e-5/5e-6 and batch 16. GT masks support pixel and box/point rewards, giving supervised reward information.

**Complete budget.** The 7B model trains on 8 × A6000 for 33 h versus VisionReasoner 29 h. Increasing REST rollouts from 16 to 256 changes iteration time from 170 to 364 s. Appendix Table S3, A6000: RS-X single response uses 147 tokens/3.7 s; MV uses 149 × 32 tokens/33.7 s. The 32B H200 latency requires a separate hardware comparison.

**Controlled results.** Table 1, 7B: original ReasonSeg test 67.5/61.3 g/c, RS-R 69.7/66.2 and RS-X 49.2/43.6; MV RS-X is 50.3/44.9. For 8B, RS-X rises from 57.9/50.1 to 59.6/53.1. Table 4, n=16/64/128/256 non-MV gIoU is 48.4/49.2/49.4/49.2, with nonmonotonic returns.

**Protocol and denominators.** RS-R revises 113 masks and 3 queries, removes 13 cases and combines old val/test, requiring a separate ranking from the original test. Report the 4 ReasonSeg-X reasoning categories and new splits independently. Separate multi-response MV from single-response results.

**Output interface.** Label/box/points → SAM2; optional 32-response mask voting.

**Comparative setting.** Distinguish training sampling, test-time parallel voting and IBIS sequential mask inspection/correction. Graded GT-pixel rewards differ from Seg-Zero geometry-only rewards.

**Conditions and limitations.** Label-first attention quality rises from 5.3 to 6.3%, leaving CoT faithfulness unestablished. MV adds substantial inference costs. REST backpropagates through fewer samples while still generating every candidate. Multi-hop/relation failures persist, and additional rollouts have configuration-dependent single-response accuracy.

**Tasks and benchmarks.** Original ReasonSeg test; ReasonSeg-R with combined/revised original val/test; ReasonSeg-X train 240/val 156/test 773; MMR includes part-level scenes.

**Relevant sections.** 2603.14382v2: Section 2; Sections 3.1–3.3; Section 4, Tables 1–4; Appendices A/G/I and Table S3.

## SPARROW: SPARROW: Learning Spatial Precision and Temporal Referential Consistency in Pixel-Grounded Video MLLMs

2026-03-12 · first submission · CVPR 2026 · Read version: 2603.12382v1

[Paper](https://arxiv.org/abs/2603.12382) · [PDF](https://arxiv.org/pdf/2603.12382v1) · [Code](https://github.com/RISys-Lab/SPARROW) · [Body](https://arxiv.org/html/2603.12382v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Alansari_SPARROW_Learning_Spatial_Precision_and_Temporal_Referential_Consistency_in_Pixel-Grounded_CVPR_2026_paper.html)

**Task and protocol:** SPARROW stage one updates cross-modal adapters and LoRA while freezing the visual backbone and pixel decoder. Stage two adds an independently pretrained class-agnostic proposer. Preserve paper detection-corpus and selected-source SA1B scope separately; paper 300-candidate and source topk100/up-to-100-boxes-per-token settings differ. Report training TSF supervision, optional inference TSF, candidate recall and final mask/FPS separately. Match detection pretraining, candidate count, threshold fallback and test evidence budgets for comparisons.

**Implementation scope:** The selected release freezes DDETR and ranks candidates by a product of powered COCO- and SA1B-branch scores. Training positives use IoU≥0.3 between candidate boxes and GT-mask bounding boxes. The selector fuses language/candidate features, adds ROI scores and selects boxes at sigmoid≥0.4, falling back to the highest-scoring candidate after an empty threshold selection. Stage2 entry defaults to top-k 100, at most 100 boxes per token and LoRA rank 8/alpha 16, alongside selector/ROI fusion training. Compare these separately with the paper 300-box and BOX/filter-only settings. The inspected detection-pretraining configuration also lists SA1B; record configuration and paper data scopes separately.

**Authors.** Mohamad Alansari; Naufal Suryanto; Divya Velayudhan; Sajid Javed; Naoufel Werghi; Muzammal Naseer

**Dates.** First submission: 2026-03-12 · Body updated: 2026-03-12 · Formal publication year: 2026

**Contribution.** Improves video-language segmentation with training-time trajectory-semantic aggregation and internal box proposals, as a plug-in for several RVOS backbones.

**Mechanism.** TSF uses first-frame GroundingDINO, CLDTracker, CLIP crops and Kmeans with 4 clusters to construct training semantics. A DDETR-style class-agnostic proposer on frozen SAM2 features supplies 300 boxes. BOX filtering/refinement precedes SEG decoding.

**Models and foundations.** Plug-ins for UniPixel/GLUS/VideoGLaMM. The internal proposer also receives box supervision from COCO, Objects365, OpenImages and V3Det; the design retains a detection module and detection data while removing an external detector at inference.

**Training and supervision.** Uses 30,646 videos and 45,231 QA examples. Stage 1 trains adapters/LoRA; stage 2 trains only BOX and filtering modules. Training-time TSF is the default, while test-time TSF is a separate configuration with added cost.

**Complete budget.** Offline TSF costs 51.9 A100 GPUh. Stage 1 + 2 training costs 112 GPUh versus baseline 80, with proposer pretraining incompletely included. Test-time TSF adds 0.093 + 0.020 × n × T seconds, approximately 18.1 s for 3 targets over 300 frames. GFLOPs/frame excludes autoregressive MLLM generation.

**Controlled results.** VideoGLaMM DAVIS improves 69.5 → 76.8. BOX without TSF gives 72.5, training TSF 76.8 and test TSF 77.7. End-to-end FPS changes VideoGLaMM 2.40 → 2.40, UniPixel 15.38 → 15.04 and GLUS 6.374 → 6.29.

**Protocol and denominators.** With 300 candidates, recall@0.5 is approximately 93% and recall@0.75 approximately 70%; match candidate budgets before comparing single-box regression. A result of 74.3 with 20% training identity noise tests that setting, with long-horizon identity drift requiring separate evaluation.

**Output interface.** Language-temporal semantics → BOX candidate filtering → SEG. Training trajectory cues and test-time online memory have distinct visibility.

**Comparative setting.** Compare against StreamingRVOS online semantic triggers and VIRST whole-video anchors using teacher-data visibility, 300-box recall and complete end-to-end costs.

**Conditions and limitations.** Detection pretraining and offline teachers add costs; optional test-time TSF is slower. Source-table VideoGLaMM J/F column orientation may differ from its original paper, so preserve the reported columns without swapping them.

**Tasks and benchmarks.** Ref-DAVIS17, Ref-Youtube-VOS and other video benchmarks; keep J&F, proposer recall and FPS including end-to-end generation tied to their respective tables.

**Relevant sections.** Sections 3–4 and embedded Appendices D/E/F, Tables 7–15; extra supervision, proposal recall, identity noise and cost ablations.

## WalkGPT: WalkGPT: Grounded Vision-Language Conversation with Depth-Aware Segmentation for Pedestrian Navigation

2026-03-11 · first submission · CVPR 2026 · Read version: 2603.10703v1

[Paper](https://arxiv.org/abs/2603.10703) · [PDF](https://arxiv.org/pdf/2603.10703v1) · [Body](https://arxiv.org/html/2603.10703v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Ibn_Sultan_WalkGPT_Grounded_Vision-Language_Conversation_with_Depth-Aware_Segmentation_for_Pedestrian_Navigation_CVPR_2026_paper.html)

**Task and protocol:** WalkGPT Depth Acc uses the multiplicative interval from 0.5×GT to 2×GT; AbsRel averages absolute relative error. Report both separately from pixel semantic mIoU. PAVE uses a 91-session SANPO subset with 85 training and 6 test sessions, approximately 100 frames per session. Count approximately 41K QA pairs separately from independent frames. Compare per-semantic-class minimum depth, merged same-class instances and QA/mask/depth outputs under their respective units, retaining the separate scope of real-navigation reliability validation.

**Authors.** Rafi Ibn Sultan; Hui Zhu; Xiangyu Zhou; Chengyin Li; Prashant Khanduri; Marco Brocanelli; Dongxiao Zhu

**Dates.** First submission: 2026-03-11 · Body updated: 2026-03-11 · Formal publication year: 2026

**Contribution.** Shares a SAM visual encoder and combines multiscale queries with calibrated SEG projection to jointly generate navigation language, region masks and textual distances.

**Mechanism.** MSQP aggregates 4 scales with 12/8/8/4 queries, 32 total, padded to 36 visual tokens. CTP expands SEG into multiple calibrated embeddings; InfoNCE aligns attention regions. Assessment/p/SEG/distance markers combine CE and pixel losses. Distance is learned autoregressively as text tokens.

**Models and foundations.** Shared SAM-ViTH with LISA/PixelLM-derived 7B/13B initialization and MLLM LoRA; approximately 14.1B total system parameters.

**Training and supervision.** MSQP is pretrained on ADE20K/RefCOCO, followed by PAVE training of MSQP/CTP/decoder/LoRA. GPT5-nano generates approximately 41k QA examples from real SANPO frames. Each of 91 sessions contributes 100 sampled frames: 85 sessions/approximately 8.5k training frames and 6 sessions/approximately 600 test frames.

**Complete budget.** Uses 10 epochs, batch 16 × accumulation 10, lr 2e-4 and 448² inputs. The body describes all training on a single H100 80GB, whereas embedded Section 6.2 gives 8 GPUs for approximately 6 h and approximately 1 h for 1k queries. These unresolved configurations remain separate cost statements.

**Controlled results.** 13B PAVE: 20.16 mIoU/32.71 Recall/48.95 DepthAcc; 7B: 19.95/31.55/41.97. Removing distance gives 20.01 mIoU but DepthAcc 38.77. SwinUNETR reaches 20.60 mIoU versus WalkGPT 20.16, with lower recall 30.65.

**Protocol and denominators.** DepthAcc accepts .5–2 times GT, a broad factor-2 range; δ1=1.25 is a distinct criterion. AbsRel is worse for 13B at 70.66 than 7B at 67.88. A unified semantic map ignores instance IDs; disconnected regions of the same class share the nearest distance.

**Output interface.** Shared pixel features → 36 visual tokens; calibrated SEG decoding plus textual distance.

**Comparative setting.** Compare medical centroid text and AG-VAS anomaly anchors by the geometric proxy: centroid, minimum distance and regional mask define different language–geometry consistency targets.

**Conditions and limitations.** Reflections mistaken for real obstacles can contaminate both text and masks. Approximately 20 mIoU indicates substantial remaining difficulty and a limited basis for reliable real-world navigation claims. Distinguish image-QA counts from scene-session counts; 32 queries padded to 36 tokens describe different stages.

**Tasks and benchmarks.** PAVE session-separated navigation QA/semantic masks and the RefCOCO family; depth is the minimum per semantic class, distinct from distance to an instance center.

**Relevant sections.** 2603.10703v1: Sections 3–4, Tables 1–5; embedded Sections 6.1–6.4/8.1, retaining the hardware discrepancy.

## DPAD: Discriminative Perception via Anchored Description for Reasoning Segmentation

2026-03-04 · first submission · CVPR 2026 · Read version: 2603.04002v1

[Paper](https://arxiv.org/abs/2603.04002) · [PDF](https://arxiv.org/pdf/2603.04002v1) · [Code](https://github.com/mrazhou/DPAD) · [Body](https://arxiv.org/html/2603.04002v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Discriminative_Perception_via_Anchored_Description_for_Reasoning_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** DPAD generates an anchored description after geometric localization, while its training-reward ROI uses a GT box. The paper activates a binary reward from a positive ROI-versus-whole-image CLIP similarity gap. Selected release source uses continuous sROI×max(0,sROI−sImage), with a manager summing additional geometric rewards. Preserve the caption-feature 77-token entry, GT crop permissions, binary/continuous recipes and shared-CLIP diagnostics separately. Match data and optimization budgets when comparing reasoning length and mask quality.

**Implementation scope:** The released seg_strict entry computes CLIP cosine scores for a GT-box crop and the full image, using caption reward sROI×max(0,sROI−sImage). Its manager sums reward-dictionary components. Retain the paper binary-gap reward separately. The selected caption-feature entry allows 77 tokens; match crop provenance, reward functions and other geometric components.

**Authors.** Tao Yang; Qing Zhou; Yanliang Li; Qi Wang

**Dates.** First submission: 2026-03-04 · Body updated: 2026-03-04 · Formal publication year: 2026

**Contribution.** Adds a target-anchored caption-relative semantic reward to GRPO geometry rewards, encouraging focused localization and shorter responses.

**Mechanism.** Generates think, a box/2 points and a caption. CLIP compares the caption with a GT-box crop and the whole image, using binary I(simROI−simAOI>0). Format and GT-box/point geometry rewards are added. SAM2 generates masks only from predicted geometry; CLIP is removed after training. Equations 3–6 use cosine similarities S1=sim(caption, ground-truth box crop) and S2=sim(caption, full image), Δ=max(0,S1−S2), and R_dpad=1[Δ>0]. The final reward sums format, geometry and this binary reward.

**Models and foundations.** Qwen2.5-VL-7B plus frozen SAM2-Large, with CLIP ViT-B/32 as the semantic scorer.

**Training and supervision.** Uses 3k RefCOCOg examples, GRPO batch 16/G8/lr 1e-6. Human CoT annotations are absent, while GT geometry and GT crops provide supervision. Hardware and total GPUh are unspecified for the corresponding version.

**Complete budget.** ReasonSeg test think tokens decrease from 111.90 to 68.52. Captions are also generated outputs; total tokens, wall-clock time and added training-time CLIP costs are incompletely separated. End-to-end acceleration requires these complete costs.

**Controlled results.** Reward ablation on test: baseline 57.7 gIoU/54.4 cIoU → binary 60.8/57.5; continuous difference declines to 57.6/54.3. Hard cases improve 45.19 → 47.48 but remain below easy cases 68.37 → 73.04. Tables 7/8 delimit the body claim that all variants improve.

**Protocol and denominators.** The caption is described as anchored to the model prediction, while Rdpad actually uses a GT-box ROI. This reward therefore includes ground-truth perceptual information beyond model-observable predicted crops. SNR/TSNR share CLIP space with the optimization scorer, limiting their independence as faithfulness measures.

**Output interface.** Think plus geometry plus caption → GT-crop-versus-whole-image CLIP reward → GRPO → SAM2.

**Comparative setting.** The binary reward exceeds raw difference in this paper's setting. Broader pixel/RL reward comparisons require matched geometry, pixel/semantic targets and normalization.

**Conditions and limitations.** The binary signal discards difference magnitude, with its advantage established for the current scale/recipe. Compare Dr-Seg quantile-based continuous rewards under matched baselines, data and metrics. GT-crop semantic preference may penalize targets requiring global context.

**Tasks and benchmarks.** ReasonSeg val/test, RefCOCO/+/g, attribute/relation/logic categories and easy/hard strata.

**Relevant sections.** 2603.04002v1: Section 3, Equations 1–6; Section 4, Tables 3–8; additional qualitative Sections 6–7.

## SDAM: Training-Free Spatio-temporal Decoupled Reasoning Video Segmentation with Adaptive Object Memory

2026-03-02 · first submission · AAAI 2026 · Read version: 2603.01545v1

[Paper](https://arxiv.org/abs/2603.01545) · [PDF](https://arxiv.org/pdf/2603.01545v1) · [Body](https://arxiv.org/html/2603.01545v1) · [Venue](https://ojs.aaai.org/index.php/AAAI/article/download/38413/42375)

**Task and protocol:** SDAM MDS changes Ref-DAVIS17 J&F from 73.4 to 76.0 and MeViS val_u from 54.4 to 55.8. Confidence weight a=0.75 is best on DAVIS and a=0.6 on ReasonVOS; global sampling with 1/2/3 keyframes scores 73.4/70.7/68.6 J&F. Choose parameters by task and sampling strategy, jointly reporting SAM predicted IoU, MLLM confidence, offline bidirectional propagation and actual calls. Retain its formal-metadata access exception and the original six-pair temporal-stability analysis scope.

**Authors.** Zhengtong Zhu; Jiaqing Fan; Zhixuan Liu; Fanzhang Li

**Dates.** First submission: 2026-03-02 · Body updated: 2026-03-02 · Formal publication year: 2026

**Contribution.** Combines motion-driven candidate sampling, joint MLLM/SAM confidence for frame selection and bidirectional Cutie object-memory propagation, without extra task fine-tuning.

**Mechanism.** Fixed anchors divide the video. Pixel-feature changes multiplied by Gaussian positional weights produce candidates. The MLLM outputs JSON positions and self-reported confidence; SAM supplies masks and predicted-IoU scores. A linear confidence combination selects a keyframe. Cutie encodes object memory and propagates both forward and backward through the whole video.

**Models and foundations.** Qwen2.5-family MLLM plus SAM and Cutie; the body leaves the exact MLLM scale incompletely specified.

**Training and supervision.** The task stage is training-free, with no new loss or optimization. Pretrained MLLM/SAM/Cutie retain their prior training and inference calls. Candidate settings, confidence weights and keyframe counts are chosen experimentally, adding selection costs.

**Complete budget.** Anchor spacing is floor(T/4); candidate selection needs whole-video features, followed by bidirectional propagation from 1 keyframe. The current body lacks complete hardware, end-to-end latency and an upper bound on candidate count. Inference costs require separate accounting from task training.

**Controlled results.** Table 4, Global → MDS: Ref-DAVIS17 J&F 73.4 → 76.0 and MeViS val_u 54.4 → 55.8. Table 6, global sampling with n=3/2/1 keyframes gives 68.6/70.7/73.4, showing decreasing accuracy with more keyframes here. Table 3 reports ReasonVOS 55.1 J&F.

**Protocol and denominators.** SAM scores are predicted IoU, distinct from test-time GT IoU. Joint weight a=0.75 is best on DAVIS and a=0.6 on ReasonVOS; the preferred MLLM weight is benchmark-dependent. Whole-video sampling and bidirectional keyframe propagation define an offline method.

**Output interface.** Motion candidates → text/predicted-mask-confidence frame selection → bidirectional Cutie object-memory propagation.

**Comparative setting.** Separate ORVOS causal-prefix access and GLUS whole-video context. Evaluate training-free operation, strict online access and total call costs as independent properties.

**Conditions and limitations.** The temporal-stability trend uses only 6 random text-video pairs, a smaller scope than full-test-set statistics. Self-reported confidence lacks comprehensive calibration analysis. A wrong selected frame may propagate error throughout the video; additional keyframes show negative returns in the reported configuration.

**Tasks and benchmarks.** Ref-YTVOS, Ref-DAVIS17, MeViS val_u, ReVOS and ReasonVOS.

**Relevant sections.** Method Equations 1–10; Tables 1–6/Figure 4; Sampling Strategy, Confidence Weight and Temporal Stability Analysis.

## HAMMER: HAMMER: Harnessing MLLM via Cross-Modal Integration for Intention-Driven 3D Affordance Grounding

2026-03-02 · first submission · CVPR 2026 · Read version: 2603.02329v1

[Paper](https://arxiv.org/abs/2603.02329) · [PDF](https://arxiv.org/pdf/2603.02329v1) · [Body](https://arxiv.org/html/2603.02329v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Yao_HAMMER_Harnessing_MLLMs_via_Cross-Modal_Integration_for_Intention-Driven_3D_Affordance_CVPR_2026_paper.html)

**Task and protocol:** HAMMER evaluates point-image affordance grounding. PIAD has over 7K point clouds, 23 object classes and 17 affordances; PIADv2 has 38.8K object instances, 43 classes and 24 affordances. Separate Seen, Unseen Object and Unseen Affordance by training visibility. PIADv2 aIOU gains over GREAT are 2.45/5.12/0.50 percentage points. Compare interaction-reference images, category priors and pointwise aIOU/AUC/SIM/MAE separately from 2D language segmentation, recording its 4-H20, LoRA16, batch64 training budget.

**Authors.** Lei Yao; Yong Chen; Yuejiao Su; Yi Wang; Moyun Liu; Lap-Pui Chau

**Formal title.** HAMMER: Harnessing MLLMs via Cross-Modal Integration for Intention-Driven 3D Affordance Grounding

**Dates.** First submission: 2026-03-02 · Body updated: 2026-03-02 · Formal publication year: 2026

**Contribution.** Uses an MLLM to interpret interaction-reference images and maps hierarchical semantics to 3D point-cloud affordance regions.

**Mechanism.** Qwen2.5-VL produces CONT and auxiliary affordance text from a reference interaction image and an object-category prior. PointNet++ hierarchical cross-attention, a global gate and multiscale lifting output per-point sigmoid regions, supervised with focal/Dice losses.

**Models and foundations.** Qwen2.5-VL-3B plus PointNet++; MLLM LoRA r16/alpha32 with frozen vision, using 2,048 input points. The interface is specialized to affordances and its reference inputs, rather than arbitrary-user-text 3D RES.

**Training and supervision.** Joint supervision uses interaction images, categories and affordance labels. Removing categories, removing affordance labels and freezing the entire MLLM separately test prior information and adaptation.

**Complete budget.** Uses 4 H20 GPUs, batch 64, 30 epochs and lr 1e-4; text/affordance weights are 1/2. Complete training GPUh and end-to-end inference latency are unreported; point-cloud-head-only timing has a narrower scope.

**Controlled results.** PIAD seen/unseen is 22.20/13.71. PIADv2 seen/unseen-object/unseen-affordance is 40.06/24.28/13.28 versus GREAT 37.61/19.16/12.78. Removing category priors gives unseen 12.35; additionally removing affordance labels gives 8.78. Frozen MLLM is 7.55 versus LoRA 13.71.

**Protocol and denominators.** Unseen-affordance gain is 0.50 percentage points. Seen GEAL 22.50 exceeds 22.20 under different input information, requiring a conditional comparison. Listen/lay/pour and other affordances have mixed results against GREAT.

**Output interface.** Interaction-image semantic hidden states → hierarchical point features → 3D affordance region; semantic inputs depend on specific task priors.

**Comparative setting.** Compare MV-GEL CAD face/edge localization and conventional 3D RES by target unit, image priors and point-/area-/length-weighted metrics.

**Conditions and limitations.** Interaction-reference images and category priors are test inputs, defining a different setting from text-only zero-shot open-instruction segmentation. Complete costs are unspecified, and averages conceal failures in individual affordance categories.

**Tasks and benchmarks.** PIAD/PIADv2 seen, unseen-object and unseen-affordance splits; report per-point aIoU separately for each split.

**Relevant sections.** Sections 3–4; embedded S1.1–1.2 and S2.4–2.5; per-affordance tables and category-prior ablations.

## AG-VAS: AG-VAS: Anchor-Guided Zero-Shot Visual Anomaly Segmentation with Large Multimodal Models

2026-03-01 · first submission · CVPR 2026 · Read version: 2603.01305v2

[Paper](https://arxiv.org/abs/2603.01305) · [PDF](https://arxiv.org/pdf/2603.01305v2) · [Code](https://github.com/xiaozhen228/AG-VAS) · [Body](https://arxiv.org/html/2603.01305v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Qu_AG-VAS_Anchor-Guided_Zero-Shot_Visual_Anomaly_Segmentation_with_Large_Multimodal_Models_CVPR_2026_paper.html)

**Task and protocol:** AG-VAS IoUano averages mask overlap over anomalous samples; IoUnor measures the fraction of normal samples assigned an entirely empty mask. Report AP and threshold-swept F1-Max separately. Training already includes anomaly supervision; interpret unseen target categories or medical domains through their splits. Measure industrial/medical samples, normal rejection and anomalous boundaries separately, matching deployment thresholds for false alarms and anomaly coverage. Retain Describe-Plus normal-appearance priors as input permissions.

**Authors.** Zhen Qu; Xian Tao; Xiaoyi Bao; Dingrong Wang; ShiChen Qu; Zhengtao Zhang; Xingang Wang

**Dates.** First submission: 2026-03-01 · Body updated: 2026-03-30 · Formal publication year: 2026

**Contribution.** Jointly decodes absolute anomaly and normal/anomaly-relative semantic anchors, separately evaluating anomaly regions and empty-mask rejection on normal images.

**Mechanism.** Token Refiner sends NOR/ANO/SEG hidden states to a bidirectional mask decoder. SPAM directs semantic tokens to pixel features. The final mask combines .5 absolute sigmoid and .5 relative softmax, with threshold .5. NOR supervision is the complement of the anomaly mask.

**Models and foundations.** LLaVA-OneVision-7B, SigLIP384, frozen SAM-ViT-H pixel encoder and SPAM/AGMD.

**Training and supervision.** LoRA rank 16 plus token embeddings/head and SPAM/AGMD. General segmentation, Anomaly-Instruct20K, Anomaly-Seg20K and VQA mix at .4/.25/.25/.1; anomaly anchors train only on the 2 anomaly sources.

**Complete budget.** Batch 80/lr 3e-4 on 4 × A100 40GB for approximately 30 h. MVTec averages 1.0 s/20.8 GB versus LISA retrained on the same OneVision at .97 s/19.9 GB, a latency/memory increase.

**Controlled results.** MVTec AP 51.0/F1max 52.7/IoUnor 87.7/IoUano 44.8; removing NOR/ANO gives IoUnor 52.1. Direct prediction gives 44.8, prior description 43.6 and external normal-appearance priors 45.1; SAM-FT anomaly IoU is 32.3.

**Protocol and denominators.** Zero-shot refers to unseen target classes/domains; the model already has anomaly supervision. IoUnor is the fraction of normal samples receiving completely empty masks, distinct from background-pixel IoU. F1-Max selects an optimal threshold; report it separately from fixed-.5 deployment.

**Output interface.** NOR/ANO/SEG multi-anchor decoding → absolute/relative mask fusion.

**Comparative setting.** Compare R2-Seg using rejection units, true-positive losses and available priors. Normal-image rejection and anomaly detection require separate endpoints.

**Conditions and limitations.** Explicit explanation has setting-dependent mask effects. Describe-Plus adds an external normal-appearance prior. DINOv3 gives anomaly IoU 49.4 versus SAM 44.8, but rejection 74.6 versus 87.7. Multiple defects and weak boundaries are frequently missed.

**Tasks and benchmarks.** Industrial MVTec-AD/KSDD2/RSDD and medical ISIC/ClinicDB/ColonDB; training/test classes are disjoint, with no medical training.

**Relevant sections.** 2603.01305v2: Sections 3–4, Tables 1–4; embedded Appendices B–E, Tables 6–7.

## GroundedSurg: GroundedSurg: A Multi-Procedure Benchmark for Language-Conditioned Surgical Tool Segmentation

2026-03-01 · first submission · arXiv 2026 · Read version: 2603.01108v1

[Paper](https://arxiv.org/abs/2603.01108) · [PDF](https://arxiv.org/pdf/2603.01108v1) · [Code](https://github.com/gaash-lab/GroundedSurg) · [Body](https://arxiv.org/html/2603.01108v1) · [Venue](https://arxiv.org/abs/2603.01108)

**Task and protocol:** GroundedSurg evaluates a single tool per image-query pair; multiple tool queries from one image share a visual source. Its task equation includes auxiliary boxes/points, while experiments predict boxes/centers with a VLM before frozen SAM. State spatial-prompt permissions by setting. Interpret Table 4 IoU@0.1/@0.3, BBox IoU, Mask IoU, NDE and Dice separately. For Qwen2.5-VL-7B, 0.52/0.33 are the two threshold entries and mask IoU is 0.20. Validate clinical generalization separately from pixel overlap.

**Method and resource protocol:** The paper and author Project organize approximately 612 images, 1071 tool-level annotations and 4 surgical procedures, evaluating image–query pairs. The documented pipeline predicts boxes and center points with a VLM, then uses SAM2/SAM3. Record spatial-prompt generation/input conditions, box IoU, normalized center distance and mask IoU/Dice separately. Preserve the metric-definition table’s IoU@0.5/@0.9 and the experimental tables’ respective threshold conventions.

**Authors.** Tajamul Ashraf; Abrar Ul Riyaz; Wasif Tak; Tavaheed Tariq; Sonia Yadav; Moloud Abdar; Janibul Bashir

**Dates.** First submission: 2026-03-01 · Body updated: 2026-03-01

**Contribution.** Builds a language-conditioned surgical-instrument instance benchmark and compares pipelines in which MLLMs predict boxes/points for frozen mask backends.

**Mechanism.** Qwen2.5-VL generates instrument queries from images and spatial annotations, followed by human/clinical review. Evaluated VLMs predict structured boxes/centers, then SAM2 or SAM3 produces final masks. Box localization and pixel readout are separate stages.

**Models and foundations.** General, medical and reasoning VLMs plus frozen SAM backends; all are evaluated zero-shot without benchmark-task fine-tuning. The body title uses Localization while the arXiv title uses Segmentation; preserve that distinction.

**Training and supervision.** Approximately 612 images/1071 instrument annotations come from ophthalmic, gastric, robotic, laparoscopic and other surgical datasets. Images may have multiple instrument queries, with 2 review rounds. There is no newly trained model or control equating all models' training sources.

**Complete budget.** Complete inference latency, GPUs, tokens and tool-call costs are unreported. A common backend controls only part of the pipeline; parameter count alone leaves budget equivalence unestablished.

**Controlled results.** Qwen2.5-VL-7B main-table mask IoU/Dice is .20/.20. VisionReasoner-7B is .26/.33, with BBox IoU .34. Switching SAM2 → SAM3 lowers Qwen .22/.26 → .20/.20 but raises VisionReasoner .17/.19 → .26/.33.

**Protocol and denominators.** Task formula f(I,T,B,C) includes auxiliary spatial inputs, while the experimental prose describes model-predicted boxes/points, leaving the actual input-exposure boundary incompletely specified. Metric definitions mention .5/.9 while the main table uses .1/.3. VisionReasoner IoU@.3 is .20 in the main table and .08 in the prompt table; retain them separately.

**Output interface.** Language query → VLM boxes/points → frozen SAM mask; evaluate grounding and pixel readout in stages.

**Comparative setting.** Complement MedREAL diagnostic QA and MedUP joint evidence success by first matching available spatial prompts, mask backends and clinical task units.

**Conditions and limitations.** Box/point generation, SAM decoding and clinical-reference interpretation require separate evidence. Equal parameter counts or medical pretraining have task-dependent effects. Dice measures region overlap; precise boundaries and clinical trustworthiness require additional endpoints.

**Tasks and benchmarks.** GroundedSurg instrument-level image-query pairs; record mask IoU/Dice, BBox IoU and NDE separately. Dataset size and coverage limit surgical generalization claims.

**Relevant sections.** Sections 2–3, main Tables 2–5; SAM2/SAM3 and 2 prompt ablations. Complete-budget appendix details are unavailable.

## Dr-Seg: Dr. Seg: Revisiting GRPO Training for Visual Large Language Models through Perception-Oriented Design

2026-02-25 · first submission · CVPR 2026 · Read version: 2603.00152v2

[Paper](https://arxiv.org/abs/2603.00152) · [PDF](https://arxiv.org/pdf/2603.00152v2) · [Code](https://github.com/eVI-group-SCU/Dr-Seg) · [Body](https://arxiv.org/html/2603.00152v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Dr._Seg_Revisiting_GRPO_Training_for_Visual_Large_Language_Models_CVPR_2026_paper.html)

**Task and protocol:** Dr-Seg maps raw box-IoU, target-count and point-location accuracy to ECDF quantiles in a FIFO history queue. Paper Eq.12 averages three dimensions; the selected service returns their sum. Its released buffer starts with 128 zero rows, has capacity 2,048, uses a right-inclusive ECDF and rounds to 1 decimal place, jointly affecting early reward scale. Match queue state, refresh/synchronization, format weights and base supervision. Record history-relative ranks separately from absolute mask quality.

**Implementation scope:** The selected quantile service initializes 128 zero rows, retains at most 2048 FIFO rows, and uses a right-closed ECDF rounded to 1 decimal place. Accuracy returns the sum of 3 coordinate quantiles, combined with format and non-repetition terms; retain the paper quantile mean separately. Record enqueueing, snapshot refresh, service synchronization, actual queue state and reward scale as training settings.

**Authors.** Haoxiang Sun; Tao Wang; Chenwei Tang; Li Yuan; Jiancheng Lv

**Dates.** First submission: 2026-02-25 · Body updated: 2026-03-05 · Formal publication year: 2026

**Contribution.** Encourages multiview exploration with look evidence prompts and applies GRPO to continuous box/count/point rewards normalized by historical quantiles.

**Mechanism.** Look is a generated visible-evidence description tag, with no additional crop or environment-tool call. A FIFO buffer of 2048 records maps each raw-accuracy dimension to its ECDF quantile, then averages the dimensions. Training also uses format and non-repetition rewards. Buffers synchronize at training end, with queues initialized empty.

**Models and foundations.** Qwen2.5-VL-7B plus frozen SAM2-Large, VERL/G8; the additional quantile service is used only during training.

**Training and supervision.** Approximately 7k multi-object VisionReasoner examples; 4 × H800, approximately 500 steps, lr 1e-6, batch 16 and KL .01. Rewards use GT boxes/counts/points, distinct from per-step GT-mask pixel rewards.

**Complete budget.** The 2048-entry queue spans approximately 16 steps. Appendix lengths of 77.8 → 148.3 are word counts, distinct from token counts. Complete end-to-end latency improvement is unestablished; longer responses may add inference costs.

**Controlled results.** On the reproduced VisionReasoner baseline, ReasonSeg val is 65.5 → look 66.1, rank 65.5 and joint 67.8. Raw continuous reward gives 64.4 versus rank 67.8. FIFO 8192 improves ID results but gives ReasonSeg 65.2 versus 2048 at 67.8. Keep test 65.6 separate from val 67.8.

**Protocol and denominators.** Some main-table baselines substitute cIoU when gIoU is unavailable, so macro-average rankings mix metrics. Detection AP ranks by box-area proportion as a confidence proxy, a different ordering from model confidence; appendix P/R/F1 provides a clearer complementary endpoint. The pinned static implementation returns r1+r2+r3, while Equation 12 averages 3 dimensions, changing accuracy-reward scale relative to format rewards. The implementation corresponding to the reported experiments is unspecified.

**Output interface.** Look evidence text plus GT geometry vector → historical ECDF quantile reward → GRPO → SAM2.

**Comparative setting.** DPAD binary semantic rewards can coexist with this normalization. Compare reward sources, normalization and data budgets before generalizing binary-versus-continuous behavior.

**Conditions and limitations.** Quantiles measure quality relative to history, with absolute quality requiring another scale. The simplified derivation without clipping/KL illustrates scale bias; equal weighting in full GRPO remains an additional condition. Adding only test-time CoT/look lowers results, separating formatting from learned gains.

**Tasks and benchmarks.** RefCOCO/+/g ID and ReasonSeg OOD; COCONut contains 665 images averaging 5.14 targets. COCO detection/counting uses separate protocols.

**Relevant sections.** 2603.00152v2: Sections 3–5, Tables 2/4–6; embedded Appendix A, Tables 7–10.

## ConverSeg: Conversational Image Segmentation: Grounding Abstract Concepts with Scalable Supervision

2026-02-13 · first submission · CVPR 2026 · Read version: 2602.13195v1

[Paper](https://arxiv.org/abs/2602.13195) · [PDF](https://arxiv.org/pdf/2602.13195v1) · [Body](https://arxiv.org/html/2602.13195v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Sahoo_Conversational_Image_Segmentation_Grounding_Abstract_Concepts_with_Scalable_Supervision_CVPR_2026_paper.html)

**Task and protocol:** ConverSeg has 1,687 evaluation samples: 1,194 SAM-seeded and 493 human-mask-source cases. Images come from COCO val; prompts average 7.6 words with standard deviation 1.2. The human set retains COCO instance/panoptic masks; the SAM set uses detector-box-prompted SAM2. Human reviewers accept/reject prompts, concept assignments and mask quality. Group conversational segmentation by the two mask sources, five concepts and positive/negative targets, retaining source reuse and ReasonSeg-transfer conditions separately.

**Authors.** Aadarsh Sahoo; Georgia Gkioxari

**Dates.** First submission: 2026-02-13 · Body updated: 2026-02-13 · Formal publication year: 2026

**Contribution.** Trains segmentation on conversational intent and positive/negative targets, supplies a benchmark with human queries and explicitly handles target-absent instructions.

**Mechanism.** Projects all text hidden states into SAM2 sparse prompts and EOS features into a dense prompt. This removes prior autoregressive generation of a long SEG reasoning chain while retaining language-encoding and SAM-decoding costs.

**Models and foundations.** Qwen2.5-VL-3B/7B with SAM2 Hiera-L; MLLM LoRA r16/alpha32, frozen SAM image encoder and trainable prompt/mask decoders.

**Training and supervision.** Pretraining uses 440K literal, 321K RefCOCO and 48K region examples. There are 106K positive conversations and an equal number of negatives; stage 2 mixes positive/negative/pretraining data at approximately 1/3 each. Generation starts from masks and then creates expressions; reviewers accept/reject AI queries while retaining existing boundaries.

**Complete budget.** The body gives 100K + 90K steps, batch 6/accumulation 8 and approximately 96 h on one A100-80GB. Appendix D.2 instead states 35K + 35K with accumulation 1, while Table 6 gives 100K + 90K. Preserve these conflicting configurations as separate statements.

**Controlled results.** For 3B, human expressions improve 56.5 → 67.4 while Ref average changes 75.1 → 74.5. Sparse prompts give 67.3 and adding dense prompts 67.4, a 0.1 gain. For 7B, human expressions reach 67.9, but affordance 63.5 is below 3B 64.4. ReasonSeg test gIoU is 52.2/57.0.

**Protocol and denominators.** Score human expressions and SAM-generated seeds separately, and report positive/negative targets independently. Excluding ReasonSeg training leaves possible overlap of other data sources as a separate issue. Conversational segmentation and independently retained general VQA are different capabilities.

**Output interface.** All-hidden-state sparse prompts plus EOS dense prompt → SAM2. Conversational semantics condition one decoding pass without explicit long-chain readout.

**Comparative setting.** Unlike InstructSAM parallel instance queries, ConverSeg improves intent-to-prompt mapping; independent multi-instance detection completeness requires separate evaluation.

**Conditions and limitations.** Review begins from existing COCO masks and AI suggestions, introducing selection effects in target discovery and annotation diversity. Scaling the model has task-specific returns. Training-step and accumulation discrepancies remain unresolved.

**Tasks and benchmarks.** Conversational evaluation: 1,687 items = 1,194 SAM-seeded + 493 human expressions, sourced from COCO val. Also RefCOCO-family results and transfer without ReasonSeg training.

**Relevant sections.** Sections 3–7, Tables 1–5; embedded Appendix C validation procedure and D.2 configurations; reflection, single-valid-object and bed/blanket ambiguity failures.

## Seg-ReSearch: Seg-ReSearch: Segmentation with Interleaved Reasoning and External Search

2026-02-04 · first submission · ICML 2026 · Read version: 2602.04454v1

[Paper](https://arxiv.org/abs/2602.04454) · [PDF](https://arxiv.org/pdf/2602.04454v1) · [Code](https://github.com/iSEE-Laboratory/Seg-ReSearch) · [Body](https://arxiv.org/html/2602.04454v1) · [Venue](https://proceedings.mlr.press/v306/liang26g.html)

**Task and protocol:** Seg-ReSearch OK-VOS contains 1,000 queries, 150 videos and 500 objects: 229 one-hop, 495 multi-hop and 276 relational. Query filtering depends on the selected LLM responses without search. Separate 100 manually annotated training examples from live test retrieval. Search time, result snapshots, call counts, tool versions and whole-video access jointly bound reproducibility. Retain selected-source TPR saturation, first-search semantic matching and GT geometric rewards under their respective entry points.

**Proceedings and version:** The PMLR page lists Seg-ReSearch on pages 73171–73186, with citation_publication_date 2026-09-29. Page-level publication metadata, the conference schedule and manuscript dates for the read 2602.04454v1 are tracked separately.

**Implementation scope:** With expert steps present, the selected OK-VOS manager uses 0.5×(IGR+TPR) for process reward. IGR compares the first text_search query with expert steps using MiniLM-L6-v2 and scores 1 for similarity strictly above 0.5. TPR uses p=0.7 and k=min(search count,10)+valid-answer flag, returning 1−(1−p)^k. Add this term to box IoU, box/point-error and GT-keyframe components.

**Authors.** Tianming Liang; Qirui Du; Jian-Fang Hu; Haichao Jiang; Zicheng Lin; Wei-Shi Zheng

**Dates.** First submission: 2026-02-04 · Body updated: 2026-02-04 · Formal publication year: 2026

**Contribution.** Alternates reasoning with external text/image search, then selects frames for video-target localization requiring fresh knowledge.

**Mechanism.** Starts with 6 low-resolution whole-video frames, calls search_text/image, appends retrieved evidence, selects a high-resolution keyframe and outputs boxes/points. Initial-query similarity > .5 to expert trajectories earns IGR. Format-valid actions earn TPR=1−(1−p)^min(k,M), alongside GT box/point and GT-area frame-selection rewards. Retrieved tokens carry no training loss.

**Models and foundations.** Qwen3-VL-Instruct-4B/8B; SAM2 for ReasonSeg/ReasonVOS and SeC for OK-VOS.

**Training and supervision.** Uses 100 human-annotated examples: 80 requiring search and 20 without search, with an E5-based custom training knowledge base and Google API at test time. The 4B model trains for 100 epochs without KL, the 8B for 120 epochs with KL .01; global batch 16/mini-batch 8. The 100-example count is distinct from update count.

**Complete budget.** 8 × A6000; response budget 6144 comprises generation 4096 and feedback 2048. Defaults to at most 5 search rounds, each retrieving 3 texts + 1 image. Low-resolution input is 448² and keyframes 864². Complete API/retrieval latency and whole-system wall-clock time are unreported.

**Controlled results.** OK-VOS 8B: base 35.8, same API/prompt 37.6 and full system 50.0 J&F. For 4B, sparse/rigid/hierarchical rewards give 41.3/43.6/46.0. Search-round maxima of 1/5/10 give 42.6/50.0/50.4; text/image counts 3+1 versus 3+3 give 50.0/50.8.

**Protocol and denominators.** OK-VOS excludes queries answerable without search by selected LLMs, defining a model-dependent knowledge filter. Cross-dataset scores also change SeC/SAM2 backends, confounding a retrieval-only attribution. Whole-video context is an offline setting. Search results change over time; retain retrieval dates/snapshots for comparable testing.

**Output interface.** Alternating search evidence → keyframe plus box/point → video-mask propagation.

**Comparative setting.** Distinguish VideoSEG-O3 acquisition of new visual evidence and Omni local rewriting; external-knowledge retrieval adds its own budget.

**Conditions and limitations.** Bounded TPR still positively rewards format-valid, uninformative searches, leaving reward hacking possible. SFT changes GLUS 29.6 → 16.5 under this recipe, a configuration-specific counterexample. GT geometry, expert initial queries and offline knowledge-base construction remain supervision/cost inputs.

**Tasks and benchmarks.** New OK-VOS: 1000 queries/150 videos/500 objects, with 229 one-hop, 495 multi-hop and 276 relational queries; also ReasonSeg and ReasonVOS.

**Relevant sections.** 2602.04454v1: Section 3, Equations 1–7; Section 4; Section 5, Tables 1–9; embedded Appendices A/C, Table 10.

## MedSAM-Agent: MedSAM-Agent: Empowering Interactive Medical Image Segmentation with Multi-turn Agentic Reinforcement Learning

2026-02-03 · first submission · arXiv 2026 · Read version: 2602.03320v1

[Paper](https://arxiv.org/abs/2602.03320) · [PDF](https://arxiv.org/pdf/2602.03320v1) · [Code](https://github.com/CUHK-AIM-Group/MedSAM-Agent) · [Body](https://arxiv.org/html/2602.03320v1) · [Venue](https://arxiv.org/abs/2602.03320)

**Task and protocol:** MedSAM-Agent combines final IoU and Dice with process terms for cumulative positive IoU gains, peak-to-final degradation and tool-sequence length, clipping the weighted quality/process combination to [0,1]. Evaluate positive gains, terminal degradation and call costs separately. Training uses GT-derived simulated trajectories and 9K difficult RL examples; deployment stopping follows visual feedback. Separate single-round GT point/box tool references, cross-tool transfer and new-patient/external-clinical validation, retaining the large SFT trajectory budget.

**Authors.** Shengyuan Liu; Liuxin Bao; Qi Yang; Wanting Geng; Boyun Zheng; Chenxin Li; Wenting Chen; Houwen Peng; Yixuan Yuan

**Dates.** First submission: 2026-02-03 · Body updated: 2026-02-03

**Contribution.** Cold-starts from simulated-expert mixed box/click trajectories, then learns medical multi-turn segmentation and stopping with terminal-quality and process-cost rewards.

**Mechanism.** Each round observes the image overlaid with the current mask and outputs a box, positive/negative point or stop. MedSAM2/IMIS retains prompt history. A distance transform over the largest GT-error component generates trajectories, filtered by per-step IoU gain ≥ .04, at most 5 resamples and terminal IoU > .7. RL combines format, terminal IoU/Dice, summed positive gains, post-peak decline and call count. Equation 5 clips the combined quality-plus-process term to [0,1] before weighting it with the format term.

**Models and foundations.** Qwen3-VL-8B with MedSAM2/IMISNet/SAM2.1-Base interactive tools.

**Training and supervision.** SFT uses 449,133 MedSAM2 or 519,515 IMIS simulated trajectories, distinct from real clinician click logs. RL uses 9k difficult 3–5-round examples. SFT: 4 epochs/batch 64/lr 1e-5. RL: batch 8/group 8/lr 1e-5, training the LLM with frozen visual encoder/projector and no explicit think output.

**Complete budget.** 8 × H20 96GB, 1024² inputs and at most 5 rounds; box jitter ±5 px and click σ=2 px. Mean complete tool rounds are 2.11. Count image re-encoding and tool calls each round when assessing full-system latency.

**Controlled results.** Table 3: SFT hybrid IoU .686/2.35 rounds → SFT+RL .705/2.11; RL-only .593/2.23. Removing overshoot gives .693/2.24, removing cost .696/2.26. Table 1 MedSAM GT-box average IoU .797 exceeds agent .705, limiting a universal advantage over static prompting.

**Protocol and denominators.** GT-center/box references are privileged single-round prompts, with other interaction policies potentially accessing different information. Cross-tool BTCV MedSAM2-based performance is .690 IoU and substitution with IMIS gives .682: this tests tool transfer, separate from unseen patients/modalities.

**Output interface.** Image/target plus mask feedback → box/positive-or-negative point/stop → interactive tool.

**Comparative setting.** Align with IBIS task-specific annotation and iterative mask inspection. Treat correct stopping, pixel quality and clinical validity as separate outcomes.

**Conditions and limitations.** Summing positive gains leaves some intermediate declines unpenalized, so monotonic improvement/optimal stopping requires separate evidence. Clinical-fidelity rewards chiefly use IoU/Dice and cost proxies, with clinical outcomes outside that validation. Retain GT filtering of simulated experts and the large SFT data budget.

**Tasks and benchmarks.** 21 datasets across 6 modalities: CT/MRI/X-ray/US/Fundus/Endoscopy; BTCV/PolypGen cross-tool transfer.

**Relevant sections.** 2602.03320v1: Section 3; Section 4, Tables 1–3; embedded Appendix B, Equations 8–10 and implementation settings.

## Refer-Agent: Refer-Agent: A Collaborative Multi-Agent System with Reasoning and Reflection for Referring Video Object Segmentation

2026-02-03 · first submission · CVPR 2026 · Read version: 2602.03595v2

[Paper](https://arxiv.org/abs/2602.03595) · [PDF](https://arxiv.org/pdf/2602.03595v2) · [Code](https://github.com/iSEE-Laboratory/Refer-Agent) · [Body](https://arxiv.org/html/2602.03595v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Refer-Agent_A_Collaborative_Multi-Agent_System_with_Reasoning_and_Reflection_for_CVPR_2026_paper.html)

**Task and protocol:** Refer-Agent ReasonVOS J&F increases by 5.3 percentage points from 64.5 when MAX_TURN goes from 0 to 4; record quality and latency separately as turns increase further. With matched backbones, report frame selection, intent analysis, box grounding and two-stage reflection, separating merged-agent variants from the full system. Budget paper reflection turns separately from released defaults of 3 frame-selection updates, 3 description updates and 3 retries per call. Retain expression coverage, zero-filled missing frames and query-generated expected-QA-answer provenance under inherited source conditions.

**Implementation scope:** The selected ReasonVOS scripts map per-video CLIP scores to 1–10 and retain 5 frames using 0.3 CLIP plus 0.7 MLLM scores. Release defaults allow 3 frame-update iterations, 3 description-update iterations and 3 retries per call; account for these separately from paper reflection rounds. QA preprocessing generates attribute questions from query text, with fixed Yes reference answers for type 3. Visual answering receives questions/options; answers from the boxed image are compared with cached references, and an erroneous-box fraction>0.3 triggers description updates. Evaluation averages frame-level J/F first and then recorded expressions. Expressions enter the queue when their prediction directory exists; missing frames within a directory receive zero masks. Report expression/frame coverage and QA answer counts in comparisons.

**Authors.** Haichao Jiang; Tianming Liang; Wei-Shi Zheng; Jian-Fang Hu

**Dates.** First submission: 2026-02-03 · Body updated: 2026-02-06 · Formal publication year: 2026

**Contribution.** Refines video-object localization through coarse-to-fine frame selection, dynamic visual mosaics and two-stage existence/consistency reflection, followed by frozen-segmenter propagation.

**Mechanism.** CLIP segment sampling first selects 10 frames; MLLM fusion at .3 CLIP + .7 MLLM selects 5. A high-resolution main-frame mosaic supports intent analysis, and objectwise boxes prompt SAM2. Questioner/Responder checks visibility, completeness and attribute consistency; failed checks feed back to frame selection or descriptions, for at most 4 rounds.

**Models and foundations.** Ovis2.5-9B plus CLIP and SAM2; additional comparisons use Qwen2.5-VL-7B/Qwen3-VL-8B-Thinking.

**Training and supervision.** Requires no task fine-tuning; the frozen models retain their pretrained supervision. Whole-video processing with bidirectional propagation defines an offline-context method.

**Complete budget.** Experiments use an 8 × RTX3090 server. Table 5 sample timing excludes video loading; RTX3090 estimates for 0/2/4/6 rounds are 99/164/195/212 s. Include all agents and repeated visual inputs in total cost; the 9B parameter count describes only model scale.

**Controlled results.** ReasonVOS improves from 64.5 without reflection to 69.8 J&F at 4 rounds; 6 rounds drops to 69.3. Dynamic mosaics give 69.8 versus single frame 67.0/uniform sampling 67.7. ReVOS reasoning/overall/R is 57.7/61.3/28.6; GroundMoRe is 33.4.

**Protocol and denominators.** ReasonVOS and ReVOS are distinct datasets. For the paper's consistency ground-truth terminology, the pinned inference script obtains expected answers from query QA and answers questions on box crops. Exposure through the full data-generation chain remains unspecified; that terminology alone leaves GT-mask use undetermined.

**Output interface.** Textual intent → box → SAM2; query-attribute self-checks and frame reselection.

**Comparative setting.** Distinguish CoT-Seg single-image mask additions/subtractions and VisHarness learned tool policies. Compare reflection counts alongside full-system latency.

**Conditions and limitations.** Reflection has nonmonotonic returns. With the same Qwen2.5-VL-7B, 55.5 at 43.1 s differs in budget from RGA3 at 53.6/32.5 s. The merged-agent variant takes 160 s but scores 62.5; pair each variant's runtime with its own accuracy.

**Tasks and benchmarks.** ReasonVOS, ReVOS, MeViS, RefYTVOS and GroundMoRe; one query may refer to multiple objects.

**Relevant sections.** 2602.03595v2: Sections 3–4, Tables 1–6; relevant pinned-commit inference-script sections.

## CoT-Seg: CoT-Seg: Rethinking Segmentation with Chain-of-Thought Reasoning and Self-Correction

2026-01-24 · first submission · arXiv 2026 · Read version: 2601.17420v1

[Paper](https://arxiv.org/abs/2601.17420) · [PDF](https://arxiv.org/pdf/2601.17420v1) · [Body](https://arxiv.org/html/2601.17420v1) · [Venue](https://arxiv.org/abs/2601.17420)

**Task and protocol:** CoT-Seg ReasonSeg-Hard contains 75 test-source images and 213 image-query pairs selected for reasoning/segmentation difficulty. Without CoT, with CoT but zero correction, with 1 correction round and with 2 rounds, gIoU is 51.5/56.7/58.6/58.4 and cIoU is 53.5/54.4/57.4/57.3. Match this selected subset and GPT/host-tool budgets, reporting judge fallback, complete calls and main-dataset protocols separately. Preserve the source cIoU naming within its pixel-metric context.

**Authors.** Shiu-hong Kao; Chak Ho Huang; Huaiqian Liu; Yu-Wing Tai; Chi-Keung Tang

**Dates.** First submission: 2026-01-24 · Body updated: 2026-01-24

**Contribution.** Uses a reasoner to generate capability-compatible meta-queries; an evaluator inspects masks, proposes region additions/subtractions and can roll back. External retrieval is optional.

**Mechanism.** GPT4o generates text/box/point JSON through 4–8 coarse-to-fine self-questions; VisionReasoner-7B plus SAM-HQ executes them. An evaluator proposes positive/negative region queries, produces sP/sN and thresholds s+sP−sN, deciding when to stop or roll back. Decisions depend on model judgments without GT access.

**Models and foundations.** GPT4o reasoner/evaluator with VisionReasoner-7B/SAM-HQ; additional Gemma3-12B/Qwen2.5-VL-7B settings.

**Training and supervision.** The added framework updates no parameters; host VisionReasoner and segmentation tools retain prior supervision. ReasonSeg-Hard is a selected subset of test with 75 images/213 queries, with images and queries as distinct counts.

**Complete budget.** Main local hardware is RTX4090 24GB, while GPT4o reasoning runs in the cloud. Account separately for 4–8 self-questions, 1/2 mask-revision rounds and retrieval APIs. Unified total latency is unreported.

**Controlled results.** Hard g/c: without CoT 51.5/53.5 → CoT 56.7/54.4 → 1 round 58.6/57.4 → 2 rounds 58.4/57.3. Original test changes 66.0/58.8 → self-correction 66.7/60.4. The Qwen evaluator gives Hard 42.4/51.2 versus GPT 58.6/57.4.

**Protocol and denominators.** Hard selects multiple queries on 75 images from existing test; compare separately from all 779 test queries. The source expands cIoU as complete without supplying box CIoU. Retain the authors' pixel cIoU column, distinct from regression CIoU.

**Output interface.** Self-questioning → capability-compatible meta-query → segmenter → mask additions/subtractions/rollback.

**Comparative setting.** IC-Seg obtains intent clarification from a person. Here self-questioning/self-evaluation works from existing information, leaving absent user preferences unavailable for resolving a unique target.

**Conditions and limitations.** The second revision slightly lowers results. GT-free judge rollback has model-dependent quality; Qwen struggles to rank two masks, limiting transfer of the same correction policy to arbitrary reasoners. GPT4o, the pretrained host and cloud calls all contribute costs.

**Tasks and benchmarks.** ReasonSeg test/Hard and RefCOCO; optional retrieval demonstrations are separate from configurations in the main tables.

**Relevant sections.** 2601.17420v1: Section 3, Equations 1–9; Section 4, Tables 1–7; embedded Appendix E dataset construction.

## DR2Seg: DR²Seg: Decomposed Two-Stage Rollouts for Efficient Reasoning Segmentation in Multimodal Large Language Models

2026-01-15 · first submission · ICML 2026 · Read version: 2601.09981v2

[Paper](https://arxiv.org/abs/2601.09981) · [PDF](https://arxiv.org/pdf/2601.09981v2) · [Code](https://github.com/harrylin-hyl/DR2Seg) · [Body](https://arxiv.org/html/2601.09981v2) · [Venue](https://proceedings.mlr.press/v306/he26e.html)

**Task and protocol:** DR2Seg verifies target descriptions through two training-stage rollouts but runs only the first stage at deployment. With length anchor N0=55/45/35/25, reasoning-token counts are 44.4/26.9/20.2/70.7; N0=45 gives 68.5/65.8 gIoU/cIoU. Retain zero-accuracy-group length multipliers, short-description conditions and supervised GT geometric rewards by entry point. Separate SAM2/SAM3, 7K training and 239-example few-shot versions, measuring reasoning tokens, complete responses and wall-clock time separately.

**Proceedings and version:** The PMLR 306 proceedings page lists DR²Seg on pages 41151–41171. Its third author is Jian Zhikang, corresponding to Zhikang Jian in the read manuscript. The BibTeX range 2026-07-06 to 2026-07-11 denotes the ICML conference dates; the individual publication day remains empty.

**Implementation scope:** Two-stage rollout training first generates a target description from the original query, then re-prompts the same model with that description. Second-stage spatial-answer correctness supplies the description reward. The length reward subtracts an anchor-based excess-length penalty from the indicator that stage two is shorter, then clips to [0,1]. Groups containing positive accuracy rewards use this length multiplier; all-zero-accuracy groups use multiplier 1. Inference runs only the first stage. Report the two training rollouts, single inference call, mask quality and reasoning-token budget separately.

**Authors.** Yulin He; Wei Chen; Zhikang Jian; Tianhang Guo; Wenjuan Zhou; Minglong Li; Shaowu Yang; Wenjing Yang

**Dates.** First submission: 2026-01-15 · Body updated: 2026-02-01 · Formal publication year: 2026

**Contribution.** During training, refers again using a model-generated target description, combining description verification and conditional length rewards to compress reasoning.

**Mechanism.** Round 1 uses the original implicit query to generate CoT, target description D and a perceptual answer. Round 2 uses the same image with D replacing the query. Its GT-based answer reward proxies description sufficiency. The length term compares rounds with N0=45 and decay γ=0.05; if all group accuracy rewards are zero, the length multiplier becomes 1 to avoid stalled learning. Inference runs only round 1.

**Models and foundations.** Qwen2.5-VL-7B with main-table SAM2-Large; additional 3B and SAM3 branches are separate.

**Training and supervision.** GRPO on a 7K mixture for 1 epoch. Starred few-shot settings add 239 ReasonSeg training examples for 5 epochs. Zero-shot settings omit the length reward because short descriptions do not reliably meet its simplified-reasoning premise. Extra teacher-thought labels are absent; answer/box/mask rewards still depend on GT.

**Complete budget.** Batch 16, group 8, lr 1e-6. Appendix D.1, same 8 × L40/70 steps: VisionReasoner training takes 3 h 15 m and DR2Seg 3 h 10 m. Dual rollouts retain both training calls; shorter outputs offset their cost in this setting.

**Controlled results.** Table 3 ReasonSeg val, no added reward → description reward → both: reasoning tokens 81.5 → 56.1 → 26.9; gIoU/cIoU 64.9/58.8 → 67.6/63.1 → 68.5/65.8. Table 1 few-shot test is 66.1/63.6 with 27.2 tokens; zero-shot test is 64.8/62.8 with 55.4 tokens.

**Protocol and denominators.** Token counts cover reasoning chains, with full responses and wall-clock time requiring separate measurement. Separate zero-shot from 239-example training. SAM3 additionally receives the description and uses mask-IoU rewards, defining a different setting from SAM2 spatial-answer experiments.

**Output interface.** Dual-rollout self-description verification → conditional GRPO; inference uses one round of spatial/semantic prompting.

**Comparative setting.** HISD teacher rescoring and LIRSeg latent substitution use different mechanisms. DR2Seg compresses explicit reasoning while retaining extra training rollouts; compare more than short-think length.

**Conditions and limitations.** A correct second-round answer proxies description sufficiency, leaving CoT faithfulness open; the theory assumes sufficient descriptions. Smaller N0=25 instead produces 70.7 tokens, showing interactions between reward gating and learning stage. Retain GT supervision, dual rollouts and SAM versions in comparisons.

**Tasks and benchmarks.** ReasonSeg val/test and the RefCOCO family; 7K mixture of LVIS/RefCOCOg/gRefCOCO/LISA++; 239 ReasonSeg training examples.

**Relevant sections.** Sections 3.2–3.4, Equations 1–8; Section 4, Tables 1–7; Appendix D.1, Table 10 and training efficiency.

## IBISAgent: IBISAgent: Reinforcing Pixel-Level Visual Reasoning in MLLMs for Universal Biomedical Object Referring and Segmentation

2026-01-06 · first submission · CVPR 2026 · Read version: 2601.03054v4

[Paper](https://arxiv.org/abs/2601.03054) · [PDF](https://arxiv.org/pdf/2601.03054v4) · [Code](https://github.com/Yankai96/IBISAgent) · [Body](https://arxiv.org/html/2601.03054v4) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_IBISAgent_Reinforcing_Pixel-Level_Visual_Reasoning_in_MLLMs_for_Universal_Biomedical_CVPR_2026_paper.html)

**Task and protocol:** IBISAgent RL uses 888K VQA samples, including 564K with pixel-level supervision. Separate SFT trajectories from RL click exploration. Training click rewards use GT error regions; deployment observes predicted masks/history. Preserve the paper click-paragraph Mt notation separately from the selected reward implementation using the preceding mask. Answer IoU strictly above 0.5/0.7/0.8 receives tiers 1/2/3 and progress reward indicates a positive gain. Record the five-component mean, length and repeated-identical-action stopping by script, separating pixel metrics from QA accuracy.

**Authors.** Yankai Jiang; Qiaoru Li; Binlu Xu; Haoran Sun; Chao Ding; Junting Dong; Yuxiang Cai; Xuhong Zhang; Jianwei Yin

**Dates.** First submission: 2026-01-06 · Body updated: 2026-04-07 · Formal publication year: 2026

**Contribution.** Learns medical segmentation corrections through visible mask feedback, positive/negative clicks and stopping, using cold-start trajectories and fine-grained RL.

**Mechanism.** Qwen2.5-VL alternates reasoning and clicks. MedSAM2 uses historical points, the current mask and the image to produce a new mask, whose overlay returns to the policy.

**Models and foundations.** Qwen2.5-VL-7B with MedSAM2; additional SAM/SAM2/MedSAM substitutions are evaluated.

**Training and supervision.** The 456k cold-start trajectories include GT-error simulated clicks, GPT-5 synthetic rationales and reflection. RL uses 888k VQA examples, including 564k requiring pixel reasoning. GRPO omits a KL penalty.

**Complete budget.** 16 × A100; SFT 10 epochs, RL 12 epochs, 4 rollouts per question, at most 20 actions and 32k context. Inference on the same A100 takes 28.70 s per case.

**Controlled results.** Private-set IoU: prompt 11.77, SFT 53.42, SFT + reflection 57.16, SFT + RL 68.92 and full system 72.09. Adding length reward to the click-plus-progress setting changes IoU 72.05 → 72.09 and mean steps 9.68 → 4.89.

**Protocol and denominators.** Click rewards use GT FN/FP from the previous mask. Progress reward is I(ΔIoU>0), distinct from gain magnitude. Format/answer/click/progress/length rewards are averaged across 5 terms. GT provides training supervision; inference uses predicted masks and history.

**Output interface.** Model click → MedSAM2 → mask overlay → model, with a stop action.

**Comparative setting.** Compare IoU, call steps and end-to-end latency together, retaining the 28.70 s cost alongside accuracy.

**Implementation scope.** Clicks, mask feedback, termination and length rewards use GT error regions during training and predicted masks at test time. The selected reward averages format, answer, click, improvement and length components. IoU strictly above 0.5/0.7/0.8 yields answer scores 1/2/3; improvement is a positive-gain indicator. Length defaults to 1 within 5 steps and −0.2 per excess step. Inference terminates after 3 identical consecutive actions; the launch script uses 4 rollouts per query. Separate configured budgets from measured interaction costs.

**Conditions and limitations.** Format/answer and auxiliary rewards have different scales. Termination/length rewards leave test-time stepwise monotonicity unguaranteed. One-call GT-box and multi-turn-click references have different inputs, with the segmenter's true upper bound unestablished. Medical and general baselines use different adaptation procedures.

**Tasks and benchmarks.** BiomedParseData-derived Dtest approximately 9k; MeCOVQA-G+ approximately 3k; a 3-center private set of 1k; medical VQA.

**Relevant sections.** v4 Sections 3.1–3.3; Sections 4.1–4.3, Tables 1–5; Appendices A/B/C and D.2–D.3, Tables 9–10.

## EVOL-SAM3: Evolving, Not Training: Zero-Shot Reasoning Segmentation via Evolutionary Prompting

2025-12-31 · first submission · arXiv 2025 · Read version: 2512.24702v1

[Paper](https://arxiv.org/abs/2512.24702) · [PDF](https://arxiv.org/pdf/2512.24702v1) · [Code](https://github.com/AHideoKuzeA/Evol-SAM3) · [Body](https://arxiv.org/html/2512.24702v1) · [Venue](https://arxiv.org/abs/2512.24702)

**Task and protocol:** EVOL-SAM3 first appeared on 2025-12-31. Its ReasonSeg val generation ablation from 0 to 2 raises gIoU from 71.35 to 72.50 and cIoU from 66.30 to 67.39; preserve this configuration separately from main tables. Candidate pools, semantic mutation, two-order arbitration and branch fallbacks jointly define test costs. Selected ReasonSeg settings use 4 candidates, at most 2 generations and SAM confidence strictly above 0.6, with text/box fallbacks for ReasonSeg/RES conflicts. Separate validation-based generation selection from deployment evaluation.

**Implementation scope:** The selected ReasonSeg release configuration uses 4 candidates, at most 2 generations and SAM confidence strictly above 0.6, with double-order arbitration by default. Conflicting orders fall back to text in the ReasonSeg code branch and box in RES; retain the paper geometry-priority fallback separately. Match arbitration settings, dataset branches and complete invocation budgets.

**Authors.** Kai Ye; Xiaotong You; Jianghang Lin; Jiayi Ji; Pingyang Dai; Liujuan Cao

**Dates.** First submission: 2025-12-31 · Body updated: 2025-12-31

**Contribution.** Evolves textual prompts on frozen MLLM/SAM3 through semantic gates, pairwise tournaments and geometric-candidate arbitration as test-time search.

**Mechanism.** Maintains a semantic-prompt population of 4 for at most 2 generations. SAM3 masks pass confidence > .6 and a VLM semantic gate, followed by pairwise competition/Elo and semantic mutation. Final text and box candidates undergo judging in both orders: text is used only when both orders choose it; otherwise the geometric candidate has priority.

**Models and foundations.** Qwen2.5-VL-3B/7B plus SAM3, FP16, with every parameter frozen.

**Training and supervision.** Adds no task training. First released on 2025-12-31, with January arXiv announcement timing distinct from its 2025 first-submission date; retain that date instead of relabeling first release as 2026. ReasonSeg validation selects generation count/arena settings.

**Complete budget.** An 8 × RTX3080 server evaluates 4 candidates × at most 2 generations plus semantic gates, pairwise judging, final two-order arbitration and the box pathway. Complete call counts and end-to-end latency are incompletely reported; 7B versus 72B model size alone leaves total compute unresolved.

**Controlled results.** Main-table 7B ReasonSeg val is 70.7/63.4 and test 72.5/67.4; the same-7B SAM3Agent test is 63.0/53.5. Arena ablation direct/single/dual gives 71.0/64.45, 69.42/66.50 and 72.50/67.40, but labels this table validation, differing from main val 70.7/63.4.

**Protocol and denominators.** Generation ablation also labels val but changes gIoU from 71.35 to 72.50 across 0 → 2 generations. Missing configuration details require keeping 72.5 separate from the main validation result. Two-order judging reduces position bias; disagreement fallback remains a heuristic with separate correctness/safety evaluation.

**Output interface.** Multiple prompts → SAM3 → gate/arena/mutation → text-versus-box arbitration.

**Comparative setting.** Distinguish GRPO parameter updates, CoT-Seg mask additions/subtractions and RSAgent learned tool actions. Training-free operation can allocate substantial test-time search compute.

**Conditions and limitations.** Additional generations saturate and may lower cIoU; confidence/semantic gates can exclude some targets. Pairwise preferences provide model judgments rather than GT, leaving residual bias after two-order judging. Total costs and candidate ceilings depend on frozen tools.

**Tasks and benchmarks.** ReasonSeg val/test/short/long and RefCOCO/+/g; no added task-parameter training.

**Relevant sections.** 2512.24702v1: Section III, Equations 2–8; Section IV, Tables I–III and generation-count ablations.

## RSAgent: RSAgent: Learning to Reason and Act for Text-Guided Segmentation via Multi-Turn Tool Invocations

2025-12-30 · first submission · arXiv 2025 · Read version: 2512.24023v1

[Paper](https://arxiv.org/abs/2512.24023) · [PDF](https://arxiv.org/pdf/2512.24023v1) · [Body](https://arxiv.org/html/2512.24023v1) · [Venue](https://arxiv.org/abs/2512.24023)

**Task and protocol:** RSAgent final reward Hungarian-matches GT connected components, combining mean matched mask IoU with 0.5 times predicted/GT union-box IoU. Interpret connected components separately from annotated semantic instances. Preserve process/format/final coefficients by configuration; the single variant limits deployment to one step. Report GT high-IoU trajectory filtering, correct-intermediate-mask repairs, tool-call penalties and complete generation budgets separately, retaining RefCOCOg abstract/main/ablation-label differences by source.

**Authors.** Xingqi He; Yujie Zhang; Shuyong Gao; Wenjie Li; Lingyi Hong; Mingxi Chen; Kaixun Jiang; Jiyuan Fu; Wenqiang Zhang

**Dates.** First submission: 2025-12-30 · Body updated: 2025-12-30

**Contribution.** Learns zoom, rotation, SAM2 prompts and stopping through synthetic multi-turn tool-trajectory cold starts and joint process/terminal GRPO.

**Mechanism.** Observes the image, historical overlays and dialogue, then outputs zoom/rotate/segment or final spatial prompts; SAM still executes at termination. Process reward combines clipped IoU gains, improvement over the historical best and tool costs, with segment cost coefficient 2.5 versus geometry 1. Point novelty activates only when quality improves.

**Models and foundations.** Qwen2.5-VL-7B-Instruct with frozen SAM2-Hiera-Large.

**Training and supervision.** SA1B GT supports question generation, with Gemini2.5Pro/o3 questions and Qwen-72B trajectories. Terminal IoU ≥ .9 and at most 8 rounds filter approximately 5k SFT examples; some failed trajectories have terminal outputs revised using correct intermediate masks. SFT: 2 epochs/batch 128/lr 2e-5. RL: approximately 2k SA1B + 8k RefCOCOg, G4/batch 16/lr 1e-6, no KL.

**Complete budget.** At most 8 tool rounds and 32K context, with another SAM execution for the final prompt. Complete latency/GPUh tables are absent. Mean-round curves conditioned on successful IoU > .9 cases describe that subset, with full-population costs requiring a different denominator.

**Controlled results.** ReasonSeg test is 66.5 gIoU/57.9 cIoU. With the same tool, an untrained agent gives 30.1 cIoU → SFT 55.4 → RL-only 54.3 → joint 57.9. Removing process reward gives 55.9 cIoU, removing final reward 48.3; substituting SAM2-tiny gives 53.1 cIoU.

**Protocol and denominators.** RefCOCOg main-table test is 81.8 cIoU, the abstract gives 81.5, and an ablation heading says testA where this dataset commonly uses U/G protocols. Preserve the original labels separately. RSAgent-single limits deployment to one step, distinct from retraining under a matched total budget.

**Output interface.** Historical overlay → tool reason-act → zoom/rotate/SAM2 → final output.

**Comparative setting.** Compare IBIS click revision, CoT-Seg parameter-free correction and SegAgent iterative SFT with explicit tool, supervision, call-count and training-policy conditions.

**Conditions and limitations.** High-terminal-IoU trajectory filtering leaves intermediate rationale correctness unestablished. Terminal Hungarian matching treats GT connected components as matching units, distinct from annotated semantic instances. Process rewards/call penalties leave optimal stopping and stepwise guarantees open.

**Tasks and benchmarks.** RefCOCO/+/g and ReasonSeg; ReasonSeg is excluded from training, while SA1B/RefCOCOg and GT-pixel rewards remain.

**Relevant sections.** 2512.24023v1: Sections 3–4, Tables 1–5; embedded Appendix C, Equations 7–10.

## SegEarth-R2: SegEarth-R2: Towards Comprehensive Language-guided Segmentation for Remote Sensing Images

2025-12-23 · first submission · CVPR 2026 · Read version: 2512.20013v1

[Paper](https://arxiv.org/abs/2512.20013) · [PDF](https://arxiv.org/pdf/2512.20013v1) · [Code](https://github.com/earth-insights/SegEarth-R2) · [Body](https://arxiv.org/html/2512.20013v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Xin_SegEarth-R2_Towards_Comprehensive_Language-guided_Segmentation_for_Remote_Sensing_Images_CVPR_2026_paper.html)

**Task and protocol:** SegEarth-R2 LaSeRS has 40,396 masks, including 1,900 held-out test masks across granularity, target multiplicity, reasoning requirement and language-length dimensions. Count QA-mask entries separately from masks and retain the native nine-slice mean. Results on RRSIS-D, RefSegRS, RISBench and other existing benchmarks train separately on each official training split. Distinguish multi-dataset evaluation from single-checkpoint transfer to unseen target domains, retaining paper/formal-source name forms and native mask-order protocols.

**Proceedings and version:** The CVPR 2026 directory gives the author in position 5 as Xiao Yuchen; the corresponding position in the read version is Yuchen Xiao. Each source retains its own name form.

**Authors.** Zepeng Xin; Kaiyu Li; Luodi Chen; Wanchen Li; Yuchen Xiao; Hui Qiao; Weizhan Zhang; Deyu Meng; Xiangyong Cao

**Formal authors.** Zepeng Xin; Kaiyu Li; Luodi Chen; Wanchen Li; Xiao Yuchen; Hui Qiao; Weizhan Zhang; Deyu Meng; Xiangyong Cao

**Dates.** First submission: 2025-12-23 · Body updated: 2025-12-23 · Formal publication year: 2026

**Contribution.** LaSeRS spans granularity, multiple targets, implicit questions and expression variation; internal-attention supervision and dynamic SEG queries improve remote-sensing mask decoding.

**Mechanism.** Averages SEG-to-image attention over layers/heads, obtains background means and supervises the negative log of squared foreground-relative-to-background differences. The MLLM emits multiple instruction-conditioned SEG tokens. Swin-B multiscale features and Mask2Former pixel/Transformer decoders generate corresponding masks.

**Models and foundations.** Mipha-3B with a Phi2-2.7B language backbone, frozen visual encoder and Swin-B plus Mask2Former.

**Training and supervision.** LoRA r8 with full pixel/Transformer-decoder training on A100 80GB: 50000 steps/batch 4, AdamW 1e-4 and 1024² inputs. LaSeRS has 30830 QA-mask triples/40396 masks. SAMRS and dense-grid SAM candidates undergo geometric/human filtering, followed by Gemini2.5 generation and human review.

**Complete budget.** On RRSIS single-target queries, query count 100 → 1 changes 8.4 → 6.1 TFLOPs, .82 → .54 s and test gIoU 66.3 → 67.9. This condition differs from multi-target scenes, where emitted SEG count depends on targets.

**Controlled results.** LaSeRS average g/c is 57.2/67.9; multi-target is 38.3/56.2. EarthReason test is 73.5/69.5. Attention λ=0 → .01 changes gIoU 72.9 → 73.5, while λ=.1 lowers it to 71.8. Joint replacement of SAM+ViT with M2F+Swin changes encoder and decoder together.

**Protocol and denominators.** Each benchmark's official training set receives separate SFT; cross-dataset generalization here differs from one checkpoint evaluated on unseen target data. LaSeRS averages 9 slices, distinct from a micro-average over all examples. Native output-order protocols and Hungarian set metrics require separate reporting.

**Output interface.** Multiple SEG hidden queries plus internal-attention supervision → Swin/M2F masks.

**Comparative setting.** Distinguish GeoReason bilateral SEG/PTA, FIRM native codes/PACR and GeoScope target-group control.

**Conditions and limitations.** The squared difference encourages foreground/background separation but also permits either attention direction; foreground dominance is an additional condition. Attention supervision leaves the actual reasoning path unvalidated. GT-shape filters may exclude atypical real objects, and excessive λ harms results.

**Tasks and benchmarks.** LaSeRS: 9 slices/122 classes; RRSIS-D, RefSegRS, RISBench and EarthReason, with separate training per dataset.

**Relevant sections.** 2512.20013v1: Sections 3–5, Tables 2–6; embedded Section 7 dataset details and Section 8.1, Table 8.

## Think2Seg-RS: Bridging Semantics and Geometry: A Decoupled LVLM-SAM Framework for Reasoning Segmentation in Optical Remote Sensing

2025-12-22 · first submission · ISPRS JPRS 2026 · Read version: 2512.19302v2

[Paper](https://arxiv.org/abs/2512.19302) · [PDF](https://arxiv.org/pdf/2512.19302v2) · [Code](https://github.com/Ricardo-XZ/Think2Seg-RS) · [Body](https://arxiv.org/html/2512.19302v2) · [Venue](https://www.sciencedirect.com/science/article/abs/pii/S0924271626002091)

**Task and protocol:** Think2Seg-RS EarthReason test has 39 empty targets, treated as positives. The 3B TP/FN/FP counts are 19/20/2 and 7B counts 24/15/7, giving precision/recall 90.5/48.7 and 77.4/61.5%. Measure correct rejection, missed rejection and erroneous rejection of present targets separately; val has 20 empty targets. Preserve paper group16 versus selected 7B script group12, valid [] for empty GT, format callbacks and multi-run means versus single-seed ablations.

**Implementation scope:** The selected training entry registers mask, SAM-JSON format and think/answer format callbacks. The mask component has coefficient 2; an empty GT target with a valid [] receives raw mask score 1. Instance box/point prompts produce SAM masks that are unioned. Retain the released 7B script's group 12 separately from paper group 16, matching format callbacks, empty-target handling and generation budgets.

**Authors.** Xu Zhang; Junyao Ge; Yang Zheng; Kaitai Guo; Jimin Liang

**Dates.** First submission: 2025-12-22 · Body updated: 2026-04-21 · Formal publication year: 2026

**Contribution.** Trains remote-sensing geometric prompts directly with GT IoU of frozen-SAM2 output masks, examining semantic-region versus instance-boundary objectives.

**Mechanism.** Qwen outputs CoT and a box plus 2 positive points per instance; absent targets produce []. SAM2-Small decodes each mask and takes their union. GRPO combines format reward 1 with mask-IoU weight 2; correct empty-target rejection receives IoU reward 1. Rewards use GT masks instead of fixed pseudo-box/point targets.

**Models and foundations.** Qwen2.5-VL-3B/7B plus frozen SAM2-Small; Large/HQ appear only in ablations.

**Training and supervision.** EarthReason train 2731 includes 60 empty-target examples. Inputs 840², batch 16/group 16, lr 1e-6, KL .001, no weight decay. Same-architecture SFT uses DBSCAN on GT semantic masks to construct fixed boxes/points, without CoT supervision; reward, search and textual conditions also change.

**Complete budget.** A800 80GB: 3B takes 42.7 h on 2 GPUs; 7B takes 53.0 h on 4 GPUs. Inference memory is 7.86/16.30 GB. The main setup paragraph says 4 GPUs; preserve recipe-specific cost-table configurations. This table supplies no whole-system per-image latency; FFSeg host latency describes a different experiment.

**Controlled results.** Main-table 7B EarthReason test is 73.36 ± .68/75.60 ± .64 g/c; 3B is 70.81/74.21. Single-seed Small gives 71.09/74.13 versus Large 70.43/72.39. Increasing 2 to 4 positive points changes test cIoU 74.13 → 72.45; adding 2 negative points gives 72.16.

**Protocol and denominators.** Main-table multi-run means and the single-seed ablation 73.73/75.83 are distinct results. Empty-target test rejection precision/recall: 3B 90.5/48.7 versus 7B 77.4/61.5, a trade-off. Zero-shot RefSegRS 7B gIoU is 15.13, retaining its low absolute performance.

**Output interface.** CoT → box plus 2 positive points → frozen SAM2-Small union; GT-mask RL feedback.

**Comparative setting.** Compare SAM-R1 graded mask rewards and FFSeg added Large/reinspection costs. Mask-only terminology still includes a format term.

**Conditions and limitations.** Prompting accounts for 59.5% of 378 failures, using the failure subset as denominator. Correct target descriptions may still localize shadows. GT-derived tool prompts constrain only those prompts, with other prompts potentially yielding different masks. SFT/RL changes multiple variables, and stronger boundary decoders may mismatch coarse semantic GT.

**Tasks and benchmarks.** EarthReason train/val/test 2731/1135/1928; RRSIS-D/RISBench/RefSegRS zero-shot; val/test contain 20/39 empty targets.

**Relevant sections.** 2512.19302v2: Section 3; Section 4, Tables 1–9; embedded Appendix B failure analysis.

## GETok: Grounding Everything in Tokens for Multimodal Large Language Models

2025-12-11 · first submission · CVPR 2026 · Read version: 2512.10554v2

[Paper](https://arxiv.org/abs/2512.10554) · [PDF](https://arxiv.org/pdf/2512.10554v2) · [Body](https://arxiv.org/html/2512.10554v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Ren_Grounding_Everything_in_Tokens_for_Multimodal_Large_Language_Models_CVPR_2026_paper.html)

**Task and protocol:** GETok Table 3 with a 32×32 grid gives REC Acc@0.8 of 70.9, RES gIoU 67.2 and mean mask-string length 8.7 tokens; offsets change these to 72.6/68.2/9.2. The 64×64 setting scores 71.2/67.1/14.6. Compare vocabulary, spatial precision and mask-string length within that table. Separate greedy GT coverage, SAM candidate recall, decoding errors and complete-response cost, retaining training-GT permissions for geometric rewards and table-specific data settings.

**Authors.** Xiangxuan Ren; Zhongdao Wang; Liping Hou; Pin Tang; Guoqing Wang; Chao Ma

**Dates.** First submission: 2025-12-11 · Body updated: 2026-04-02 · Formal publication year: 2026

**Contribution.** Adds 2D grid and offset/delete tokens to the language vocabulary, representing points, boxes, masks and polylines through proposal then refinement.

**Mechanism.** A 32 × 32 grid references SAM candidates. During training, GT-mask-guided greedy union selection yields grid labels, followed by synthetic offset supervision using inside/outside-boundary and reachability conditions. Inference generates grids/boxes, then local 3 × 3 shifts or deletion; frozen SAM still decodes masks.

**Models and foundations.** Qwen2.5-VL-7B plus offline/inference SAM. The autoregressive architecture is retained alongside a segmenter; vocabulary expansion differs from a mask-token codec.

**Training and supervision.** SFT LoRA r64 mixes LLaVA-665K/RefCOCO/semantic/part data. RL follows cold start with 9K examples: 3K RefCOCOg, 2K LISA++ and 4K gRefCOCO. GRPO uses group 8/KL .01, with approximately 200 offset steps. Pixel/box rewards all use training GT.

**Complete budget.** 8 GPUs with 80GB each, 840² inputs and lr 1e-6. Body batch 16 and appendix per-device 2 × accumulation 8 = 16 per device use different global/per-device units. Repeated SAM proposals for GT-mask-to-grid conversion add preprocessing costs alongside training and inference.

**Controlled results.** ReasonSeg SFT val/test gIoU is 59.2/55.8; R1 is 65.9/64.2. Ref testA 80.8/77.4 and Refg test 75.2 retain main-table conventions. A 32-grid mask uses 8.7 tokens, increasing to 9.2 with offsets while RES changes 67.2 → 68.2. Additional offset think changes gIoU by only 0.1.

**Protocol and denominators.** Mask/box rewards, point hit/dispersion and offset gain are distinct terms; Hungarian assignment uses box/point geometry. Internal Table K ReasonSeg 60.1/62.8 differs from main 65.9/64.2 and stays separate. The 9.2 count covers only the mask string, with complete responses counted separately.

**Output interface.** 2D grid plus discrete offset/delete → SAM spatial prompts; training labels use candidate-oracle information, inference uses no GT.

**Comparative setting.** Compare AnchorSeg/LENS multi-query representations and PixVL codecs using separate vocabulary-length, visual-token and complete-response budgets. Local corrections can work with short textual reasoning.

**Conditions and limitations.** Greedy coverage approximates GT, with Equation 1 minimum-set optimality unestablished. SAM candidate recall and decoder errors bound achievable masks. Teacher/preprocessing and complete inference costs remain unspecified, while retained general capability requires evaluation beyond mixed training.

**Tasks and benchmarks.** ReasonSeg, Ref family, gRES, region captioning, pointing and a custom driving task. Driving train/test has 1988/980 images and 29825/14524 annotations, respectively.

**Relevant sections.** Sections 3–4, Tables 1–5 and embedded A.3/C reward details; grid resolution, offsets, GT matching and failure visualizations.

## STAMP: Better, Stronger, Faster: Tackling the Trilemma in MLLM-based Segmentation with Simultaneous Textual Mask Prediction

2025-11-29 · first submission · CVPR 2026 · Read version: 2512.00395v1

[Paper](https://arxiv.org/abs/2512.00395) · [PDF](https://arxiv.org/pdf/2512.00395v1) · [Code](https://github.com/HKUST-LongGroup/STAMP) · [Body](https://arxiv.org/html/2512.00395v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Better_Stronger_Faster_Tackling_the_Trilemma_in_MLLM-based_Segmentation_with_CVPR_2026_paper.html)

**Task and protocol:** Original STAMP 2512.00395v1 generates dialogue autoregressively before reusing KV states at each SEG position for parallel patch-mask prediction. Optional high-resolution SAM refinement has separate cost. The ReasonSeg recipe adds 239 training images to RES and trains for 1 epoch; interpret the four-entry mean 63.2 separately from individual val/test gIoU/cIoU. Keep STAMPlus in the same research-family record while separating original task-specific recipes, the extension unified multitask checkpoint and its 200-class capacity by version.

**Proceedings and version:** The CVPR 2026 main proceedings directory lists the original STAMP title and 3 ordered authors. The original analysis corresponds to 2512.00395v1; methods, capacity and experimental protocols for the STAMPlus extension 2608.02791v1 remain separate.

**Implementation scope:** The selected original-STAMP cached entry generates up to 1024 text tokens, slices KV at each SEG position, appends patch queries and performs one parallel mask forward per SEG, thresholding logits at 0 for patch foreground. Hybrid attention gives segmentation queries bidirectional access. Account separately for text generation, SEG count and postprocessing; retain STAMPlus extension configurations separately.

**Authors.** Jiazhen Liu; Mingkuan Feng; Long Chen

**Same-work extension.** [Better, Stronger, Faster, and Broader: Structured All-Mask Prediction for MLLM-Based Segmentation](https://arxiv.org/html/2608.02791v1) · 2608.02791v1

**Dates.** First submission: 2025-11-29 · Body updated: 2025-11-29

**Contribution.** Uses two-stage parallel patch masks; STAMPlus extends this with structured target IDs, shared multiclass masks and one checkpoint across tasks.

**Mechanism.** Original 2512.00395v1: Phase 1 generates text and a SEG trigger while caching KV. Phase 2 appends a visual/position-fused MASK placeholder per image patch, uses bidirectional attention within the mask block and predicts foreground/background with a linear head in one pass. Optionally, a point sampled from predictions prompts frozen SAM-H refinement. STAMPlus Phase 1 emits cls/label/optional-bbox lists; Phase 2 dynamically binds sample target IDs to a fixed 200-class capacity, with 0 as background. Training examples exceeding 199 targets are excluded or truncated.

**Models and foundations.** Qwen2-VL-2B full fine-tuning or 7B LoRA, with optional frozen SAM-H.

**Training and supervision.** Original 2512.00395v1 jointly trains text CE and patch BCE/Dice. RES uses approximately 800k examples for 3 epochs; GRES adds 419k gRefCOCO examples for 2 epochs. ReasonSeg mixes RES and 239 training examples for 1 epoch; VQA mixed training is separate. Extension 2608.02791v1 switches to a unified multitask checkpoint with COCO-Stuff/Panoptic/MUSE, remote sensing and LLaVA665k, a separate recipe from task-specific STAMP.

**Complete budget.** Original 2512.00395v1 uses approximately 1024–1280 mask positions at dynamic resolution. One forward pass refers to the mask stage after autoregressive dialogue. Table 6, 2B/896² with SAM: 1.3 s/mean cIoU 79.1; without SAM: 0.9 s/75.3; at 504²: 0.9 s/77.1. In the extension, small-target resolution and mask positions jointly rise from 1024–1280 to 2560–3200. Multi-target masks share one mask-stage pass, while Phase 1 target lists remain autoregressive.

**Controlled results.** Original 2512.00395v1 Table 2, 7B mean RES cIoU is 76.2 without SAM and 80.7 with SAM. Table 4, 2B ReasonSeg test is 62.7/60.9 gIoU/cIoU. Table 5, Qwen2-VL VQA-only → mixed training: MMMU 38.3 → 37.8, TextVQA 70.7 → 69.7. Extension Table XI, same checkpoint: RRSIS-D gIoU 58.1 → 63.6/EarthReason 69.4 → 74.3. Table VIII human-provided boxes change mean RES cIoU 77.4 → 89.1 under privileged prompting. Same-protocol look-twice gives Qwen 68.5 → STAMPlus 71.1, alongside additional segmentation data.

**Protocol and denominators.** Original 2512.00395v1: distinguish the 8-column RES average, 4-item ReasonSeg average and individual test scores. Resolution, SAM postprocessing and training recipes jointly affect accuracy/latency. Training chiefly targets single objects, and whole-dialogue costs include autoregressive generation. Original and extension share one bibliographic lineage/entry. The extension specifies a 200-class head with bounded target capacity. Look-twice feeds attention, distinct from feeding predicted masks back into VQA.

**Output interface.** Dialogue SEG trigger → parallel patch classification → optional SAM refinement.

**Comparative setting.** Distinguish UFO continuous retrieval and HiMTok discrete codebooks. Parallel masks retain pixel supervision and system costs that depend on the complete pipeline.

**Conditions and limitations.** Original 2512.00395v1 retains explicit masks/pixel losses and shows declines on some VQA metrics. Count long mask-position sequences and optional SAM costs; single-target evidence leaves multi-entity multi-turn performance open. Extension MUSE mean across 4 columns is 63.5 versus Text4Seg++ 63.8. Joint resolution/token increases prevent attribution to token count alone.

**Tasks and benchmarks.** RefCOCO/+/g, gRefCOCO, ReasonSeg and MMBench/MMMU/TextVQA, among others.

**Relevant sections.** Sections 3.1–3.3, Equations 1–2; Section 4, Tables 2–6; S1 training strategy/data Tables S1–S2; extension 2608.02791v1 Sections III-B/IV-C–E, Tables VII–XI.

## VideoSeg-R1: VideoSeg-R1: Reasoning Video Object Segmentation via Reinforcement Learning

2025-11-20 · first submission · AAAI 2026 · Read version: 2511.16077v1

[Paper](https://arxiv.org/abs/2511.16077) · [PDF](https://arxiv.org/pdf/2511.16077v1) · [Project](https://github.com/euyis1019/VideoSeg-R1) · [Body](https://arxiv.org/html/2511.16077v1) · [Venue](https://ojs.aaai.org/index.php/AAAI/article/download/38132/42094)

**Task and protocol:** VideoSeg-R1 negative-point reward uses points outside the GT target and within L1 distance 40 pixels; each valid point contributes 1/K for K predicted negative points. Mean MLLM difficulty across five dimensions guides training-token budgets. Separate random-frame training from inference-only sampling. Preserve soft-length multipliers, frozen segmentation/propagation tools, GT geometric rewards and keyframe/whole-video evidence budgets. Keep the author Project label VideoSeg-RL separate from the read-body title VideoSeg-R1.

**Implementation scope:** The author Project uses the VideoSeg-RL title and citation 2511.16077 for project navigation; the read manuscript title remains VideoSeg-R1. Compare video reasoning segmentation with keyframe counts, MLLM call budgets, mask-propagation coverage and whole-video J&F reported together.

**Authors.** Zishan Xu; Yifu Guo; Yuquan Lu; Fengyu Yang; Junxin Li

**Formal authors.** Zishan Xu; Yifu Guo; Yuquan Lu; Fengyu Yang; Junxin Li; Lihua Cai

**Dates.** First submission: 2025-11-20 · Body updated: 2025-11-20 · Formal publication year: 2026

**Contribution.** Trains box/positive-and-negative-point prompts with difficulty-tiered length penalties, then uses hierarchical frame selection, SAM2 and XMem propagation at inference.

**Mechanism.** Repeatedly narrows semantically relevant intervals to ≤ 0.3T, aggregates repeated position predictions into a keyframe and supplies global references. The MLLM outputs multiple-object boxes/centers/negative points, SAM2 generates keyframe masks and XMem propagates bidirectionally. GRPO uses GT masks/boxes/points plus a negative-point distance-to-target-boundary reward.

**Models and foundations.** Qwen2.5-VL-3B/7B plus SAM2-Large and XMem.

**Training and supervision.** 15K video examples mix 60% MeViS/30% Ref-YTVOS/10% Ref-DAVIS17. MLLM scores difficulty across 5 dimensions; thresholds 3/6 map to soft reasoning-token budgets 96/176/256. Only the MLLM updates; sampler/vision/SAM2/tracker stay frozen. Sampling operates only at inference, while training uses random frames.

**Complete budget.** 8 × A100-80GB for approximately 1.5 days, batch 16/group 8, lr 1e-6 and 840² inputs. Inference uses 12 global reference frames, repeated interval/position sampling and XMem propagation. The soft factor 1−0.002 × excess length is a penalty, separate from hard truncation. Complete end-to-end latency is unreported.

**Controlled results.** Table 7 ReVOS with/without length penalty: 61.1/57.3 J&F and 56.1/89.9 reasoning tokens. Table 4 SFT without CoT/RL without CoT/RL with CoT gives 50.9/58.9/61.1 ReVOS J&F. Table 5 removing key-interval/target-frame selection gives 53.9 versus both at 61.1.

**Protocol and denominators.** Length budgets depend on training difficulty, with test-time stopping independent of GT difficulty. Negative-point rewards require points outside targets and within 40 px of GT regions, retaining labeled supervision. The sampler runs only at inference, so GRPO directly trains the prompting model rather than the full multi-round frame-selection policy.

**Output interface.** Inference hierarchical frame selection → GRPO boxes/positive-and-negative points → SAM2 key masks → bidirectional XMem propagation.

**Comparative setting.** Against DR2Seg/HISD, separately account for difficulty scoring, sampler calls, complete responses and propagation. Shorter think outputs leave full-system acceleration to be measured.

**Conditions and limitations.** The authors describe substantial multistage compute limiting real-time deployment. A dog-as-bovid failure illustrates knowledge/identity errors that boundary refinement leaves unresolved. The formula omits zero-clipping of the soft length multiplier, so its sign for very long outputs is unspecified. Table H4 training-data configurations differ ambiguously from prose; keep configuration results separate.

**Tasks and benchmarks.** Ref-YTVOS, Ref-DAVIS17, MeViS and ReVOS; transfer to ReasonSeg/RefCOCO-family tasks.

**Relevant sections.** Method, Tables 1–7; Implementation; Appendices D–F/H, Tables H3–H6, and Appendix I failures.

## FastReasonSeg: Fast Reasoning Segmentation for Images and Videos

2025-11-15 · first submission · CVPR 2026 · Read version: 2511.12368v1

[Paper](https://arxiv.org/abs/2511.12368) · [PDF](https://arxiv.org/pdf/2511.12368v1) · [Body](https://arxiv.org/html/2511.12368v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_Fast_Reasoning_Segmentation_for_Images_and_Videos_CVPR_2026_paper.html)

**Task and protocol:** FastReasonSeg Table 5 lists its 1.7B student at 1.9B total parameters, 245.7ms per frame and 4.07FPS, versus VISA-7B at 534.0ms and 1.87FPS: approximately 2.18-fold throughput by table arithmetic. Preserve the prose claim above 4-fold as a source discrepancy. The caption includes DT-construction vision models in total parameters, memory and FLOPs; separate language-backbone size from the full system. Match whole-video DT construction, query amortization, short/long queries, latency and throughput by scope. The 0.6B variant 128.4ms/7.79FPS is a separate configuration.

**Authors.** Yiqing Shen; Mathias Unberath

**Dates.** First submission: 2025-11-15 · Body updated: 2025-11-15 · Formal publication year: 2026

**Contribution.** Distills reasoning and tool plans over structured digital twins, optimizing small language models with GT segmentation rewards and teacher-reasoning scores.

**Mechanism.** SAM2 instance masks, DepthAnything2 depth statistics and OWLv2 semantics form JSON. The LLM generates reason/plan, executes tools, inserts results and selects an existing mask ID. Teacher GRPO rewards format and IoU > 0.5. Students first imitate teacher trajectories filtered at IoU > 0.7, then receive RL with GPT-4o scoring student/teacher reasoning from 0 to 1.

**Models and foundations.** Qwen3-8B teacher, 1.7B/0.6B students, SAM2/DepthAnything2/OWLv2 and a training-time GPT-4o judge.

**Training and supervision.** RefCOCOg and ReasonSeg/ReVOS training sets; LoRA r64/α128 on 8 × RTX4090, accumulation 64/effective batch 512. Teacher GRPO lr is 4e-5; student SFT uses 3 epochs/lr 5e-5, followed by GRPO with reasoning-reward weight 0.5.

**Complete budget.** Table 5 lists the 0.6B student at 0.8B total parameters, 2.1 GB and 128.4 ms/7.79 FPS; the 1.7B student uses 245.7 ms/4.07 FPS. Representations are prebuilt and may undergo tool revisions. Inclusion of every visual model, precomputation and tool call in these numbers is unspecified, limiting full-system real-time claims.

**Controlled results.** Table 3, full 1.7B JiTBench mean J is 0.760 versus no digital-twin revision 0.699, SFT-only 0.716, direct RL 0.669 and no reasoning reward 0.736. Table 4, 0.6B ReasonSeg short/long gIoU is 0.696/0.762, each using its own query subset.

**Protocol and denominators.** The digital twin D={D1…DT} is prebuilt over the whole video, defining an offline-context protocol even on a benchmark named JiT. Existing-mask selection depends on candidate geometry ceilings. Rankings across backbones/tool budgets confound an isolated distillation effect.

**Output interface.** Prebuilt digital twin → tool revision → mask-ID retrieval; teacher-trajectory SFT plus RL.

**Comparative setting.** Distinguish JiT framewise maintenance, HISD token-advantage rescoring and DR2Seg self-description verification as separate maintenance/distillation/reward mechanisms.

**Conditions and limitations.** Students retain pretrained visual tools and training GT/teacher/judge supervision. The authors describe the 1.7B model as over 4× faster than VISA-7B; Table 5 FPS 4.07/1.87 gives approximately 2.18×. Preserve the table values and separate short/long-query averages, precomputation and complete inference costs from language-model size.

**Tasks and benchmarks.** JiTBench: 200 videos/895 queries; RVTBench reasoning subset; ReasonSeg short/long queries; LLM-Seg40K.

**Relevant sections.** Section 3: digital twins, teacher training and two-stage distillation; Section 4, Tables 1–5; 2511.12368v1.

## MediRound: MediRound: Multi-Round Entity-Level Reasoning Segmentation in Medical Images

2025-11-15 · first submission · arXiv 2025 · Read version: 2511.12110v5

[Paper](https://arxiv.org/abs/2511.12110) · [PDF](https://arxiv.org/pdf/2511.12110v5) · [Code](https://github.com/Edisonhimself/MediRound) · [Body](https://arxiv.org/html/2511.12110v5) · [Venue](https://arxiv.org/abs/2511.12110)

**Task and protocol:** MediRound MR-MedSeg builds multi-round dialogues from SA-Med2D candidate images/masks, using 50–80 template variants and review by three medical experts. Counts 174,934/1,270/1,273 denote train/val/test dialogues; patient/source-image independence is a separate condition. Read version v5 dates to 2026-07-01 and first submission to 2025-11-15. Interpret Stage2 quality/refinement MLP GT-IoU soft targets, correction at quality score ≤0.6 and subjective evaluation by 15 medical students under their respective protocols.

**Implementation scope:** The selected Stage2 trains only quality and refinement MLPs, using GT IoU of the unrefined mask as a BCE soft target. During inference, its Stage2 branch with round indices refines the designated round token at quality score≤0.6 and otherwise retains the original representation. Account separately for Stage1, Stage2 and triggered inference costs.

**Authors.** Qinyue Tong; Ziqian Lu; Jun Liu; Rui Zuo; Zheming Lu; Yueming Jin

**Dates.** First submission: 2025-11-15 · Body updated: 2026-07-01

**Contribution.** References earlier entity masks in medical multi-turn conversations and uses quality prediction with SEG-state revision to reduce cross-turn error propagation.

**Mechanism.** A crop from the referenced historical mask plus box encoding accompanies the current image/dialogue into LLaVA-Med; SEG prompts MedSAM. JCM MLPs predict the original mask IoU and revise SEG features for another decoding when quality is below β=.6. The main task reasons between referenced entities, distinct from repeatedly clicking one fixed target.

**Models and foundations.** LLaVA-Med-v1.5-Mistral-7B plus MedSAM; LoRA r8 and JCM quality/revision MLPs.

**Training and supervision.** MR-MedSeg has 174,934 train/1270 val/1273 test conversations, 168 entities and 9 modalities, from candidate sources of 118k images/569k masks. GPT5 templates and 3 professional reviewers support annotation. Main training uses 4 × A6000 for approximately 1.5 days, plus .5 days for JCM, per-GPU batch 15/lr 3e-4.

**Complete budget.** Main training freezes visual features and updates decoder/box encoder/LoRA. JCM training freezes the original model and updates only MLPs. Teacher forcing uses GT history in training; free-running inference uses predicted masks. Later turns re-encode referenced crops and dialogue; total interaction latency is unreported.

**Controlled results.** Val Dice/g/c changes 55.8/46.5/55.8 → JCM 58.4/49.0/58.9. Turn 8 cIoU changes 46.1 → 54.8. Crop-only cIoU 56.0 exceeds crop+box 55.8, while crop+box gIoU 46.5 exceeds 45.8, showing a metric trade-off.

**Protocol and denominators.** The 177k scale counts conversations, with independent images counted separately. Conversation allocations alone leave patient/source-image overlap unresolved. SegLLM is fine-tuned while other combinations are largely zero-shot, giving different training conditions. Ratings from 15 medical students evaluate subjective educational usability.

**Output interface.** Historical entity mask/crop/box → new-entity SEG → JCM threshold-based revision.

**Comparative setting.** Separate MedSAM-Agent same-target mask interaction and IC-Seg intent clarification; their multi-turn protocols require different evaluation curves.

**Conditions and limitations.** Predicted quality is trained against GT IoU; threshold-based revision has model-dependent effects. Clinical decision outcomes are outside the validation. Teacher-forcing/free-running mismatch remains, and longer/more complex references require additional measurement.

**Tasks and benchmarks.** MR-MedSeg: 5 entity-relation categories, regular/hard settings; SA-Med2D-20M single-turn reference; turns 2–8.

**Relevant sections.** 2511.12110v5: Sections 3–5, Tables 1–5; Algorithm 1, quality-target Equations 4–6 and human evaluation.

## NOVO: NOVO: Bridging LLaVA and SAM with Visual-only Prompts for Reasoning Segmentation

2025-11-10 · first submission · arXiv 2025 · Read version: 2511.06651v1

[Paper](https://arxiv.org/abs/2511.06651) · [PDF](https://arxiv.org/pdf/2511.06651v1) · [Body](https://arxiv.org/html/2511.06651v1) · [Venue](https://arxiv.org/abs/2511.06651)

**Task and protocol:** NOVO refinement prompts SAM with grid points where logits exceed 0 and forms its reference mask with logits ≥0. Candidate overlap divides intersection by candidate area, i.e. IoP. Report candidate coverage/reference agreement, union-mask quality and instance AP separately. ReasonSeg boundary metrics use 3-pixel tolerance; compare 7B/13B and raw/refined outputs by table entry, retaining source prose trends versus individual gIoU decreases. Visual-only describes the SAM prompting interface.

**Authors.** Kyung-Yoon Yoon; Yeong-Jun Cho

**Dates.** First submission: 2025-11-10 · Body updated: 2025-11-10

**Contribution.** Converts MLLM SEG–visual-patch similarity into masks and positive/negative point prompts, then uses SAM candidates to refine boundaries and instance outputs.

**Mechanism.** Upsamples the SEG–patch cosine heatmap to 256²; top/bottom points plus a dense mask enter the SAM prompt encoder, without direct text embeddings into SAM. The upstream model still receives image and text. Refinement generates candidates on grid points with logits > 0, retaining candidates with intersection-with-coarse-mask/candidate-area > .7 and merging overlaps.

**Models and foundations.** LLaVA1.5-7B/13B plus SAM-ViT-H; VLM LoRA and trainable SAM mask decoder.

**Training and supervision.** 4 × A100 40GB for approximately 26 h/lr 5e-4; CE/BCE/Dice weights 1/2/.5. Mixtures include semantic/RES data, LLaVA150k and false-premise/paraphrase data. Main ReasonSeg fine-tuning includes 239 training examples.

**Complete budget.** Square padding is followed by restoration of original aspect ratio. Separate coarse-prompt training from inference-time SAM-refinement resampling/candidate generation. Incremental latency is unreported; visual-only SAM prompts leave complete speed to be measured.

**Controlled results.** 7B test gIoU 62.4 → refined 62.7 and B-IoU 33.6 → 39.1. For 13B, gIoU slightly falls 65.3 → 65.2 while boundary IoU rises 36.5 → 40.6. RISeg READ+R and NOVO+R both have mAP 27.2; READ+R AP-L 38.6 exceeds NOVO 37.0.

**Protocol and denominators.** Visual-only describes SAM's inputs within a language-conditioned system. Overlap uses IoP, distinct from IoU, and can retain overly fine/incomplete candidates. Spatially disjoint masks also require semantic-instance verification.

**Output interface.** SEG × patch similarity → mask/positive-and-negative points → SAM → IoP candidate filtering/merging.

**Comparative setting.** Compare LISA hidden prompts, LENS-Keypoints supervised external heads and HRSeg proposal selection. Boundary gains can accompany lower per-sample IoU.

**Conditions and limitations.** RISeg Table 3 reports 13B test gIoU changing from 65.3 to 65.2, B-IoU from 36.5 to 40.6 and B-F1 from 46.0 to 50.2; validation gIoU changes from 66.7 to 67.2. Keep pixel-overlap and boundary metrics distinct alongside the body’s boundary-quality summary. Candidate recall and coarse-heatmap quality impose ceilings. Changed training mixtures confound attributing every gain over READ to prompt type.

**Tasks and benchmarks.** ReasonSeg; RISeg uses COCO2017 val: 918 images/2533 instances/74 classes. B-IoU/B-F1 use 3 px boundary tolerance; instance AP is separate.

**Relevant sections.** 2511.06651v1: Section 4, Equations 1–8; Sections 5–6, Tables 1–4.

## DecAF: Decomposed Attention Fusion in MLLMs for Training-Free Video Reasoning Segmentation

2025-10-22 · first submission · ICLR 2026 · Read version: 2510.19592v2

[Paper](https://arxiv.org/abs/2510.19592) · [PDF](https://arxiv.org/pdf/2510.19592v2) · [Code](https://github.com/HYUNJS/DecAF/tree/bf385b9a7fc73201dd79bd967cc0154a8888c0bc) · [Body](https://arxiv.org/html/2510.19592v2) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2fc6b8a3fc23108f184daa4759024c25-Abstract-Conference.html)

**Task and protocol:** DecAF defaults to Qwen2.5-VL-7B with rollout starting at layer 14, scoring 75.2/63.9 J&F on Ref-DAVIS/ReasonVOS; layer 21 scores 73.6/64.1. SAM thresholds 0.8/0.8 versus 0.9/0.9 give 75.2/63.9 versus 74.2/66.4, framing defaults as a cross-task compromise. Separate raw attention masks from SAM2 refinement, video/frame input resolutions and call counts, retaining read v2 versus formal ICLR publication dates.

**Proceedings and version:** The ICLR 2026 page lists DecAF on pages 28342–28370, with citation_publication_date 2026-04-20. The formal title uses Training-free and the read manuscript uses Training-Free; the 6-author order matches, and methods and experiments retain the read v2.

**Authors.** Su Ho Han; Jeongseok Hyun; Pilhyeon Lee; Minho Shim; Dongyoon Wee; Seon Joo Kim

**Formal title.** Decomposed Attention Fusion in MLLMs for Training-free Video Reasoning Segmentation

**Dates.** First submission: 2025-10-22 · Body updated: 2026-04-23 · Formal publication year: 2026

**Contribution.** Extracts point prompts from frozen MLLMs with object-minus-background attention and complementary video/frame fusion, then selects SAM2 trajectories.

**Mechanism.** Uses vision-max-weighted head rollout. Object attention minus background-prompt attention excluding the target is clamped/min-max normalized, then high-resolution frame and low-resolution video features are fused. Hotspot points drive SAM2 propagation/NMS. Penalties on negative/low attention and SAM confidence select tracklets. In the pinned demo, object-minus-background video/frame maps are normalized globally/per frame, resized and averaged, then globally normalized. The direct-mask branch applies Otsu to each 8-bit frame map. The SAM2 branch uses grid centers above the point threshold as positive prompts; its default point and final-score thresholds are both 0.8. The demo uses 16 frames and smoothing windows 3/7.

**Models and foundations.** Frozen Qwen2.5-VL-7B/InternVL3 and other MLLMs plus SAM2-Hiera-Large; no parameter training.

**Training and supervision.** Default rollout uses middle layer 14 and point/track thresholds .8/.8, chosen through evaluation ablations. The training-free method retains configuration selection while avoiding a new GT-mask-trained head.

**Complete budget.** Count repeated video/frame processing for object/background prompts, SAM2 candidate propagation and filtering. Doubled frame width/height or tiling changes the visual budget. Unified hardware/end-to-end latency is unreported, with inference costs separate from training requirements.

**Controlled results.** Qwen2.5 ReasonVOS raw-attention J&F 20.6 → complete SAM pipeline 63.9. RefDAVIS video 65.9/frame 67.4 → fusion 75.2. Vision-max rollout gives 75.2/63.9 versus standard 68.4/56.8. InternVL-14B ReVOS 47.0 is below 8B 47.4.

**Protocol and denominators.** Thresholds .9/.9 give ReasonVOS 66.4 versus default 63.9 but RefDAVIS 74.2 versus 75.2. Defaults are a cross-dataset compromise. Raw attention masks and SAM-refined masks evaluate different pixel-output pathways.

**Output interface.** Object/background × video/frame rollout → points → SAM2 tracklets.

**Comparative setting.** Distinguish SteerSeg GT soft-prompt training and DA-CoT entropy gating by attention function and supervision cost.

**Conditions and limitations.** Background hotspots may still obtain high SAM confidence. Multilayer/multimodal attention correlation leaves reasoning faithfulness open. Backbone scaling has domain-specific returns; MeViS 48.1 remains below several supervised methods.

**Tasks and benchmarks.** RefDAVIS, ReasonVOS, ReVOS, MeViS and RefYTVOS; direct-attention-mask and SAM-refined protocols stay separate.

**Relevant sections.** 2510.19592v2: Section 3, Equations 1–8; Section 4, Tables 1–8; embedded prompt/robustness/part analysis.

## LENS-Keypoints: Robust Reasoning Segmentation for Open-World MLLMs without Catastrophic Forgetting

2025-10-19 · first submission · IJCV 2026 · Read version: 2510.16785v2

[Paper](https://arxiv.org/abs/2510.16785) · [PDF](https://arxiv.org/pdf/2510.16785v2) · [Code](https://github.com/HKUST-LongGroup/LENS) · [Body](https://arxiv.org/html/2510.16785v2) · [Venue](https://link.springer.com/article/10.1007/s11263-026-03118-1)

**Task and protocol:** LENS-Keypoints study 2510.16785 freezes the MLLM and trains external heads. Attention supervision resizes a 24×24 map to 128×128 for GT-mask alignment, jointly training final-mask BCE/Dice. Preserve selected settings of 16 slots, patch3, NMS radius4, peak-relative threshold0.4 and candidate-copy/padding behavior. Count slots separately from distinct keypoints. Distinguish this study from the separate RL LENS by canonical ID, recording read-revision, IJCV online and issue dates separately.

**Proceedings and version:** The IJCV page assigns LENS-Keypoints to volume 134, issue 12, with issue month 2026-12 and online date 2026-11-10. The citation_cover_date 2026-12-01 denotes the issue cover; the article date follows the online field, and the unknown final page remains empty.

**Implementation scope:** The selected keypoint configuration uses 16 slots, patch size 3, NMS radius 4 and a threshold of 0.4 times each heatmap peak. When valid candidates are insufficient, it copies the first candidate and records a separate padding mask; distinguish slot counts from distinct points. Retain the frozen-MLLM external-head/SAM interface under study 2510.16785, with BCE/Dice weights 2/4.

**Authors.** Jiazhen Liu; Long Chen

**Dates.** First submission: 2025-10-19 · Body updated: 2026-11-11 · Formal publication year: 2026

**Contribution.** Trains a keypoint head on accessible intermediate features of a frozen MLLM to add segmentation tools, while separately evaluating general tasks and routing.

**Mechanism.** Middle-layer image/text features enter a 2-layer Transformer that relearns attention/features. A start-of-answer heatmap uses NMS and Taylor subpixel refinement for 16 points. Local/global descriptors provide SAM position/label embeddings. Training uses GT-attention BCE and mask BCE/Dice; after prefill, no SEG generation is required.

**Models and foundations.** Main LLaVA1.5-7B layer 14 plus SAM-H; additional Qwen2-VL-2B/LLaVA-OV-7B settings; an external 668M head.

**Training and supervision.** 8 × A800; 256k sampled training examples = 10 epochs × 100 steps × 256. Semantic/RES/ReasonSeg sampling is 9:1:1, without added VQA. The entire MLLM stays frozen while the external head trains at lr 5e-5, Dice weight 4/BCE 2.

**Complete budget.** Table 7 uses each model's official recipe. The 668M head exceeds approximately 305M LoRA parameters; reported memory accounting is 10×8+16 GB versus 30×8, with approximately 16 GPUh and 182 ms for the segmentation branch on one A800. Routing, follow-up crops and complete-agent costs are separate.

**Controlled results.** ReasonSeg test is 56.5 gIoU/57.3 cIoU, with bootstrap cIoU 95% CI 52.5–62.7. The .4 difference from LISA 56.9 cIoU leaves significance unestablished. LLaVA MMBench declines 66.5 → 64.0, by 2.5. Small-target gIoU 40.8 → crop 43.9 uses another forward pass. Routing on 1000 queries gives 96.4% overall accuracy for LLaVA and 9.2% false activation. Follow-up is outside that routing evaluation.

**Protocol and denominators.** Here LENS means Leveraging kEypoiNts, distinct from 2508.14153 Learning to Segment Anything with unified reinforcement. Frozen-feature access excludes APIs exposing only text outputs. The 256k training samples versus LISA 800k also define different budgets.

**Output interface.** Frozen MLLM middle layer → external attention/keypoint head → SAM; separate agent routing.

**Comparative setting.** Distinguish LENS post-generation 64-query connection and RL. Both this method and SteerSeg supervise attention, while a 668M head and 64 soft prompts have different capacities/costs.

**Conditions and limitations.** Freezing preserves original weights, while routing/input changes can alter behavior. Baseline scores near 0 may involve output-protocol effects, leaving underlying knowledge retention a separate question. Incorrect attention regions also limit the external head.

**Tasks and benchmarks.** ReasonSeg/RefCOCO; MME/MMBench/MMMU/MMStar; routing on 1000 queries and a 140-small-target subset.

**Relevant sections.** 2510.16785v2: Sections3–5, Tables2–9, routing and bootstrap; formal IJCV metadata gives online date2026-11-10.

## REALM: REALM: An MLLM-Agent Framework for Open World 3D Reasoning Segmentation and Editing on Gaussian Splatting

2025-10-18 · first submission · CVPR 2026 · Read version: 2510.16410v3

[Paper](https://arxiv.org/abs/2510.16410) · [PDF](https://arxiv.org/pdf/2510.16410v3) · [Body](https://arxiv.org/html/2510.16410v3) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_REALM_An_MLLM-Agent_Framework_for_Open_World_3D_Reasoning_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** REALM Table 2 lists 100 scenes and 1,444 prompt-mask pairs, while the prose summarizes 100+ scenes/1k+ pairs. Actual LERF/3D-OVS evaluation uses reannotated 2/5-scene subsets. Separate Figurines single-scene component mIoU 0.95 from whole-REALM3D results. Defaults use 24 view clusters, 8 global views and 50 local optimization steps per query. Account separately for scene 3DGS/ID-field fitting and query optimization, interpreting MLLM/SAM-assisted annotations and geometric-mask metrics by their units.

**Authors.** Changyue Shi; Minghao Chen; Yiping Mao; Chuxiao Yang; Xinyuan Hu; Jiajun Ding; Zhou Yu

**Dates.** First submission: 2025-10-18 · Body updated: 2026-03-10 · Formal publication year: 2026

**Contribution.** Selects targets by multiview voting over a 3D Gaussian instance field, then refines 3D selection with local-view pseudo masks to connect implicit language and 3D editing.

**Mechanism.** Cross-view SAM instances are associated through propagation to train Gaussian instance features/classifiers. Per-view LMSeg uses MLLM boxes/categories/rationales → SAM → field instance IDs. Clustering 24 cameras selects 8 multi-instance global views for voting, followed by 50 L1-mask-alignment steps on target-visible local views.

**Models and foundations.** Qwen2.5-VL/MLLM agent plus SAM and a 3DGS instance field/classifier, organized as a pipeline rather than a newly trained end-to-end 3D-specific MLLM.

**Training and supervision.** Avoids large-scale 3D-language-model posttraining while retaining scene optimization: fit 3DGS/ID fields first, then local optimization per query. REALM3D has 1444 prompt-mask pairs across 100 scenes with Qwen/SAM-assisted annotation. Implicit-query rewrites cover only 2 LERF scenes and 5 3DOVS scenes.

**Complete budget.** Runs on a 3090. For Figurines, parallel global-view calls take 2.53 s, local calls 2.48 s and 50 optimization steps 3.67 s, totaling 8.68 s; scene construction/reconstruction and annotation are excluded. Single-channel mask-rendering speed has a narrower scope than complete-query throughput.

**Controlled results.** Main REALM3D results are 82.30 mIoU/70.37 mBIoU. In the same Figurines scene, GSGroup .32 → + Qwen .78 → global .89 → local .95 mIoU. Additional local iterations can overfit selected views.

**Protocol and denominators.** The single-scene .95 and aggregate REALM3D 82.30 use different scopes. LERF 92.88/3DOVS 93.68 describe relabeled subsets, distinct from full original benchmarks. Field-ID predictions depend on the existing instance partition.

**Output interface.** 3DGS instance field → multiview MLLM/SAM ID voting → local pseudo-mask optimization.

**Comparative setting.** Separate direct point-cloud decoders and 2D-pseudo-mask projection; control 3D-language reasoning, instance-field quality and multiview optimization stage by stage.

**Conditions and limitations.** Annotation and inference use related MLLM/SAM tools, creating possible shared-model preferences. Avoiding specialized 3D posttraining retains scene supervision/optimization. Editing illustrations provide qualitative evidence, with occlusion preservation and interaction safety requiring separate endpoints.

**Tasks and benchmarks.** Relabeled LERF/3DOVS subsets and REALM3D; mIoU/mBIoU; 3D editing is chiefly qualitative.

**Relevant sections.** 2510.16410v3: Section 3, Equations 1–8; Section 4, Tables 1–4 and single-scene ablations.

## CoPRS: CoPRS: Learning Positional Prior from Chain-of-Thought for Reasoning Segmentation

2025-10-13 · first submission · ICLR 2026 · Read version: 2510.11173v3

[Paper](https://arxiv.org/abs/2510.11173) · [PDF](https://arxiv.org/pdf/2510.11173v3) · [Code](https://github.com/ZhenyuLU-Heliodore/CoPRS) · [Body](https://arxiv.org/html/2510.11173v3) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4048c740bec4c682b17c640f584d2762-Abstract-Conference.html)

**Task and protocol:** CoPRS appendix separates actor, rollout and frozen-reference workers. Rollout generates text; reference decodes reward masks/group advantages; actor decodes masks for GT segmentation loss before joint backpropagation. Account separately for offline image features, language decoding and pixel modules. Preserve released group8, lr1.6e-6 and Dice2/focal5 after 300 steps separately from paper Dice3/focal10 after 1500 steps, with inherited ReasonSeg-training permissions and shared-image filtering across splits.

**Proceedings and version:** The ICLR 2026 page lists CoPRS on pages 37940–37959, with citation_publication_date 2026-04-20 and 7 ordered authors matching the read version. Proceedings dates and existing training and evaluation protocols are tracked separately.

**Implementation scope:** The selected mask reward combines 0.5 soft IoU, 0.2 soft Dice and 0.3 hard IoU, with outer weights 0.3 format and 0.7 mask. The released RefCOCO script uses group 8, base learning rate 1.6e-6 and supervision coefficient 0.3, switching at 300 steps to Dice 2/focal 5. Retain the paper 1500-step Dice 3/focal 10 recipe separately.

**Authors.** Zhenyu Lu; Liupeng Li; Jinpeng Wang; Yan Feng; Bin Chen; Ke Chen; Yaowei Wang

**Dates.** First submission: 2025-10-13 · Body updated: 2026-03-19 · Formal publication year: 2026

**Contribution.** Generates a condensed position token after CoT, directly queries pixel features for a supervised heatmap and combines GRPO with pixel losses.

**Mechanism.** An MLP maps REF_POS hidden states to a query. Multihead attention over SAM-H image keys and 2 convolutions form a prior; 3 convolutions plus a two-way decoder produce masks. Mask reward combines softIoU weight .5, softDice .2 and hardIoU .3, plus format reward. GT-prior BCE and mask Dice/focal supply simultaneous supervision.

**Models and foundations.** Qwen2.5-VL-3B/7B plus frozen SAM-ViT-H encoder and a 4.7M mask decoder.

**Training and supervision.** Trains separately on RefCOCO/+/g, removing shared COCO images across splits; ReasonSeg is excluded. Uses 8 × A100 80GB, G8/batch 16 and a planned 31250 steps. Body lr 2e-6 differs from appendix 1.6e-6, retained as separate recipes. Segmentation λ=.3; after 1500 steps, Dice/focal weights are 3/10.

**Complete budget.** Image-encoder features are precomputed offline. MLLM input is ≤ 705600 px/900 visual tokens, SAM input 1024², with at most 2000 response tokens. The 4.7M figure counts only the mask decoder; the full 7B-based system has 8.93B parameters.

**Controlled results.** 7B ReasonSeg test is 59.8/55.1 versus Seg-Zero 57.5/52.0; 3B gives 57.8/52.7 with metric-dependent comparisons against 7B baselines. Figure 6 favors joint GRPO/supervision but also changes the decoder, leaving multiple active factors.

**Protocol and denominators.** Correlations among same-image/query heatmap IoU, mask IoU and judge consistency leave a causal CoT-quality effect unidentified. The appendix reference worker decodes masks for rewards while the actor decodes supervised masks; scoring and updating modules have distinct roles.

**Output interface.** CoT → REF_POS → query/key prior → trainable mask decoder.

**Comparative setting.** Distinguish SegCompass concept decomposition, LENS query connection and DPAD geometry interfaces. Reward and pixel gradients both contribute to updates.

**Conditions and limitations.** Format reward is .9 beyond 2048 characters, with characters distinct from a 2048-token hard cap. Figure 6 lacks readable exact values for some ablations. Offline visual encoding and multiple workers/rollouts add training costs beyond one network pass.

**Tasks and benchmarks.** RefCOCO/+/g cIoU, ReasonSeg g/c, and heatmap–mask/Gemini-judge correlation analyses.

**Relevant sections.** 2510.11173v3: Sections 3–4, Tables 1–4/Figure 6; embedded Appendix B implementation, workers and reward settings.

## Text4Seg++: Text4Seg++: Advancing Image Segmentation via Generative Language Modeling

2025-09-08 · first submission · arXiv 2025 · Read version: 2509.06321v1

[Paper](https://arxiv.org/abs/2509.06321) · [PDF](https://arxiv.org/pdf/2509.06321v1) · [Body](https://arxiv.org/html/2509.06321v1) · [Venue](https://arxiv.org/abs/2509.06321)

**Task and protocol:** Text4Seg++ adds 126 semantic-brick codes: 63 foreground and 63 background length bricks. On RefCOCO with the Qwen tokenizer at 64×64, image-wise descriptors average 767.6 tokens, box-wise descriptors 283.0, and bricks reduce this to 150.4. These counts cover mask representations; box localization, complete responses and optional SAM refinement have separate cost. Distinguish unified Text4Seg++ from task-specific Text4Seg, 32/64 resolution and training data, retaining GT-text encoding supervision.

**Authors.** Mengcheng Lan; Chaofeng Chen; Jiaxing Xu; Zongrui Li; Yiping Ke; Xudong Jiang; Yingchen Yu; Yunqing Zhao; Song Bai

**Dates.** First submission: 2025-09-08 · Body updated: 2025-09-08

**Contribution.** Autoregressively represents masks as binary semantic bricks inside boxes, unifying referring, reasoning, target-absent and remote-sensing segmentation in one language model.

**Mechanism.** B-SD first generates ref/roi IDs and 64-bin boxes, then raster-ordered fg1…63/bg1…63 bricks, 126 added tokens. Row-wise encoding preserves row structure. Optional SAMRefiner refines masks; native and refined results are reported separately.

**Models and foundations.** Primarily Qwen2-VL-7B, with Qwen2.5-14B/InternVL and other settings; optional SAMRefiner ViT-H.

**Training and supervision.** GT masks are text-encoded for CE; LoRA r128 on 8 × H100, batch 128, AdamW lr 2e-4 and warmup .03. Training includes ReasonSeg, MUSE, RefCOCO/grefCOCO, remote sensing and LLaVA665k, defining supervised exposure to ReasonSeg.

**Complete budget.** At 64² resolution, I-SD uses 767.6 tokens, B-SD without bricks 283.0 and with bricks 150.4. These are sequence-length comparisons, with end-to-end latency and optional SAM costs separate. Vocabulary expansion also changes model parameters.

**Controlled results.** Table II, 7B mean cIoU across 8 splits is 79.3 without refinement and 78.9 with it; RefCOCOg test changes 80.4 → 78.9. Table IV ReasonSeg test is 57.1/52.1 g/c. Table XI, the 32² brick ablation gives RefCOCO 79.7 → 79.7, with sequence compression as the main gain.

**Protocol and denominators.** Separate 32²/64² resolutions, SAM use, task-specific Text4Seg and unified Text4Seg++. Averages across splits/metrics have different denominators from a single test score. grefCOCO target-absent behavior is a separate endpoint from box generalized IoU.

**Output interface.** Ref/roi plus box plus binary run-length bricks → native mask; optional SAM refinement.

**Comparative setting.** HiMTok learned codebooks, UFO visual-token similarity and OMG-LLaVA query tokens use distinct discrete/continuous interfaces.

**Conditions and limitations.** Grid/box quantization affects small objects and boundaries. Comparisons with older models also change backbones, resolution and data. Use no-refiner rows to assess outputs without an external mask decoder.

**Tasks and benchmarks.** RefCOCO/+/g, grefCOCO, ReasonSeg/MUSE, RRSIS_D/EarthReason and VQA.

**Relevant sections.** 2509.06321v1: Sections III-B/C; Section IV, Tables I–XI; Section IV-E ablations.

## LENS: LENS: Learning to Segment Anything with Unified Reinforced Reasoning

2025-08-19 · first submission · AAAI 2026 · Read version: 2508.14153v2

[Paper](https://arxiv.org/abs/2508.14153) · [PDF](https://arxiv.org/pdf/2508.14153v2) · [Code](https://github.com/hustvl/LENS) · [Body](https://arxiv.org/html/2508.14153v2) · [Venue](https://ojs.aaai.org/index.php/AAAI/article/download/38405/42367)

**Task and protocol:** This LENS is unified reinforced segmentation study 2508.14153. Its appendix defines box/mask accuracy as squared IoU; selected entry points enable corresponding components by switch. Separate alignment-stage query-count ablations from post-RL results, retaining main-text IoU descriptions versus squared rewards by source. Training includes pixel supervision and connector/decoder updates. Record 64 queries, a 4-layer connector, detach settings and released Stage2 eight-epoch configuration by entry point; distinguish ReasonSeg training from unseen GS-Eval task permissions.

**Implementation scope:** The selected reward entry squares box IoU; the Stage2 trainer adds squared mask IoU when enabled. The Qwen-connector model defaults to 64 queries and a 4-layer connector. The released 3B Stage2 script uses 8 epochs, per-device batch 8, accumulation 4 and group 8. A detach switch controls pixel-loss propagation to language hidden states; retain paper settings separately.

**Authors.** Lianghui Zhu; Bin Ouyang; Yuxuan Zhang; Tianheng Cheng; Rui Hu; Haocheng Shen; Longjin Ran; Xiaoxin Chen; Li Yu; Wenyu Liu; Xinggang Wang

**Dates.** First submission: 2025-08-19 · Body updated: 2025-11-18 · Formal publication year: 2026

**Contribution.** Appends contextual queries after CoT and box generation to connect SAM2, jointly optimizing format/box/mask rewards and pixel supervision.

**Mechanism.** After CoT and boxes, 64 learnable queries aggregate context in another forward pass. A 4-layer, 2048-dimensional Qwen-style Transformer connector maps them to SAM2 prompts. Alignment freezes MLLM/SAM and trains queries/connector; subsequent GRPO plus segmentation losses update components other than the segmentation image encoder.

**Models and foundations.** Main Qwen2.5-VL-3B plus SAM2-Large; additional Qwen2-VL-2B.

**Training and supervision.** Alignment on RefCOCO/+/g: 25 epochs/batch 128/lr 3e-5. RL: 16 epochs/batch 64/group 8/lr 3e-6, format/box/mask reward weights each 1 and pixel-loss weight 1. The appendix specifies ReasonSeg training for reasoning segmentation; GS-Eval is out-of-domain evaluation without GS-Train.

**Complete budget.** 16 × L40S; 64 queries, maximum prompt 2048/completion 768 and SAM input 1024². Table A4 component latencies: MLLM 1.5 s, queries 0.07 s, connector 0.002 s and SAM2 0.025 s. The connector has approximately 206.3M parameters beyond the 0.13M queries.

**Controlled results.** Table 2, 3B ReasonSeg test is 57.2/58.0 gIoU/cIoU and GS-Eval 67.0/78.3. Seg-Zero-3B GS 67.3/68.9 reverses rank depending on metric. Table A3 with the same SAM2 incrementally adds context/alignment/RL: RefCOCO testA cIoU 79.3 → 80.4 → 80.9 → 82.7.

**Protocol and denominators.** The main text describes box/mask rewards as IoU, while appendix training curves specify squared IoU. Table 3 with 1/64/128 queries reports 85.9/87.9/87.2 during alignment, a different stage from final post-RL 82.7. GS zero-shot and ReasonSeg training exposure are distinct settings.

**Output interface.** 64 contextual queries after CoT/boxes → Transformer connector → SAM2.

**Comparative setting.** Distinguish AnchorSeg fixed-query banks by post-generation context reading and joint RL. DGSeg post-output fusion and SCoSeg pre-prompt branching are different interventions.

**Conditions and limitations.** RL gains share pixel supervision, decoder updates and alignment as active factors. CoT visualizations leave causal faithfulness open. Tables 5/A3 agree on alignment-only 80.9, with stage/configuration conditions retained per row. Added queries/connector and the second forward pass add costs.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg val/test and GroundingSuite-Eval.

**Relevant sections.** LENS method Equations 1–7; experimental Tables 1–5; Appendix A, Tables A1–A4, More Module Details and Rewards.

## Veason-R1: Reinforcing Video Reasoning Segmentation to Think Before It Segments

2025-08-15 · first submission · CVPR 2026 · Read version: 2508.11538v1

[Paper](https://arxiv.org/abs/2508.11538) · [PDF](https://arxiv.org/pdf/2508.11538v1) · [Code](https://github.com/SitongGong/Veason-R1) · [Body](https://arxiv.org/html/2508.11538v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Gong_Reinforcing_Video_Object_Segmentation_to_Think_before_it_Segments_CVPR_2026_paper.html)

**Task and protocol:** In read v1 Veason-R1 3B ablations, CoT-SFT followed by GRPO exceeds GRPO-only by 3.0/2.6 ReVOS referring/reasoning J&F. The grounding-only control fixes the first target-visible frame, changing frame selection and visibility together. Separate 10K ReVOS supervision, GT-area-ratio keyframe rewards, per-frame mask rewards and whole-video propagation costs. Report unseen-training MeViS and the ReasonVOS long-query subset separately; retain the formal seven-author and read-v1 six-author sequences.

**Proceedings and version:** The CVPR 2026 directory lists 7 ordered authors: Sitong Gong, Yunzhi Zhuge, Lu Zhang, Jiazuo Yu, Pingping Zhang, Xu Jia and Huchuan Lu. The read manuscript retains its 6-author order: Sitong Gong, Lu Zhang, Yunzhi Zhuge, Xu Jia, Pingping Zhang and Huchuan Lu. The directory adds Jiazuo Yu and changes the order; both source-specific lists are retained.

**Implementation scope:** The selected video reward sums format, keyframe and accuracy terms. Keyframe score is that frame's GT area divided by maximum GT area; accuracy combines Hungarian box-IoU matching with average framewise GT IoU of SAM2-propagated masks. Timestamps map through frame_ids. Video coverage, frame alignment and training-time GT access define comparison conditions.

**Authors.** Sitong Gong; Lu Zhang; Yunzhi Zhuge; Xu Jia; Pingping Zhang; Huchuan Lu

**Formal title.** Reinforcing Video Object Segmentation to Think before it Segments

**Formal authors.** Sitong Gong; Yunzhi Zhuge; Lu Zhang; Jiazuo Yu; Pingping Zhang; Xu Jia; Huchuan Lu

**Dates.** First submission: 2025-08-15 · Body updated: 2025-08-15 · Formal publication year: 2026

**Contribution.** Jointly reinforces whole-video keyframe selection and multi-object box localization, then completes video reasoning segmentation through SAM2 propagation.

**Mechanism.** Seed1.5-VL with GT-area top-5 frames creates CoT cold starts. GRPO rewards format, GT-relative visible area, matched-box IoU and mean IoU of frozen-SAM2 propagated masks against GT. Unified consistency therefore includes supervised GT accuracy alongside temporal behavior.

**Models and foundations.** Qwen2.5-VL-3B/7B plus frozen SAM2.

**Training and supervision.** Stratified 10k ReVOS examples; CoT-SFT LoRA r8 precedes GRPO. SFT lr 1e-4 and RL lr 1e-6, 1 epoch each; RL group 8/batch 16/KL 0.005. MeViS is excluded from training.

**Complete budget.** 2 × A100, 560² frames and maximum response 1024. Each RL rollout requires SAM2 propagation for rewards. Timestamp selection follows whole-video context; full video reading/propagation latency is incompletely reported.

**Controlled results.** 3B ReVOS referring/reasoning/overall J&F is 63.0/56.8/59.9; 7B is 63.6/59.0/61.3. Removing spatial/unified/temporal rewards from 3B gives reasoning 53.9/56.1/54.9. Table 5 pure GRPO 54.2, CoT-SFT 41.6 and two-stage 56.8 show recipe-specific effects.

**Protocol and denominators.** MeViS 3B/7B 51.2/52.2 J&F uses no training on that dataset. The ReasonVOS long-query subset differs from all 458 queries. Keyframe selection and propagation access the full video, defining an offline-context protocol.

**Output interface.** Whole video → key timestamp plus multi-object boxes → SAM2 propagation.

**Comparative setting.** Omni-R1 local instruction rewriting and MedVol-R1 slice anchors also select evidence, with different data, GT rewards and access protocols.

**Conditions and limitations.** The fixed-first-target-frame ablation also changes visibility, confounding a pure joint-loss effect. Correctly naming a tiger can still yield a wrong mask, and fastest-boat constraints may be missed. Formal CVF title/byline changes coexist with v1-specific experiments; retain version-specific results.

**Tasks and benchmarks.** ReVOS; ReasonVOS setting with 91 videos/253 long queries; MeViS zero-shot.

**Relevant sections.** 2508.11538v1: Section 4; Section 5, Tables 1–6; embedded Appendices A/B/D.

## HRSeg: HRSeg: High-Resolution Visual Perception and Enhancement for Reasoning Segmentation

2025-07-17 · first submission · arXiv 2025 · Read version: 2507.12883v2

[Paper](https://arxiv.org/abs/2507.12883) · [PDF](https://arxiv.org/pdf/2507.12883v2) · [Body](https://arxiv.org/html/2507.12883v2) · [Venue](https://arxiv.org/abs/2507.12883)

**Task and protocol:** HRSeg supervises semantic selection with candidate/GT IoU distributions and supplements coverage through IoP regression. IoP divides candidate∩GT area by candidate area. Evaluate candidate recall, semantic scoring, IoP-based supplementation and union masks separately, distinguishing high IoP for partial targets from complete target coverage. Match ReasonSeg with/without target-set fine-tuning, long/short queries, backbones and resolutions by table condition, retaining source prose-versus-table gain differences.

**Authors.** Weihuang Lin; Yiwei Ma; Xiaoshuai Sun; Shuting He; Jiayi Ji; Liujuan Cao; Rongrong Ji

**Dates.** First submission: 2025-07-17 · Body updated: 2025-08-13

**Contribution.** Adds global/local high-resolution features and region interaction to SAM proposals, learning semantic similarity and IoP to select/merge target masks.

**Mechanism.** LLaVA SEG acts as a selection query. SAM proposals come from a 32 × 32 point grid. HRP fuses DINOv2 low-resolution 518 and local 1036 crops; HRE cross-attends from regions to the whole image. The selection head uses KL against GT-IoU distributions, IoP MSE and text CE to rank existing candidates.

**Models and foundations.** LLaVA-7B-v1.1, optionally 1.6; SAM proposals plus DINOv2-ViT-L.

**Training and supervision.** Approximately 1 day, per-GPU batch 2/lr 3e-4 and LoRA. Semantic/RES/ReasonSeg/LLM-Seg40K mixtures have task-specific fine-tuning settings. GPU number/model and complete inference budgets are unspecified.

**Complete budget.** Default N=2 uses 1036² plus 518² global input, 2 HRE layers and γ=.8. Count 32²-point candidate generation and multiple crops. Unified end-to-end speed is unreported.

**Controlled results.** Default ReasonSeg test without fine-tuning is 46.6/42.6 → fine-tuned 51.6/50.5. LLaVA1.6 plus fine-tuning gives 57.0/57.2. N=2 → N=4 raises val gIoU 57.4 → 59.3 with more cost. Top-1 similarity gives 52.4 gIoU → multi-selection 56.9 → threshold .7 at 57.4.

**Protocol and denominators.** IoP is candidate∩GT divided by candidate area, distinct from IoU. Partial candidates can pass, and top-K semantic/intersection selection affects set completeness. Long/short-query tables differ from the gain narrative; retain table-specific results.

**Output interface.** SAM candidates plus DINO global/local features → HRP/HRE → SEG similarity/IoP selection and union.

**Comparative setting.** Compare NOVO IoP postprocessing and FlowSeg candidate oracles by separating proposal quality, conditional matching and boundaries, while matching input resolution.

**Conditions and limitations.** Missing proposals constrain selection recall. Resolution, backbone and ReasonSeg fine-tuning jointly affect scores; LLaVA-version gains have their own contribution. Without fine-tuning describes a target-data configuration, with other training-source exposure requiring separate accounting.

**Tasks and benchmarks.** ReasonSeg, LLM-Seg40K and RefCOCO/+/g; single-mask versus top-K=10 intersected with a predicted-IoP threshold.

**Relevant sections.** 2507.12883v2: Section 3, Equations 1–16; Section 4, Tables 1/5–8.

## R2S: Enhancing Spatial Reasoning in Multimodal Large Language Models through Reasoning-based Segmentation

2025-06-29 · first submission · arXiv 2025 · Read version: 2506.23120v1

[Paper](https://arxiv.org/abs/2506.23120) · [PDF](https://arxiv.org/pdf/2506.23120v1) · [Body](https://arxiv.org/html/2506.23120v1) · [Venue](https://arxiv.org/abs/2506.23120v1)

**Task and protocol:** R2S 3D ReasonSeg contains 29,151 samples, split 25,185/3,966 train/val, averaging 19.6 words and 5.4 relevant objects. Annotate/evaluate relevant objects separately from target masks. Generation combines SceneVerse object descriptions, point-cloud positions/sizes and Llama3.1 with rule filtering. Training randomly adds/drops relevant objects; test priors are model predictions. Record 0.02-meter voxels, a 6-layer mask decoder and 6-layer QFormer as 3D settings, separating scene-mean gIoU from ScanRefer threshold accuracy.

**Authors.** Zhenhua Ning; Zhuotao Tian; Shaoshuai Shi; Guangming Lu; Daojing He; Wenjie Pei; Li Jiang

**Dates.** First submission: 2025-06-29 · Body updated: 2025-06-29

**Contribution.** Segments question-relevant objects first, then rereads point clouds with instance-level visual priors for complex 3D relational target localization.

**Mechanism.** OneFormer3D encodes superpoints and a Q-Former compresses them into latents for frozen OPT. First-round SEG predicts related-object masks and mask-pooled features. A second Q-Former refines full-cloud, text and related-instance features; the LLM generates target SEG for final mask decoding.

**Models and foundations.** Frozen OPT-1.3B plus OneFormer3D SparseConv/6-layer mask decoder and a 6-layer, 768-dimensional Q-Former.

**Training and supervision.** Joint ScanQA/ScanRefer/ScanNet200/3D-LLM subsets/SceneVerse/3D ReasonSeg. Llama3.1 uses object annotations to generate relational reasoning and related-object labels, followed by rule filtering. Randomly dropping/adding related objects during training reduces fixed-GT-prior overfitting. Text CE weight 0.5, BCE/Dice each 1; every component except the LLM trains.

**Complete budget.** 8 × H20; 300K sampled points per scene, 32 latents, lr 1e-4 → 1e-6. Appendix Table 6 on one H20: 3D ReasonSeg base 0.29 s → R2S 0.67 s; ScanRefer 0.23 → 0.62 s, showing an accuracy/latency trade-off.

**Controlled results.** Table 2, adding 3D ReasonSeg data → then adding R2S: ScanRefer Acc@0.5 43.6 → 48.7 and 3D ReasonSeg gIoU 29.2 → 33.1. Table 3 without prior refinement gives 27.5, text-only priors 29.8 and visual-instance priors 33.1.

**Protocol and denominators.** gIoU averages per-scene IoU, distinct from box generalized IoU. ScanRefer reports threshold accuracy. Compare data increments and R2S increments in separate rows. Related-object labels derive from training annotations; test priors are model predictions.

**Output interface.** Point-cloud superpoints → related-instance mask priors → Q-Former refinement → target mask.

**Comparative setting.** Compare instance and language priors with matched tasks. MedVol volumetric Dice and point-cloud gIoU use different units/endpoints; separate added data, trainable modules and two-round latency.

**Conditions and limitations.** LLM-synthetic data retain noise. With 16/32/48 latents, gIoU is 28.9/29.2/28.4, showing nonmonotonic capacity returns. The Loss Weight prose favors 1.0 while Table 5/implementation select 0.5; retain the table/implementation setting and the discrepancy.

**Tasks and benchmarks.** 3D ReasonSeg: 25185 train/3966 val, 29151 total; ScanRefer Acc@0.25/0.5; ScanQA language metrics.

**Relevant sections.** Sections 3.1–3.4, Equations 1–11; Section 4, Tables 1–5; Limitations; Appendices A/C, Table 6, and E implementation; 2506.23120v1.

## Seg-R1: Seg-R1: Segmentation Can Be Surprisingly Simple with Reinforcement Learning

2025-06-27 · first submission · arXiv 2025 · Read version: 2506.22624v1

[Paper](https://arxiv.org/abs/2506.22624) · [PDF](https://arxiv.org/pdf/2506.22624v1) · [Body](https://arxiv.org/html/2506.22624v1) · [Venue](https://arxiv.org/abs/2506.22624)

**Task and protocol:** Seg-R1 SFT→RL first trains on FCoT for one epoch, then applies group4/batch24 GRPO on COD10K/CAMO. Its pure-RL route first uses 3,000 DIS5K images for pre-RL before those tasks. Separate human trajectories, source data and pretrained-tool permissions across routes. Training at 768×768, inference at 1024×1024, 8 A100-80G GPUs and GT-mask rewards jointly bound comparison. Distinguish task-level pure RL from foundation-model training history.

**Authors.** Zuyao You; Zuxuan Wu

**Dates.** First submission: 2025-06-27 · Body updated: 2025-06-27

**Contribution.** Learns GRPO box/point/label policies from foreground-mask GT, tests transfer to textual referring/implicit segmentation and exposes exploitation of structural rewards.

**Mechanism.** Qwen2.5-VL boxes/points/labels prompt frozen SAM2. Rewards combine format with .7 IoU/.3 S-measure. S-measure-only optimization produces all-black masks; the mixture targets this behavior while retaining GT-mask supervision.

**Models and foundations.** Qwen2.5-VL-3B/7B plus frozen SAM2, with no added dedicated connector.

**Training and supervision.** FCoT 1500 = DUTS 1000/COD10K 400/CAMO 100, with human box/point trajectories and Gemini explanations. Routes include 1-epoch SFT then RL, or pure RL. Pure RL first uses DIS5K 3000 pre-RL, then COD10K/CAMO, totaling 7040 image-mask examples. G4/batch 24 on 8 × A100 80GB.

**Complete budget.** Training inputs 768²/inference 1024². Pure RL continues pretrained Qwen and uses GT foreground masks for rewards. Total GPUh and complete generation-plus-SAM latency are unreported; module count alone leaves complete costs unresolved.

**Controlled results.** 7B ReasonSeg test is 56.7/53.7 and 3B 55.3/46.6; 3B SFT+RL gives 42.4/30.0. CAMO pre-RL+RL Sα .805 is below SFT+RL .810. IoU-only reward Eϕ .889 exceeds mixed .853, showing metric-dependent reward trade-offs.

**Protocol and denominators.** FCoT manual trajectories and pre-RL high-resolution data differ between routes, confounding a matched-data/compute RL-versus-SFT causal experiment. Cross-domain gains apply to the reported settings.

**Output interface.** GT foreground masks → box/point/label GRPO → SAM2 → cross-task query evaluation.

**Comparative setting.** Separate SAM-R1/SAM-RSI/Seg-Zero by training data, rewards and model updates; preserve foreground-task controls and general-capability tests.

**Conditions and limitations.** Zero-shot transfer excludes target-domain training while retaining SAM/Qwen/source-task supervision. All-black reward exploitation demonstrates a metric loophole; adding IoU addresses that case with other possible loopholes outside the evidence.

**Tasks and benchmarks.** COD/SOD; cross-domain RefCOCO/+/g and ReasonSeg. CAMO Sα/Fβ/Eϕ/MAE are distinct from IoU.

**Relevant sections.** 2506.22624v1: Sections 3–4, Tables 3–6 and general-capability figures.

## MedSeg-R: MedSeg-R: Reasoning Segmentation in Medical Images with Multimodal Large Language Models

2025-06-12 · first submission · arXiv 2025 · Read version: 2506.10465v1

[Paper](https://arxiv.org/abs/2506.10465) · [PDF](https://arxiv.org/pdf/2506.10465v1) · [Body](https://arxiv.org/html/2506.10465v1) · [Venue](https://arxiv.org/abs/2506.10465v1)

**Task and protocol:** MedSeg-R open-ended VQA measures GT-word token recall and closed-ended VQA measures accuracy; report these separately from mask DSC/NSD. FLARE 2022 evaluates 13 abdominal organs through an explicit class-name template triggering SEG, separately from MedSeg-QA multi-round implicit semantics. Preserve known/unknown fields for over-10K image-mask pairs, physician caption review, patient/source splitting, training exposure and error-statistic definitions. Validate external clinical effectiveness separately.

**Authors.** Yu Huang†; Zelin Peng†; Yichen Zhao; Piao Yang; Xiaokang Yang; Wei Shen1​(🖂){}^{1(\textrm{\Letter})}

**Dates.** First submission: 2025-06-12 · Body updated: 2025-06-12

**Contribution.** Connects Mistral language understanding with SAM pixel modules for implicit medical queries and constructs multi-turn MedSeg-QA from clinician-reviewed captions.

**Mechanism.** CLIP image tokens project linearly into Mistral-7B language space. Text and SEG-related tokens condition a SAM-ViT-H grounding encoder/mask decoder. The body binds p-tag entities to SEG while leaving some token-extraction details unspecified.

**Models and foundations.** CLIP-ViT-H/14 plus Mistral-7B and SAM-ViT-H pixel-grounding modules.

**Training and supervision.** Joint weighted autoregressive CE and mask BCE/Dice. MedSeg-QA exceeds 10K image-mask pairs. GPT-4 generates captions, clinicians review and regenerate/manually correct them as needed, then multi-turn QA is generated. Complete epochs, batches and hardware recipes are unreported.

**Complete budget.** Two visual encoders and the pixel decoder contribute computation. The current version omits end-to-end latency, token/turn statistics and training GPU costs, leaving efficiency/real-time behavior unmeasured.

**Controlled results.** Table 4 FLARE2022: MedSeg-R DSC 0.8718 ± 0.1034 and NSD 0.9091 ± 0.0917; nnU-Net 0.8615 ± 0.0790/0.8972 ± 0.0824. This uses explicit organ-name templates. New implicit tasks have validation examples but no aggregate quantitative segmentation result.

**Protocol and denominators.** Open-ended VQA uses recall of GT word tokens and closed-ended VQA accuracy. Match open-ended metrics before cross-paper comparison. FLARE explicit segment-class-name templates evaluate a different condition from complex implicit clinical reasoning.

**Output interface.** Global medical image/text understanding → entity/SEG binding → SAM pixel grounding.

**Comparative setting.** Distinguish IBISAgent visible-mask feedback/correction and 3-center testing. A multi-turn-capable architecture requires separate evidence on correction benefits and budgets.

**Conditions and limitations.** Patient/source-level splits and training exposure, quantitative MedSeg-QA results, statistical units and the meaning of ± are incompletely documented. Clinician-reviewed captions and generated-QA reasoning have different validation scopes. Clinical effectiveness and cross-center reliability require additional outcomes.

**Tasks and benchmarks.** MedSeg-QA train/val, VQA-RAD, SLAKE, PathVQA and FLARE2022 with 13 organs.

**Relevant sections.** Sections 2.1–2.3: architecture/loss/data; Sections 3.1–3.2, Tables 2–4; 2506.10465v1.

## RSVP: RSVP: Reasoning Segmentation via Visual Prompting and Multi-modal Chain-of-Thought

2025-06-04 · first submission · ACL 2025 · Read version: 2506.04277v1

[Paper](https://arxiv.org/abs/2506.04277) · [PDF](https://arxiv.org/pdf/2506.04277v1) · [Body](https://arxiv.org/html/2506.04277v1) · [Venue](https://aclanthology.org/2025.acl-long.715/)

**Task and protocol:** RSVP latency uses an effective ReasonSeg-Test set labeled 754 images by the authors on one A100-40GB. Its 7B LLaVA stages take 9.20+0.77=9.97 seconds, Qwen stages 9.35+0.72=10.07 seconds, versus LISA-7B at 9.41 seconds. Match effective sets and versions, reporting grid-ROI/target-text distillation, supervised VLSM and commercial-API costs separately. Preserve this 754-image scope separately from other papers test populations and retain the RefCOCO/RefCOCOg training-source discrepancy.

**Proceedings and version:** The ACL 2025 page lists RSVP on pages 14699–14716, with publication month 2025-07 and DOI 10.18653/v1/2025.acl-long.715. Its 9-author order matches the read version; the exact publication day remains empty.

**Authors.** Yi Lu; Jiawang Cao; Yongliang Wu; Bozheng Li; Licheng Tang; Yangguang Ji; Chong Wu; Jay Wu; Wenbo Zhu

**Dates.** First submission: 2025-06-04 · Body updated: 2025-06-04 · Formal publication year: 2025

**Contribution.** Compresses MLLM reasoning into grid-region IDs and object names as spatial/semantic prompts for a trained vision-language segmentation module.

**Mechanism.** The image is divided horizontally/vertically into a grid. The MLLM infers object classes/attributes, region IDs and rationales; grid IDs become padded ROIs. A VLSM initialized from BEiT3/SAM uses text/region localization for segmentation, while the MLLM receives no task fine-tuning.

**Models and foundations.** GPT4o/Gemini1.5Flash or LLaVA-NeXT/Qwen2-VL-7B/2B, plus BEiT3/SAM VLSM.

**Training and supervision.** The source names RefCOCO for VLSM training and later RefCOCOg; retain both statements. LoRA/AdamW lr 1e-4/batch 256. The body reports approximately 16000 epochs with unclear units, left as stated without conversion to steps.

**Complete budget.** One A100 40GB. LLaVA-7B stage 1 takes 9.20 s plus segmentation .77 s = 9.97 s; Qwen-7B takes 10.07 s/2B 8.09 s, versus LISA-7B 9.41 s. Avoiding MLLM fine-tuning retains trained VLSM costs and these latency trade-offs.

**Controlled results.** GPT4o test is 60.3 gIoU/60.0 cIoU. LLaVA test is 55.9/50.7; the corresponding-version 55.9 differs from other papers' citation of 56.9. Further GPT-VLSM fine-tuning lowers gIoU 60.3 → 57.5 but raises cIoU 60.0 → 61.6. Val visual-only/text-only/both cIoU is 33.7/56.6/63.1.

**Protocol and denominators.** Training-free refers to added reasoning control or target-domain fine-tuning; VLSM retains supervised training. Grid ROIs and object text change together, confounding a pure CoT-length intervention. Preserve commercial API versions gpt4o2024-08-06/Gemini1.5flash002.

**Output interface.** Object inference plus grid IDs → semantic/spatial ROI → trained VLSM → mask.

**Comparative setting.** Compare CoT-Seg extra mask correction, EVOL text search and SegAgent prompt sets using separate training and inference budgets.

**Conditions and limitations.** Coarse grids, boundaries and absent targets affect ROIs; candidate recall lacks a GT-oracle characterization. Cross-paper comparisons require matched versions/effective subsets, and strong commercial APIs versus small local models change more than architecture.

**Tasks and benchmarks.** ReasonSeg, SegInW and others. The latency subset is labeled 754 images, separate from the usual 779 queries and other effective-sample definitions.

**Relevant sections.** 2506.04277v1: Sections3–4, Tables1–6 and Section6 limitations; formal ACL2025 proceedings metadata gives publication month2025-07.

## InterRVOS: InterRVOS: Interaction-aware Referring Video Object Segmentation

2025-06-03 · first submission · CVPR 2026 · Read version: 2506.02356v3

[Paper](https://arxiv.org/abs/2506.02356) · [PDF](https://arxiv.org/pdf/2506.02356v3) · [Body](https://arxiv.org/html/2506.02356v3) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Jin_InterRVOS_Interaction-Aware_Referring_Video_Object_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** InterRVOS trains on 8,000 videos/122,188 expressions and evaluates 738 videos/5,048 expressions after human correction. Actor and interaction target are distinct roles; score each mask and joint role coverage separately. Interpret blank target columns for single-object methods through interface capability. Separate AML-only conventional-RVOS transfer from the complete dual-role model, matching training data and target-set access for frozen image encoders, LoRA and SAM2-decoder supervision.

**Authors.** Woojeong Jin; Seongchan Kim; Jaeho Lee; Seungryong Kim

**Dates.** First submission: 2025-06-03 · Body updated: 2025-08-18 · Formal publication year: 2026

**Contribution.** Predicts actor and target separately in interactions and supervises selected layer/head attention with GT masks, extending evaluation beyond the subject alone.

**Mechanism.** ReVIOSa generates SEG_ACT and optional SEG_TAR from expressions, projecting their hidden states separately into SAM2. AML uses BCE between each token's video-patch attention and downsampled GT masks, alongside pixel CE/Dice and text CE. Visual attention selects layer/heads; the 1B model uses the top 4 heads in layer 22.

**Models and foundations.** Implemented with InternVL2.5-1B/4B plus SAM2. The general method describes a LLaVA-style interface, while the actual backbones are InternVL rather than LLaVA-7B.

**Training and supervision.** Updates LoRA and the SAM2 decoder with frozen image encoders; 10 epochs/batch 2. VidOR automatically supplies 8,000 training videos/122,188 expressions and 738 evaluation videos/5,048 expressions. Evaluation masks/descriptions receive human corrections.

**Complete budget.** 1B trains on 4 × RTX3090 for 12 h; 4B on 4 × A6000 for 16 h. Comparable whole-video inference latency is unreported. The 127K scale counts expressions, with videos as a separate unit.

**Controlled results.** 1B conventional RVOS J&F: baseline 57.0, AML 58.5, dual roles 59.6 and joint 62.0. For 4B, actor/target/conventional scores are 74.5/68.3/64.5. Top 4 heads give 62.0 versus top 5 at 60.6.

**Protocol and denominators.** Legacy single-target models leave the target column empty, indicating a different output interface from the dual-target model. Conventional RVOS appendix transfer uses the AML-only variant, separate from dual-role-token results. Cross-dataset zero-shot excludes target-dataset training.

**Output interface.** Dual-role SEG hidden states → two SAM2 prompts and masks.

**Comparative setting.** Distinguish MUSE multiple masks and PSG predicate states. Role direction, instance identity and temporally valid intervals define separate evaluation conditions.

**Conditions and limitations.** GT-aligned attention leaves explanation faithfulness open. Dual-role learning uses automatic interaction labels and additional target masks. Appendix same-data RefYTVOS gives Sa2VA 61.2 versus ReVIOSa 60.3, showing task-specific transfer returns.

**Tasks and benchmarks.** InterRVOS-127K; MeViS valid/valid_u, RefYTVOS and RefDAVIS; report actor/target and conventional RVOS separately.

**Relevant sections.** 2506.02356v3: Dataset/Architecture/Experiments, Tables 2–4; embedded Appendices A/C/D.3–4.

## PixelThink: PixelThink: Towards Efficient Chain-of-Pixel Reasoning

2025-05-29 · first submission · arXiv 2025 · Read version: 2505.23727v1

[Paper](https://arxiv.org/abs/2505.23727) · [PDF](https://arxiv.org/pdf/2505.23727v1) · [Body](https://arxiv.org/html/2505.23727v1) · [Venue](https://arxiv.org/abs/2505.23727)

**Task and protocol:** PixelThink SAT/RST divide scaled gIoU or judge RScore by model parameters P in billions and sqrt(reasoning-token count+1). RScore averages 1–10 ratings for completeness, grounding and fluency/clarity. Difficulty selects short/long references. Report raw pixel scores, judge scores and composite efficiency before interpreting URSS weights. Preserve the ReasonSeg-Diff val counts 51/102/45 totaling 198 versus prose 199, the soft-length-factor range and complete-call costs as inherited conditions.

**Authors.** Song Wang; Gongfan Fang; Lingdong Kong; Xiangtai Li; Jianyun Xu; Sheng Yang; Qiang Li; Jianke Zhu; Xinchao Wang

**Dates.** First submission: 2025-05-29 · Body updated: 2025-05-29

**Contribution.** Modulates training length rewards with external difficulty and generation-probability margins, evaluating segmentation/explanation through composite per-token measures.

**Mechanism.** GT geometry, the authors' mask-accuracy term and format rewards are multiplied by a soft length factor. Easy budget is 96, hard is 256 + 25 × uncertainty, and medium is unconstrained. Uncertainty is 1 minus the mean top-1/top-2 probability gap. Training uses 72B difficulty labels; inference needs no such label and sends ordinary CoT plus a box/2 points to SAM2.

**Models and foundations.** Qwen2.5-VL-3B/7B plus SAM2-Large; Qwen2.5-VL-72B supplies difficulty/reference chains.

**Training and supervision.** 9000 RefCOCOg examples; GRPO G8/lr 1e-6/KL .001 on 8 × A100, β=.002. Human CoT training is absent, while 72B difficulty supervision and reference-chain generation add annotation/compute costs.

**Complete budget.** Test reasoning tokens fall 90.58 → 47.66, excluding complete responses, visual encoders/SAM and wall-clock time. SAT/RST use model parameter P and square-root token count: SAT=100×gIoU/[P×sqrt(Tnum+1)] and RST=10×RScore/[P×sqrt(Tnum+1)], with gIoU represented as a proportion. These composite definitions differ from measured latency and full-system parameter costs.

**Controlled results.** Test gIoU rises 58.20 → 60.17 and cIoU 52.37 → 55.77, while RScore declines 7.67 → 6.92. URSS .95 → 1.29 includes efficiency weighting, with explanation-score loss retained. Uncertainty-only val gIoU slightly declines 59.65 → 59.54; the full combination reaches 63.81.

**Protocol and denominators.** ReasonSeg-Diff val difficulty counts 51/102/45 total 198, while the text states 199, a discrepancy of 1. Keep split-specific effective sample counts. Separate retrained 3B Seg-Zero and official 7B weights. Explanation judges may prefer reference short/long chains, leaving causal faithfulness open.

**Output interface.** Difficulty/uncertainty → training soft-budget reward → ordinary single-pass CoT/geometric SAM2 prompts.

**Comparative setting.** Distinguish DA-CoT test-time attention-entropy gates and WISE short/long self-similarity; compare added annotations, full tokens and actual inference costs.

**Conditions and limitations.** The soft factor has no explicit floor and becomes negative in the formula when excess length exceeds 500 tokens; occurrence in the experiments is unspecified. URSS weight .7 and the definitions of P/length can alter rankings, making the composite setting-dependent.

**Tasks and benchmarks.** ReasonSeg-Diff: 199 val/769 test, regraded from original ReasonSeg; short/long reference-chain scoring; RefCOCO/+/g.

**Relevant sections.** 2505.23727v1: Section 3, Equations 1–5; Section 4 metrics; Section 5, Tables 1–7; embedded Appendix A baseline reproduction; MathML definitions of the metrics and soft penalty.

## SAM-R1: SAM-R1: Leveraging SAM for Reward Feedback in Multimodal Segmentation via Reinforcement Learning

2025-05-28 · first submission · arXiv 2025 · Read version: 2505.22596v1

[Paper](https://arxiv.org/abs/2505.22596) · [PDF](https://arxiv.org/pdf/2505.22596v1) · [Body](https://arxiv.org/html/2505.22596v1) · [Venue](https://arxiv.org/abs/2505.22596)

**Task and protocol:** The read SAM-R1 v1 is dated 2025-05-28; later v2 is 2026-03-16, while these experiments follow v1. Its pixel-accuracy reward gives 4 for IoU>0.80, 3 for 0.70<IoU≤0.80, 2 for 0.50<IoU≤0.70 and 0 otherwise, plus reasoning/segmentation format terms. Interpret 3K RefCOCOg supervision, GT-mask tool rewards, group8 and KL ablations separately. Distinguish this paper reproduced Seg-Zero* from original-paper rows and preserve fixed piecewise thresholds by version.

**Implementation scope:** The read v1 was submitted on 2025-05-28; arXiv separately lists the v2 update on 2026-03-16. Methods and experimental records in this entry refer to v1. Select values by version label for cross-version comparisons, and report initial-submission, read-version and later-update dates separately.

**Authors.** Jiaqi Huang; Zunnan Xu; Jun Zhou; Ting Liu; Yicheng Xiao; Mingwen Ou; Bowen Ji; Xiu Li; Kehong Yuan

**Dates.** First submission: 2025-05-28 · Body updated: 2026-03-16

**Contribution.** Feeds GT quality of SAM masks into GRPO and uses asymmetric clipping with a token-aggregated optimization objective.

**Mechanism.** Qwen generates boxes, reference points and text markers for SAM2. Mask IoU > .8/.7/.5 yields rewards 4/3/2, otherwise 0, plus format reward. KL is retained; upper clip is 0.3 and loss is normalized by all tokens in the group. Format rewards/token normalization have distinct roles from tokenwise semantic rewards.

**Models and foundations.** Qwen2.5-VL-7B plus SAM2-Large.

**Training and supervision.** Random 3k RefCOCOg examples, 8 × A100, group 8, lr 1e-6 and 840² inputs. GT masks provide scoring/task supervision without explicit CoT labels.

**Complete budget.** Every RL candidate invokes SAM2 and compares its mask with GT, changing the feedback budget from Seg-Zero. GPU/sample counts are given, with complete wall-clock time and matched-tool-volume controls unspecified.

**Controlled results.** ReasonSeg test is 60.2/54.3 g/c. Table 5 GRPO 57.8/51.2 → token normalization 58.0/51.7 → upper clipping 59.1/52.8 → full 60.2/54.3. Fixed IoU threshold .8 gives 58.6/50.8 versus tiered 60.2/54.3.

**Protocol and denominators.** Seg-Zero* is this paper's reproduction from supplied weights at 58.3/53.4, separate from the original Seg-Zero table. RefCOCOg remains in-domain. LISA-Grounding evaluates boxes/localization, a different endpoint from pixel segmentation.

**Output interface.** Box/points → SAM2 → GT-mask quality feedback.

**Comparative setting.** Compare supervision/cost with StAR extended tiered rewards, IBIS visible-mask clicks, Seg-Zero geometry proxies and RISE semantic proxies.

**Conditions and limitations.** Removing KL collapses this recipe after approximately 100 steps, with transfer of that requirement to other GRPO settings unestablished. Forced negative points may gather at image edges or targets; formal validity leaves utility open. Tiered rewards use fixed piecewise thresholds throughout training.

**Tasks and benchmarks.** ReasonSeg val/test zero-shot, RefCOCO/+/g and LISA-Grounding REC.

**Relevant sections.** 2505.22596v1: Section 3, Equations 1–5; Section 4, Tables 1–5; Section 4.6 failure ablations.

## Omni-R1: Omni-R1: Reinforcement Learning for Omnimodal Reasoning via Two-System Collaboration

2025-05-26 · first submission · arXiv 2025 · Read version: 2505.20256v1

[Paper](https://arxiv.org/abs/2505.20256) · [PDF](https://arxiv.org/pdf/2505.20256v1) · [Code](https://github.com/aim-uofa/Omni-R1) · [Body](https://arxiv.org/html/2505.20256v1) · [Venue](https://arxiv.org/abs/2505.20256)

**Task and protocol:** Omni-R1 trains for one epoch on 1,600 RefAVS samples and 2,600 ReVOS/MeViS videos, adding 2,000 RefCOCOg images for detail understanding, with group8, KL0.04 and lr1e-6. Separate audio first-frame detection rewards from VOS SAM-mask rewards; MeViS is a training source. Report global keyframe/description generation, detail-system model combinations, training clips versus full-video test propagation, repeated-ID penalties and temporal-coverage definitions under their respective conditions.

**Authors.** Hao Zhong; Muzhi Zhu; Zongze Du; Zheng Huang; Canyu Zhao; Mingyu Liu; Wen Wang; Hao Chen; Chunhua Shen

**Dates.** First submission: 2025-05-26 · Body updated: 2025-05-26

**Contribution.** A low-resolution global model selects clips and rewrites local instructions; a high-resolution system localizes targets and propagates SAM2 masks, while end-task rewards train the global policy.

**Mechanism.** System 1 outputs keyframes/local captions; System 2 generates boxes and propagates masks. Rewards cover GT-visible keyframe area/count/distribution, box matching and cross-frame GT-mask IoU. Only S1 receives RL; S2 is a frozen copy during training and can be replaced by Sa2VA at test time.

**Models and foundations.** Qwen2.5-Omni-7B, SAM2-hiera-large and optional Sa2VA-1B/4B.

**Training and supervision.** 1 epoch on 1600 RefAVS and 2600 ReVOS+MeViS videos, plus 2k RefCOCOg examples for localization. GRPO group 8/KL .04/AdamW 1e-6. AVS training uses first-frame plus full-audio detection without SAM segmentation reward, a separate recipe from VOS.

**Complete budget.** S1 uses 128 × 28 × 28 pixels per frame and S2 900 × 28 × 28. Training samples 8–24 frames; testing selects evidence from at most 24 before SAM2 whole-video propagation. SAM forwards can be reused within a group, while complete tokens/GPUh/latency are incompletely itemized.

**Controlled results.** ReVOS full-system 7B improves 36.6 → 47.6 J&F. Combining 7B with Sa2VA-4B, 11B total, gives 58.9. Appendix same-4-keyframe rewards: R_K 35.2, K+A 36.3, K+G 39.9 and K+A+G 38.4, showing a loss when adding the box reward in that setting.

**Protocol and denominators.** MeViS participates in training. The 7B and collaborative 8B/11B systems use different perception budgets. Global consistency compares against GT accuracy; GT-free temporal continuity is a separate measurement.

**Output interface.** Low-resolution global keyframes/recaptioning → high-resolution local boxes → SAM2 propagation.

**Comparative setting.** Compare Veason key timestamps/boxes and VideoSEG-O3 active evidence acquisition, separating audiovisual from video-only inputs and local rewriting from pixel correction.

**Conditions and limitations.** Sampled-clip training rewards and full-video test propagation have different budgets. Appendix diversity chiefly penalizes repeated IDs, leaving the body's continuous-time coverage claim a separate condition. Whole-video access is offline, and the full reward combination has configuration-dependent returns.

**Tasks and benchmarks.** Ref-AVSBench seen/unseen, ReVOS, MeViS, OmniBench, VideoMME and MVBench.

**Relevant sections.** 2505.20256v1: Section 3; Section 4, Tables 1–3; embedded Appendices B/C, Table 4, and E/F.

## RS-Survey: Reasoning Segmentation for Images and Videos: A Survey

2025-05-24 · first submission · arXiv 2025 · Read version: 2505.18816v1

[Paper](https://arxiv.org/abs/2505.18816) · [PDF](https://arxiv.org/pdf/2505.18816v1) · [Body](https://arxiv.org/html/2505.18816v1) · [Venue](https://arxiv.org/abs/2505.18816v1)

**Task and protocol:** RS-Survey is navigation literature covering 26 methods and 29 datasets/benchmarks, organized by tasks, interfaces, training paradigms and metrics. Its gIoU formula equally averages sample mask IoUs; cIoU pools pixel intersections/unions. Separate normalized-resize metrics and video J/F. Target-size strata on matched samples explain aggregation differences. Method categories and pros/cons are secondary summaries; compare performance, training permissions and online frame access through the corresponding original versions.

**Authors.** Yiqing Shen; Chenjia Li; Fei Xiong; Jeong-O Jeong; Tianpeng Wang; Michael Latman; Mathias Unberath

**Dates.** First submission: 2025-05-24 · Body updated: 2025-05-24

**Contribution.** Organizes early reasoning segmentation by image/video tasks, interfaces, supervision, temporal conditions and evaluation, distinguishing pixel quality from reasoning correctness.

**Mechanism.** Table 1 classifies semantic/instance outputs, refusal, multiple turns, fine-tuning needs, CoT, decoupling, online/offline access, external models and special tokens. Sections 2/3 review image/video methods, metrics and data; Section 5 discusses supervision and reasoning-evaluation gaps.

**Models and foundations.** Survey providing background classification, with no new foundation model or executable segmentation system.

**Training and supervision.** No new model training. It reviews SFT/RL/fine-tuning-free recipes; taxonomy checkmarks summarize the literature, with independent validation of each implementation outside their scope.

**Complete budget.** Covers early work through spring 2025, with 2026 RL/parallel-mask developments outside that time range. It supplies no unified, budget-controlled reproduction experiment.

**Controlled results.** Summarizes 17 image and 9 video methods across 29 datasets, distinct from 26 new controlled experiments. Table 3 lists ReasonSeg 1238/799 while Section 2.4 states 1218/779. Use primary dataset sources for counts because these survey statements conflict.

**Protocol and denominators.** gIoU averages imagewise IoU; cIoU accumulates intersections/unions. Separate video J/F from semantic/text metrics. Early online taxonomy labels in Table 1 use broader conditions than ORVOSB future-free dynamic targets; compare original model access protocols.

**Output interface.** Background taxonomy: implicit query → target intent → spatial/pixel outputs and video propagation.

**Comparative setting.** Use as a taxonomy/discovery entry point, returning to the corresponding primary papers for numerical conclusions and experimental evidence.

**Conditions and limitations.** Controlled costs and unified reproduction are absent, and human-review standards for generated data vary. Separate survey recommendations from original experiments. Pixel IoU, CoT readability and reasoning correctness define different endpoints.

**Tasks and benchmarks.** Reviews 19 image and 10 video datasets, including ReasonSeg, ReVOS, ReasonVOS, MeViS and JiT.

**Relevant sections.** Section 1/Table 1; Sections 2.2–2.4, Tables 2–3; Sections 3.2–3.4, Table 4; Section 5 discussion; 2505.18816v1.

## PRS-Med: PRS-Med: Position Reasoning Segmentation in Medical Imaging

2025-05-17 · first submission · arXiv 2025 · Read version: 2505.11872v4

[Paper](https://arxiv.org/abs/2505.11872) · [PDF](https://arxiv.org/pdf/2505.11872v4) · [Body](https://arxiv.org/html/2505.11872v4) · [Venue](https://arxiv.org/abs/2505.11872)

**Task and protocol:** PRS-Med PosMed contains 38,731 images and 116,000 filtered QA pairs, using 55 template groups reviewed by three doctors. Position labels map GT-mask bounding-box centers to four AAZ quadrants. Evaluate position-answer accuracy, mask overlap and same-question joint consistency separately, distinguishing shared training gradients from inference-time visual feedback. Read v4 dates to 2026-03-31 and first submission to 2025-05-17. Retain source splits, held-out endoscopy sets and image/patient/QA deduplication permissions.

**Authors.** Quoc-Huy Trinh; Minh-Van Nguyen; Jun Zeng; Debesh Jha; Ulas Bagci

**Dates.** First submission: 2025-05-17 · Body updated: 2026-03-31

**Contribution.** Converts GT-mask geometry to spatial QA and jointly trains location explanations with a lightweight medical mask decoder.

**Mechanism.** Mask-occupied quadrants/center distance generate location text, polished by GPT and filtered by medical experts. All LLaVA-Med token states cross-attend to TinySAM pixel features; residual/transposed-convolution layers produce masks under joint text/pixel losses.

**Models and foundations.** LLaVA-Med-7B LoRA r16/α16, fully unfrozen TinySAM encoder and a new prompt mask decoder.

**Training and supervision.** PosMed contains 38731 images, with approximately 310086 initial QA examples filtered to 116000. Sources across 6 modalities retain original splits; added endoscopy CVC300/ETIS/ColonDB data are excluded from training. Uses 2 × H100 80GB, 20 epochs, per-GPU batch 8/lr 1e-4 and segmentation/text loss weights 1/.5.

**Complete budget.** The 31.49M TinySAM parameter count excludes the 7B MLLM. Complete end-to-end latency is unreported. GT-derived quadrant/center supervision evaluates spatial localization, distinct from open pathological diagnosis.

**Controlled results.** Modality Dice scores are .817/.803/.968/.973/.843/.901. Lung-CT location accuracy 76.67 is below Huatuo 88.17 despite higher ROUGE. Fully trained TinySAM mean Dice .884 is slightly below fully trained SAM-Med .891; no pretraining gives .674.

**Protocol and denominators.** Joint losses share the MLLM, while each head has its own gradient. This alone leaves runtime mask-to-MLLM feedback unestablished. SPIRE reimplementations of same-named baselines use separate experimental conditions from this version's Table 1.

**Output interface.** GT-mask-derived spatial QA → MLLM-hidden/pixel fusion → mask plus location text.

**Comparative setting.** Provides a baseline for SPIRE multigranularity/feedback and MediRound entity references. Separate geometric location QA, intent localization and pathological inference.

**Conditions and limitations.** Strong location/mask metrics individually leave same-example text–mask consistency open, alongside retained general reasoning. Deduplicate source images/cases and QA separately. Expert filtering has a different scope from clinical deployment outcomes.

**Tasks and benchmarks.** PosMed across 6 modalities; report mDice/mIoU, ROUGE and location accuracy separately. Anatomy accounts for 84.3% and tumors 15.7%.

**Relevant sections.** 2505.11872v4: Sections 3–6, Equations 1–7 and Tables 1–5.

## MediSee: MediSee: Reasoning-based Pixel-level Perception in Medical Images

2025-04-15 · first submission · arXiv 2025 · Read version: 2504.11008v2

[Paper](https://arxiv.org/abs/2504.11008) · [PDF](https://arxiv.org/pdf/2504.11008v2) · [Code](https://github.com/Edisonhimself/MediSee) · [Body](https://arxiv.org/html/2504.11008v2) · [Venue](https://arxiv.org/abs/2504.11008)

**Task and protocol:** MediSee MLMR-SD derives approximately 200K QA pairs from 12,652 image-mask pairs; train/val/test has 10,129/1,257/1,266 images. Separate image splitting from patient independence. GPT-4 receives caption, label, box and modality text with label priority. Record teacher-visible information separately from expert image-review permissions. Compare further in-task fine-tuning after the 7:3 training mix, separate box/mask routers, MedSAM prompting and per-loss instance normalization under their respective configurations.

**Implementation scope:** The selected model fuses candidate representations through separate segmentation/box routers, using the predicted box and segmentation embedding to prompt MedSAM. Training-entry defaults weight language CE/BCE/Dice/box as 1/2/0.5/2. Mask and box losses are normalized by their respective instance counts before adding language loss. Retain the paper subsequent alignment tuning as a separate configuration.

**Authors.** Qinyue Tong; Ziqian Lu; Jun Liu; Yangming Zheng; Zheming Lu

**Dates.** First submission: 2025-04-15 · Body updated: 2025-04-23

**Contribution.** Uses separate segmentation/detection routers to softly fuse two candidate tokens, jointly producing explanations, boxes and medical masks.

**Mechanism.** Adds 2 candidate hidden states. Two MLP routers separately weight them into segmentation/detection representations. A detection decoder predicts boxes, which join segmentation embeddings to prompt MedSAM. Training combines CE, pixel BCE/Dice and box L1/GIoU; later fine-tuning aligns semantic-similarity maps from simple names/reasoning queries with JS/MSE.

**Models and foundations.** LLaVA-Med-v1.5-Mistral-7B LoRA r8 plus MedSAM; both visual encoders are frozen while decoder/routers/detection heads train.

**Training and supervision.** SA-Med2D semantics and MLMR-SD mix 7:3, followed by additional MLMR-SD fine-tuning. 4 × A6000 for approximately 2.5 days, per-GPU batch 15/lr 3e-4. MLMR-SD contains 12652 image-mask examples/about 200k QA, split 10129 train/1257 val/1266 test, across 109 entities.

**Complete budget.** Two candidates are hidden representations inside one model. Text remains autoregressive alongside new mask/box heads; complete FPS/wall-clock costs are unreported. Separate explanation toggles, box sources and fine-tuned/non-fine-tuned rows.

**Controlled results.** Val: 1 hard candidate gives gIoU/cIoU 45.4/55.1 → 2 soft candidates at 1024 give 46.6/56.4; 3 soft candidates decline to 35.7/46.1. Additional fine-tuning gives 49.2/60.3. Ordinary referring is 50.4/70.8; GT-box MedSAM 67.1/81.0 uses privileged input.

**Protocol and denominators.** Training-image deduplication and case-level separation are different controls. GPT4 annotation primarily sees captions/labels/box text and prioritizes labels, a different input condition from expert image reading. Further MLMR-SD fine-tuning continues exposure already present in the main mixture.

**Output interface.** Multiple candidates → independent segmentation/detection routers → boxes plus MedSAM masks plus text.

**Comparative setting.** Compare SIRA fixed QUERY semantic anchors, AnchorSeg multiple queries and MediRound historical entities by token role as well as capacity.

**Conditions and limitations.** Large task-specific datasets accompany strong results, unlike zero-shot combination baselines' budgets. The 3-candidate decline demonstrates nonmonotonic token returns. Joint explanations/boxes/masks leave their causal consistency open.

**Tasks and benchmarks.** MLMR-SD attribute/location and short/long queries; SA-Med2D ordinary referring. Separate box IoU/accuracy and mask g/c/Dice.

**Relevant sections.** 2504.11008v2: Sections 3–5, Equations 1–5 and Tables 1–6.

## GLUS: GLUS: Global-Local Reasoning Unified into A Single Large Language Model for Video Segmentation

2025-04-10 · first submission · arXiv 2025 · Read version: 2504.07962v1

[Paper](https://arxiv.org/abs/2504.07962) · [PDF](https://arxiv.org/pdf/2504.07962v1) · [Code](https://github.com/GLUS-video/GLUS) · [Body](https://arxiv.org/pdf/2504.07962v1) · [Venue](https://arxiv.org/abs/2504.07962v1)

**Task and protocol:** GLUS treats RefVOS as offline: sparse context frames cover the complete video while continuous query frames support framewise prediction. Context frames stay fixed throughout inference and query windows use stride1. Jointly optimize the memory bank and MLLM, separating chronological memory updates from complete-video context access. Match visible-frame permissions, memory length and additional keyframe-selection/propagation budgets when comparing streaming methods.

**Authors.** Lang Lin; Xueyang Yu; Ziqi Pang; Yu-Xiong Wang

**Dates.** First submission: 2025-04-10 · Body updated: 2025-04-10

**Contribution.** Combines sparse global-context frames with locally consecutive query frames and jointly optimizes SAM2 memory with an MLLM for video-target persistence.

**Mechanism.** Context frames precede query frames; framewise SEG and SAM2 memory attention decode masks. Contrastive learning pairs expressions for the same target. An optional selector learns keyframes from training-mask-IoU pseudo labels, followed by bidirectional propagation.

**Models and foundations.** LISA-7B-v1 with SAM2 decoder/memory; optional Chat-UniVi-7B selector.

**Training and supervision.** Standard SFT uses MeViS/Ref-YouTube-VOS; additional SFT includes ReVOS/LV-VIS/DAVIS17 and omits OC/KFS under compute constraints. LoRA rank 8, with separate selector training.

**Complete budget.** 4 × 40GB A100 for approximately 25 h/3000 steps. Uses 4 context + 4 query frames, input 224 and 64 visual tokens/frame. Memory stores every 3 frames, up to 7 masks.

**Controlled results.** MeViS valid J&F: global-only 47.2, local-only 46.2; GLU 47.4 → memory 49.5 → contrast 50.3 → selector 50.3. Main-table standard/additional-SFT MeViS scores are 50.3/51.3.

**Protocol and denominators.** Memory is framewise, while context spans the whole video and optional keyframes propagate bidirectionally, defining offline access. Separate MeViS valid/valid_u. Additional SFT includes ReVOS training.

**Output interface.** Global context plus local-query SEG → SAM2 memory.

**Comparative setting.** Separate standard/additional SFT, memory, OC and keyframe selection to distinguish data increments from architectural gains.

**Conditions and limitations.** Sparse context can miss short actions. Overfitting appears after 3000 steps, approximately 11.6 epochs. OC activates only for MeViS same-target positive-expression pairs; component effects depend on the dataset.

**Tasks and benchmarks.** MeViS, Ref-YouTube-VOS, ReVOS and ReasonVOS; additional SFT includes LV-VIS/DAVIS17.

**Relevant sections.** v1 Sections 4.1–4.4; Sections 5.1–5.4, Tables 2–7; Appendix B, Tables A–B.

## JiT: Online Reasoning Video Segmentation with Just-in-Time Digital Twins

2025-03-27 · first submission · arXiv 2025 · Read version: 2503.21056v1

[Paper](https://arxiv.org/abs/2503.21056) · [PDF](https://arxiv.org/pdf/2503.21056v1) · [Body](https://arxiv.org/html/2503.21056v1) · [Venue](https://arxiv.org/abs/2503.21056v1)

**Task and protocol:** The JiT benchmark uses DAVIS and SA-V test videos: 200 videos contain 895 implicit queries organized by semantic/spatial/temporal reasoning and difficulty levels1–3. Planning and base reasoning use gpt-4o-mini; code generation uses gpt-4o. Defaults are a6-frame window, tracking mixture0.5 and temporal smoothing0.8, on8 RTX4090-24GB GPUs. Report API versions, model selection, digital-twin maintenance, tools and code-generation costs separately; distinguish video counts, query counts and reused sources.

**Authors.** Yiqing Shen; Bohan Liu; Chenjia Li; Lalithkumar Seenivasan; Mathias Unberath

**Dates.** First submission: 2025-03-27 · Body updated: 2025-03-27

**Contribution.** Selects visual experts and generates an operation graph without LLM fine-tuning, applying semantic/spatiotemporal constraints over framewise digital twins.

**Mechanism.** A planner outputs expert-selection JSON and a DAG. Perception nodes build object masks/classes/depth relations; state nodes maintain a sliding-window scene graph. A base LLM reasons semantically, while a coder generates spatial/temporal operations. Topological execution retrieves existing SAM2 masks satisfying constraints; α smoothing incorporates previous-frame outputs.

**Models and foundations.** gpt-4o-mini planner/base reasoner plus gpt-4o coder; SAM2, DepthAnything2, OWLv2 and DINOv2.

**Training and supervision.** LLMs receive no fine-tuning. Query-specific planning/program generation occurs at inference. Visual experts retain pretrained supervision.

**Complete budget.** 8 × RTX4090 experimental configuration. Defaults: window w=6, tracking weight 0.5 and mask-smoothing α=0.8, adjustable per query. Complete API tokens, expert-call frequency and wall-clock costs are unreported. Tool-selection ablations change representations and computation together.

**Controlled results.** Table 2 JiTBench temporal L3 J/F is 0.690/0.737 versus 0.615/0.705 without temporal integration. Table 6 semantic L3: mini/mini 0.801, mini/4o 0.810 and 4o/4o 0.822. Table 5 ReasonSeg short/long gIoU is 64.2/69.5.

**Protocol and denominators.** The design incrementally maintains the current frame and historical window, unlike FastReasonSeg whole-video prebuilding. JiTBench query-specific temporal GT semantics determine equivalence to ORVOS dynamic-target evaluation; online architecture alone leaves that equivalence open. Smoothing can delay event-driven switches.

**Output interface.** Query-selected experts/DAG → framewise scene graph plus window → semantic/program reasoning → mask retrieval.

**Comparative setting.** Distinguish FastReasonSeg teacher distillation/precomputation and ORVOS token reservoirs/dynamic GT definitions using explicit access/target protocols.

**Conditions and limitations.** Missing masks or wrong depth/semantics limit downstream logic. Stronger coders and extra tools are active comparison factors. Readable plans/executable programs require separate real-world correctness evidence; complete error/program-failure rates and matched budgets are unreported.

**Tasks and benchmarks.** Custom JiTBench: 200 videos/895 human-written implicit queries, semantic/spatial/temporal tasks × 3 difficulty levels; ReVOS; ReasonSeg short/long queries.

**Relevant sections.** Sections 3.1–3.4, Equations 1–3; Section 4, Tables 2–6; 2503.21056v1.

## MLLM-For3D: MLLM-For3D: Adapting Multimodal Large Language Model for 3D Reasoning Segmentation

2025-03-23 · first submission · arXiv 2025 · Read version: 2503.18135v2

[Paper](https://arxiv.org/abs/2503.18135) · [PDF](https://arxiv.org/pdf/2503.18135v2) · [Code](https://github.com/tmllab/2025_NeurIPS_MLLM-For3D) · [Body](https://arxiv.org/html/2503.18135v2) · [Venue](https://arxiv.org/abs/2503.18135)

**Task and protocol:** Read MLLM-For3D v2 dates to2025-11-08, first submitted2025-03-23. Inputs include posed RGB views, a point cloud and an implicit query. Frozen2D MLLM/SAM components produce masks and SEG semantics; train the3D network and projection layers. Visible point–pixel correspondences vote positive inside masks and negative outside, with confidence/semantic-attention fusion. Separate cosine spatial consistency over positive target point–view pairs from BCE semantic alignment. Compare3D transfer under matched view coverage, occlusion, pseudo-label quality and2D-pretraining access.

**Authors.** Jiaxin Huang; Runnan Chen; Ziwen Li; Zhengqing Gao; Xiao He; Yandong Guo; Mingming Gong; Tongliang Liu

**Dates.** First submission: 2025-03-23 · Body updated: 2025-11-08

**Contribution.** Transfers multiview pseudo masks and SEG features from frozen 2D reasoning segmentation into a trainable 3D point-cloud network.

**Mechanism.** Randomly samples 4 posed RGB views for LISA/SAM masks and SEG features, weighting by mask confidence, area and token-semantic similarity. Projected point–pixel correspondences support BCE between 3D points/pseudo-mask logits and cosine alignment of 3D/2D features. Inference still receives multiple views, the point cloud and query.

**Models and foundations.** Frozen LISA-7B/13B or single-frame VideoLISA; trainable MinkowskiNet14 and projection layers.

**Training and supervision.** Separate pseudo-label settings without task-specific manual 3D masks from versions adding 3D GT. SGD momentum 0.9, 40 epochs, 4 × A100 40GB; ScanNet lr 0.1/Instruct3D 0.01.

**Complete budget.** ScanNet/MP3D takes approximately 20 h and Instruct3D 30–40 h. Increasing 4 to 8 views doubles 2D inference work with variable accuracy. Across 5 random 4-view groups, Instruct3D mIoU is 23.90 ± 0.52.

**Controlled results.** Instruct3D label-free LISA-7B Acc@.25/.5/mIoU is 39.10/29.70/23.90; 8 views give 39.08/29.10/23.50. Adding 3D labels yields 45.50/38.70/31.90, a separate supervised setting.

**Protocol and denominators.** Distinguish 3D+2D inputs, 3D labels and zero-shot markers in each table. Intent3D Table 2 labels 50.89/41.56 as Acc, while prose compares IntentNet AP 41.90/25.36; that metric mismatch prevents the stated AP-gain interpretation.

**Output interface.** Multiview SEG/pseudo masks → point–pixel projection → 3D-network masks.

**Comparative setting.** Compare Reasoning3D fixed-mesh projection without training, Reason3D direct hierarchical point-cloud decoding and R2S two-round instance priors.

**Conditions and limitations.** V2 retains token-attention weighting. The unified-query-vector construction and attention details are incompletely specified. Label-free refers to task-specific 3D labels, while the 2D foundation is supervised. Table 3 values and prose gains differ; retain the table rows.

**Tasks and benchmarks.** Reason3D ScanNet/Matterport3D; filtered Instruct3D train 1034/val 321 QA; Intent3D and VG-w/o-ON.

**Relevant sections.** 2503.18135v2: Sections 3–4, Tables 1–4; embedded Appendix A, Table 5, and B.

## HiMTok: HiMTok: Learning Hierarchical Mask Tokens for Image Segmentation with Large Multimodal Model

2025-03-17 · first submission · ICCV 2025 · Read version: 2503.13026v2

[Paper](https://arxiv.org/abs/2503.13026) · [PDF](https://arxiv.org/pdf/2503.13026v2) · [Code](https://github.com/yayafengzi/LMM-HiMTok) · [Body](https://arxiv.org/html/2503.13026v2) · [Venue](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_HiMTok_Learning_Hierarchical_Mask_Tokens_for_Image_Segmentation_with_Large_ICCV_2025_paper.html)

**Task and protocol:** HiMTok quantizes masks into hierarchical tokens. Causal latent attention and multi-level BCE/Dice supervision support coarse-to-fine representations; train the complete level together with other levels sampled through an inverse power law. Its length ablation fine-tunes mixed-length sequences before RefCOCO val evaluation:16 tokens give82.8% cIoU;32 tokens add2.5 percentage points. Under that setting report token generation, mask decoding, contour detail and REC accuracy at thresholds0.5/0.7/0.9; count mask-perception multiple-choice accuracy separately.

**Implementation scope:** The mask-to-token example resizes a grayscale mask to 256×256, normalizes it and calls encode_mask to emit a token string with start/end markers. The mask-perception evaluation entry scores answer accuracy with choice_acc and max_new_tokens=100. Report answer-token budgets, segmentation mask tokens and pixel IoU separately.

**Authors.** Tao Wang; Changxu Cheng; Lingfeng Wang; Senda Chen; Wuyue Zhao

**Dates.** First submission: 2025-03-17 · Body updated: 2025-07-16 · Formal publication year: 2025

**Contribution.** Learns a hierarchical mask tokenizer with at most 32 discrete tokens, supporting coarse-to-fine prediction and mask decoding without the original image.

**Mechanism.** TiTok-style mask tokenizer plus VQ/detokenizer, causal latents and multilevel blurred-mask supervision. Extends the LMM vocabulary and uses three-stage alignment with box↔mask learning.

**Models and foundations.** InternVL2.5-8B and TiTok-L-32. Default decoding uses a lightweight mask detokenizer without SAM.

**Training and supervision.** Stage 1 learns 32-token/1024-codebook representations of 256 × 256 masks. Stage 2 uses 7.1M examples with image resolution 448; stage 3 uses 5.0M high-resolution examples. The segmentation fraction falls from 0.41 to 0.24.

**Complete budget.** Default mask length is preset at 32 tokens. The 16-token ablation reaches 82.8 cIoU and 32 tokens adds 2.5 points, measuring accuracy at different representation lengths rather than complete runtime.

**Controlled results.** ReasonSeg test is 60.8 gIoU/66.2 cIoU. RefCOCO val 81.1 → task-fine-tuned 85.0. MME posters: original backbone 169, model 164 and task-fine-tuned model 57.

**Protocol and denominators.** Includes LISA++ reasoning-related training data. Appendix C SAM refinement is optional and stays separate from default SFM-free results.

**Output interface.** Discrete hierarchical tokens → lightweight detokenizer.

**Comparative setting.** Within the same model, compare token length and HML components; cross-model results also change backbones, data and resolution.

**Conditions and limitations.** SAM-free decoding still has a decoder; optional SAM postprocessing adds training/costs. Length is fixed, tiny regions remain difficult and task-specific segmentation fine-tuning shows substantial general-capability regression.

**Tasks and benchmarks.** RefCOCO/+/g, gRefCOCO, ReasonSeg, LISA++, semantic/instance/part datasets and MME.

**Relevant sections.** Sections 3.1–3.3; Sections 4.1–4.8, Tables 2/4/7–8; Appendices A/C/G.

## SegAgent: SegAgent: Exploring Pixel Understanding Capabilities in MLLMs by Imitating Human Annotator Trajectories

2025-03-11 · first submission · CVPR 2025 · Read version: 2503.08625v1

[Paper](https://arxiv.org/abs/2503.08625) · [PDF](https://arxiv.org/pdf/2503.08625v1) · [Code](https://github.com/aim-uofa/SegAgent) · [Body](https://arxiv.org/html/2503.08625v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2025/html/Zhu_SegAgent_Exploring_Pixel_Understanding_Capabilities_in_MLLMs_by_Imitating_Human_CVPR_2025_paper.html)

**Task and protocol:** The read SegAgent version dates to2025-03-11. At inference, its PRM predicts current-mask mIoU to rank candidate tool actions and select stopping/best masks; separate trajectory-training rewards from predicted deployment rewards. RES defaults to T=7,K=1 and HRES to T=11,K=3. Each candidate calls the interactive segmentation tool, so compare cIoU against complete candidate-call budgets. Separate default initial-box input for SAM from point-only SimpleClick. This paper and2026 Seg-Agent retain distinct IDs.

**Proceedings and version:** The CVPR 2025 page lists SegAgent on pages 3686–3696 with 8 ordered authors matching the read version. Date precision is the year 2025; the exact publication month and day remain empty.

**Implementation scope:** The selected evaluator exposes a GT-box switch. With that switch disabled, its initial step passes a GT-initialized mask to the overlay response wrapper; an invalid initial action with no previous mask returns that initialized mask. Later accumulated clicks and predicted masks are separate states. Fix GT-prompt settings, action validity and feedback-state provenance when citing results from this entry.

**Authors.** Muzhi Zhu; Yuzhuo Tian; Hao Chen; Chunluan Zhou; Qingpei Guo; Yang Liu; Ming Yang; Chunhua Shen

**Dates.** First submission: 2025-03-11 · Body updated: 2025-03-11 · Formal publication year: 2025

**Contribution.** Simulates human annotation clicks from GT errors, learns a multi-turn policy that inspects masks and uses a PRM to select candidate actions.

**Mechanism.** The LLM receives an image/mask overlay without action history; the segmenter retains cumulative clicks/previous masks. SFT uses simulated positive/negative-point trajectories. StaR+ keeps sampled actions by GT gain or corrects them with a simulator, then repeats SFT. The PRM predicts current IoU. At test time, each step samples K actions, executes tools and selects high-scoring masks with the PRM, with stopping available.

**Models and foundations.** SegAgent-LLaVA-7B ConvNeXt-L variant or Qwen-VL-Chat-7B; SAM ViT-L/SimpleClick ViT-L.

**Training and supervision.** 2 epochs with frozen vision encoder and full LLM/adapter training on 8 × 80GB GPUs. LLaVA: 512²/batch 16; Qwen: 448²/batch 128; lr 1e-5. RES/HRES trajectories come from GT-error simulation. StaR+ is iterative supervised improvement, a different update from GRPO.

**Complete budget.** RES uses T=7/K=1; HRES T=11/K=3. HRES requires multiple tool/PRM forwards per step, so 11 steps can exceed 11 calls. Unified latency and matched-total-candidate controls are incompletely reported.

**Controlled results.** RefCOCOg test Qwen+SClick reaches 75.20 cIoU and LLaVA+SAM 74.90 under different tools/policies. Appendix Table 2, steps 1/3/5/7 without PRM: 71.53/73.67/73.88/68.22; with PRM: 71.53/72.98/75.21/75.43. Step count alone has nonmonotonic returns.

**Protocol and denominators.** Main RES and complex-boundary HRES differ from implicit ReasonSeg. SAM accepts an additional box, while SimpleClick accepts only points. PRM supplies predicted IoU without GT feedback at inference; calibration, premature stopping and call budgets are separate endpoints.

**Output interface.** Mask overlay → positive/negative click, optionally initial SAM box → tool; PRM candidate selection/stopping.

**Comparative setting.** Provides a process baseline for MedSAM-Agent/IBIS. Separate simulated trajectories, policy optimization, predicted stopping and real clinical feedback.

**Conditions and limitations.** First-step identity errors and later background clicks can accumulate. PRM reduces degradation in the reported setting, with mask correctness requiring its own evidence. BFS/MCTS are discussion possibilities, outside the actual experiments. This is distinct from the hyphenated 2026 Seg-Agent paper.

**Tasks and benchmarks.** RefCOCO/+/g; HRES uses high-quality complex boundaries from DIS5K/ThinObject5K; mask refinement/annotation filtering.

**Relevant sections.** 2503.08625v1: Sections 3–5, Table 1; embedded Appendix A, Table 2, and C architecture/settings.

## Seg-Zero: Seg-Zero: Reasoning-Chain Guided Segmentation via Cognitive Reinforcement

2025-03-09 · first submission · arXiv 2025 · Read version: 2503.06520v3

[Paper](https://arxiv.org/abs/2503.06520) · [PDF](https://arxiv.org/pdf/2503.06520v3) · [Code](https://github.com/JIA-Lab-research/Seg-Zero) · [Body](https://arxiv.org/html/2503.06520v3) · [Venue](https://arxiv.org/abs/2503.06520)

**Task and protocol:** Read Seg-Zero v3 dates to2026-05-31, first submitted2025-03-09. Original RefCOCOg masks provide bounding boxes and centers of the two largest inscribed circles; training images are840×840. Supervision uses geometric labels. Among five reward types, box IoU>0.5, box L1<10 pixels, and in-box points with minimum point distance<100 pixels yield accuracy rewards; record think/answer and soft/strict segmentation-format rewards separately. Interpret transfer through this version geometric rewards, frozen segmentation tools and pretraining permissions, separating comparison with SAM-R1 direct mask-IoU tiers.

**Implementation scope:** The original geometric-reward strict entry checks bbox/two-point structure, box IoU>0.5, mean box-coordinate L1<10 pixels, and best-permutation mean two-point Euclidean distance<100 pixels with both points inside the predicted box. Five components are summed; retain soft and strict format entries separately. The same-repository VisionReasoner launch uses group 8 and its dedicated reward name, retained as a subsequent configuration.

**Authors.** Yuqi Liu; Bohao Peng; Zhisheng Zhong; Zihao Yue; Fanbin Lu; Bei Yu; Jiaya Jia

**Dates.** First submission: 2025-03-09 · Body updated: 2026-05-31

**Contribution.** Learns box/point geometry with GRPO without CoT cold-start annotations, decoupling reasoning and a frozen segmenter.

**Mechanism.** Qwen2.5-VL outputs think plus a bounding box/2 points; SAM2-Large generates masks. Rewards check think/JSON structure, GT-box IoU > .5, box L1 < 10 px and point distance < 100 px from GT inscribed-circle centers. Training feedback uses these geometry proxies rather than SAM-mask IoU.

**Models and foundations.** Qwen2.5-VL-3B/7B plus frozen SAM2-Large.

**Training and supervision.** 9k RefCOCOg examples, deriving boxes and 2 largest-inscribed-circle centers from GT masks. Geometry/pixel annotations remain even without CoT data. Batch 16, lr 1e-6 and weight decay .01; main results use hard geometry/strict format with 16 rollouts.

**Complete budget.** 840² images; rollout ablations 4/8/16 change sampling costs. Complete GPUh and matched training-time SAM-call accounting are incompletely documented.

**Controlled results.** Table 1, 3B gIoU: baseline 47.6 → SFT 44.9 → RL without CoT 51.3 → RL with CoT 53.8. Main strict-format/16-rollout results: 3B 56.1/48.6 and 7B 57.5/52.0 g/c. Points-only/box-only/combined gives 45.5/53.6/53.8.

**Protocol and denominators.** Default group-8/soft-format ablations differ from final group-16/strict-format training. Other papers' reproductions at 58.3/53.4 or 58.2/52.4 remain separate from this version's 57.5/52.0.

**Output interface.** CoT → GT-supervised box/2 points → SAM2.

**Comparative setting.** Use as a geometry-reward baseline against SAM-R1 training-time mask feedback and RISE semantic feedback without GT geometry.

**Conditions and limitations.** Geometry proxies leave pixel quality imperfectly constrained, and reward thresholds depend on resolution. Appendix comments on 100 sampled boundary annotations have a limited audit scope, separate from proving model masks more accurate. The current seg_restrict.py snapshot computes optimally paired mean Euclidean point distance, while paper/function naming uses L1. Mapping that file to all released checkpoints is unspecified.

**Tasks and benchmarks.** RefCOCOg train 9k; ReasonSeg test zero-shot; RefCOCO/+ testA and RefCOCOg test.

**Relevant sections.** 2503.06520v3: Section 3; Section 4, Tables 1–10; embedded Appendices A/C/D, Table 11.

## UFO: UFO: A Unified Approach to Fine-grained Visual Perception via Open-ended Language Interface

2025-03-03 · first submission · NeurIPS 2025 · Read version: 2503.01342v3

[Paper](https://arxiv.org/abs/2503.01342) · [PDF](https://arxiv.org/pdf/2503.01342v3) · [Code](https://github.com/nnnth/UFO) · [Body](https://arxiv.org/html/2503.01342v3) · [Venue](https://proceedings.neurips.cc/paper_files/paper/2025/hash/78a241e1d2ff2366af8cc9a459875a01-Abstract-Conference.html)

**Task and protocol:** UFO retrieves pixels through scaled dot products between MASK text embeddings and LLM-output image features; scores>0 form binary masks. Account separately for multi-mask-token upsampling. Multi-task and single-task baselines use batch24 and lr0.0002; fine-grained instruction tuning uses batch32, gradient accumulation16,8 A100 GPUs,120K iterations and LoRA rank8. CE/focal/Dice weights are each1. Match task mixes and resolutions; separate REC P@0.5, RES cIoU and ReasonSeg gIoU, retaining starred in-dataset fine-tuning conditions.

**Proceedings and version:** The NeurIPS 2025 main-conference page lists UFO in volume 38, DOI 10.52202/085713-2808. Its second author is Chen-Wei Xie, while the read 2503.01342v3 uses Chenwei Xie. Both sources retain their own name forms; the exact publication month and day remain empty.

**Implementation scope:** The selected InternVL reasoning-segmentation head takes the first 16 mask-token features per sequence, computes image-feature dot products scaled by the square root of feature dimension, rearranges a 4×4 grid, interpolates bilinearly and thresholds sigmoid outputs at 0.5. Training combines token, focal and Dice losses. The selected 8B ReasonSeg configuration mixes semantic/referring/VQA/ReasonSeg data with ReasonSeg sampling weight 1/24. Record weights separately from normalized sample shares.

**Authors.** Hao Tang; Chenwei Xie; Haiyang Wang; Xiaoyi Bao; Tingyu Weng; Pandeng Li; Yun Zheng; Liwei Wang

**Dates.** First submission: 2025-03-03 · Body updated: 2025-09-30 · Formal publication year: 2025

**Contribution.** Retrieves MLLM image features with mask-token hidden vectors to generate pixel masks, using multiple tokens for upsampling.

**Mechanism.** Mask-token/visual-feature dot products are thresholded into masks. Default 16 tokens provide 4× upsampling before final interpolation. Multi-target tasks split into parallel grid subsequences sharing KV caches for decoding.

**Models and foundations.** UFO-ViT B/L/H, InternVL2.5-8B and LLaVA1.5-7B.

**Training and supervision.** Joint training on 5 tasks, then fine-grained tuning on 2.5M examples across 6 tasks. Mask focal/Dice supplements text CE. LoRA rank 8, frozen image tokenizer and trainable language components.

**Complete budget.** Fine-grained tuning uses 8 × A100 and 120k iterations; batch 32 and accumulation 16 retain the source convention. The 16-mask-token count covers a representation stage, with total tokens and parallel-grid costs separate.

**Controlled results.** ReasonSeg test InternVL2.5 variants without/with reasoning data give 60.0/67.0 gIoU. ViT-B single-task mask counts 1/16/25 give mAP 38.9/42.6/42.9 and FPS 7.0/3.6/2.8.

**Protocol and denominators.** ViT-B speed ablations and 8B reasoning segmentation evaluate different models. Embedding retrieval at 0.17 ms counts one A100 operation, separate from system inference latency.

**Output interface.** Mask hidden vectors × MLLM visual features → multi-token upsampling.

**Comparative setting.** HiMTok uses discrete mask codebooks; UFO uses continuous feature-retrieval vectors. Separate interface, mask count, grid parallelism and beam-search effects.

**Conditions and limitations.** The absence of a dedicated mask decoder retains mask supervision and multi-token autoregression. Occlusion, crowded similar targets and knowledge gaps remain failure modes. MMBench changes 84.6 → 84.2, showing a general-capability trade-off.

**Tasks and benchmarks.** COCO, ADE20K, RefCOCO/+/g, ReasonSeg, GQA, MMBench, MMVP and HallBench.

**Relevant sections.** v3 Sections 3.3–3.4; Sections 4.1–4.2; Sections 5.1/5.3–5.4, Tables 4–7; Appendices B/E/I.

## InstructSeg: InstructSeg: Unifying Instructed Visual Segmentation with Multi-modal Large Language Models

2024-12-18 · first submission · ICCV 2025 · Read version: 2412.14006v1

[Paper](https://arxiv.org/abs/2412.14006) · [PDF](https://arxiv.org/pdf/2412.14006v1) · [Code](https://github.com/congvvc/InstructSeg) · [Body](https://arxiv.org/html/2412.14006v1) · [Venue](https://openaccess.thecvf.com/content/ICCV2025/papers/Wei_InstructSeg_Unifying_Instructed_Visual_Segmentation_with_Multi-modal_Large_Language_Models_ICCV_2025_paper.pdf)

**Task and protocol:** InstructSeg uses language-guided OVP to compress reference frames into object/temporal query tokens, jointly decoded with keyframe visual, text and mask tokens; image tasks use the image itself as reference. Appendix configuration uses Phi-2 2.7B, SigLIP, Swin-B and Mask2Former. Freeze both visual encoders, use LLM LoRA rank8, and fully fine-tune OVP/VMTF/segmentation decoder with lr0.00004, weight decay0 and warmup1680. Match task-specific reference-frame visibility, sampling and language/pixel-loss branches when comparing image/video quality.

**Implementation scope:** The selected image/video segmentation branch sums mask, Dice and task-classification losses, adding language loss when supplied. The training entry defaults to LoRA rank 8, alpha 16 and dropout 0.05; OVP, VMTF, pixel decoding and associated projections belong to its trainable-module list. Separate switches control visual-backbone training.

**Authors.** Cong Wei; Yujie Zhong; Haoxian Tan; Yingsen Zeng; Yong Liu; Zheng Zhao; Yujiu Yang

**Formal authors.** Cong Wei; Yujie Zhong; Haoxian Tan; Yingsen Zeng; Yong Liu; Hongfa Wang; Yujiu Yang

**Dates.** First submission: 2024-12-18 · Body updated: 2024-12-18 · Formal publication year: 2025

**Contribution.** Unifies image/video referring and reasoning segmentation through object-aware reference-frame compression and visually guided multigranular text fusion.

**Mechanism.** OVP compresses reference-frame visual/text information into query tokens. VMTF fuses global/detailed text, and a Mask2Former-style decoder scores/selects mask proposals.

**Models and foundations.** Mipha-3B with Phi-2 2.7B/SigLIP, Swin-B and Mask2Former.

**Training and supervision.** Joint image/video RES, ReasonSeg, ReVOS and related training. Image encoders are frozen, LLM LoRA rank 8; OVP/VMTF/decoder train fully.

**Complete budget.** 8 × A100, batch 32. Main experiments use 80k steps, ablations 40k. Defaults: 4 reference frames and 3 layers each for OVP/VMTF.

**Controlled results.** ReVOS reasoning/referring/overall J&F is 51.9/57.0/54.5. With 0 → 4 → 8 reference frames, overall is 53.6 → 54.5 → 54.6.

**Protocol and denominators.** Removing OVP/VMTF gives ReVOS overall 52.9 versus both at 54.5, a component ablation. Module-training configurations and main-table budgets remain separate. Moving from 4 to 8 frames gains 0.1 with added cost.

**Output interface.** Reference-frame OVP plus multigranular text → mask proposals.

**Comparative setting.** Separate video referring, video reasoning and first-frame-mask propagation protocols.

**Conditions and limitations.** Mixed video tasks/data add supervision, changing comparisons with PSALM without video training or models trained on other data. The 3B label counts the language backbone, with total parameters/latency requiring full-system accounting.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg, ReVOS, Ref-YouTube-VOS, Ref-DAVIS17 and LLaVA150k.

**Relevant sections.** arXiv v1 Sections 3.1–3.4; Sections 4.1–4.2, Tables 2–3/6–9; Appendices A–B.

## VideoGLaMM: VideoGLaMM: A Large Multimodal Model for Pixel-Level Visual Grounding in Videos

2024-11-07 · first submission · CVPR 2025 · Read version: 2411.04923v1

[Paper](https://arxiv.org/abs/2411.04923) · [PDF](https://arxiv.org/pdf/2411.04923v1) · [Body](https://arxiv.org/html/2411.04923v1) · [Venue](https://openaccess.thecvf.com/content/CVPR2025/html/Munasinghe_VideoGLaMM__A_Large_Multimodal_Model_for_Pixel-Level_Visual_Grounding_CVPR_2025_paper.html)

**Task and protocol:** VideoGLaMM experiments here follow read v1 dated2024-11-07; later v3 dated2025-03-25 is recorded separately. Training freezes image/video encoders, the pixel branch and main LLM weights, updating V→L/L→V adapters and LoRA with joint text CE and mask objectives. Annotation has separate routes for existing masks, boxes/captions and boxes/referring expressions. Record GT crops/overlays, Gemini-Pro, GPT-4o-mini, video LMMs and human object-ID checks separately. Group reused sources by original video when comparing dense captions, phrase alignment and masks.

**Proceedings and version:** The CVPR 2025 page lists VideoGLaMM on pages 19036–19046 with 7 ordered authors and year-level date precision, 2025. Analysis retains 2411.04923v1 (2024-11-07); the proceedings year and read-manuscript date are tracked separately.

**Proceedings and version:** The read v1 was submitted on 2024-11-07; arXiv separately lists v2 on 2025-02-02 and v3 on 2025-03-25. Methods and experiments here are labeled by v1, with later-revision dates recorded separately from the read-version date.

**Authors.** Shehan Munasinghe; Hanan Gani; Wenqi Zhu; Jiale Cao; Eric Xing; Fahad Shahbaz Khan; Salman Khan

**Formal title.** VideoGLaMM : A Large Multimodal Model for Pixel-Level Visual Grounding in Videos

**Dates.** First submission: 2024-11-07 · Body updated: 2025-03-25 · Formal publication year: 2025

**Contribution.** Pairs generated video phrases with cross-frame pixel masks and builds video grounded-conversation training data and evaluation.

**Mechanism.** CLIP image and InternVideo2 clip encodings project separately into Phi3. SEG after each LLM phrase uses a language-to-vision adapter to prompt SAM2 spatiotemporal decoding. Image/video backbones and mask modules stay frozen; LoRA/adapters train.

**Models and foundations.** Phi3-Mini-3.8B; CLIP ViT-L/14 at 336², InternVideo2 at 224² and SAM2.

**Training and supervision.** Image/video segmentation for 20 epochs, then GCG through epoch 30; referring-task fine-tuning continues to 40. GCG contains 38,788 video QA examples, 83,877 objects and 671,016 masks from multiple video sources, including GT-box-to-SAM pseudo masks and LLM captions. Image data also include ReasonSeg.

**Complete budget.** 4 × A100 40GB; supervision on 4/8 frames is compared separately. Same-hardware whole-system latency is unreported. Dual encoding and whole-video segmented context define different access from causal prefixes.

**Controlled results.** GCG mIoU/recall is 62.34/0.375. Video-encoder-only mIoU is 64.62, but CLAIR 26.5 is below dual encoding 28.2. Increasing supervised frames 4 → 8 changes mIoU 63.82 → 62.34, CLAIR 27.2 → 28.2 and CIDEr 0.659 → 0.590, showing metric trade-offs.

**Protocol and denominators.** Training lists include MeViS/VidSTG, whereas the body calls corresponding evaluation zero-shot; this differs from a strict unseen-dataset definition. Table 2 and prose also require separate additional-fine-tuning conditions. Report GCG mask and language quality independently.

**Output interface.** Dual video encoding → phrases/SEG → SAM2 cross-frame masks.

**Comparative setting.** Compare GLaMM static dense phrases, GLUS whole-video context and Veason keyframe geometry; GCG and ReasonSeg scores measure different tasks.

**Conditions and limitations.** Captions/masks largely come from multimodel pipelines. Human identity checks leave some description semantics unvalidated. Temporal features support clip understanding, while dynamic referent switching/online access require separate evaluation. Added data and dual visual branches both contribute.

**Tasks and benchmarks.** GCG test: 308 QA examples/826 objects/22,762 masks; MeViS valid; VidSTG interrogative.

**Relevant sections.** 2411.04923v1: Sections 3.1–3.3; Section 4; Section 5, Tables 1–6.

## SAM4MLLM: SAM4MLLM: Enhance Multi-Modal Large Language Model for Referring Expression Segmentation

2024-09-01 · first submission · ECCV 2024 · Read version: 2409.10542v3

[Paper](https://arxiv.org/abs/2409.10542) · [PDF](https://arxiv.org/pdf/2409.10542v3) · [Code](https://github.com/AI-Application-and-Integration-Lab/SAM4MLLM) · [Body](https://arxiv.org/html/2409.10542v3) · [Venue](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/10570_ECCV_2024_paper.php)

**Task and protocol:** SAM4MLLM uses Qwen-VL-7B-Chat with LoRA rank256, alpha128 and dropout0.05, plus EfficientViT-XL1-SAM. Its PPG implementation samples64 prompt groups, retains top16 and randomly picks1, with2 positive/1 negative points per group; preserve this separately from method-level top-k wording. PQPP trains with10 sampled points and tests a5×5 predicted-box grid, retaining points whose answer-token confidence exceeds0.9. Fine-tune the SAM lightweight decoder for1 COCO epoch after excluding referring-validation/test images. Separate text supervision, GT-selected prompts, decoder tuning and complete query budgets.

**Proceedings and version:** The SAM4MLLM chapter for ECCV 2024 appears in LNCS 15139, pages 323–340, DOI 10.1007/978-3-031-73004-7_19. The publisher gives First Online and Published as 2024-11-01, while its recommended citation and copyright use 2025. Conference, online-publication and citation years are tracked separately.

**Implementation scope:** The selected training entry uses Llama3-LLaVA-Next-8B with LoRA rank 128, alpha 128 and dropout 0.05; retain the paper Qwen-VL-7B rank 256 configuration separately. The example notebook continues point classification from explicit cell-defined box coordinates, calls negative/positive thresholds 0.9/0.75, and selects masks by predicted SAM score. Report box origin, point filtering and the complete end-to-end protocol separately.

**Authors.** Yi-Chia Chen; Wei-Hua Li; Cheng Sun; Yu-Chiang Frank Wang; Chu-Song Chen

**Dates.** First submission: 2024-09-01 · Body updated: 2024-12-14 · Formal publication year: 2024

**Contribution.** Converts mask supervision into textual boxes/positive-and-negative points, comparing one-pass PPG with two-round active-query PQPP.

**Mechanism.** PPG directly outputs a box with 2 positive and 1 negative point. PQPP first predicts a box, then classifies inside/outside status on a 5 × 5 grid, retaining points with confidence > 0.9 for SAM. The MLLM trains with text CE.

**Models and foundations.** Qwen-VL-Chat-7B, additional LLaVA1.6-7B/8B settings and EfficientViT-XL1-SAM.

**Training and supervision.** LoRA rank 256; PPG training candidates are filtered using GT masks. COCO tasks separately fine-tune the lightweight SAM decoder for 1 epoch, excluding evaluation images; ReasonSeg uses off-the-shelf SAM.

**Complete budget.** 8 × 32GB V100, 3 epochs, per-device batch 2 and accumulation 8. Count PQPP's 2 MLLM rounds separately from PPG's 1 round.

**Controlled results.** 7B RefCOCOg test: PPG 74.3 versus PQPP 75.2. PQPP val cIoU at thresholds 0.6/0.9/0.95 is 69.5/74.5/73.8.

**Protocol and denominators.** PPG Section 3.2 summarizes top-K selection; Section 4.1 specifies retaining 16 of 64 groups, then randomly choosing 1. Preserve these description/implementation levels. RefCOCOg decoder fine-tuning changes 72.9/73.3 → 74.5/75.2.

**Output interface.** Textual boxes/points → SAM, without adding SEG tokens.

**Comparative setting.** Text-only loss describes MLLM-interface training, alongside separate segmentation-decoder fine-tuning in the full system.

**Conditions and limitations.** PQPP performs a fixed two-round query procedure, distinct from observing SAM masks for iterative correction/adaptive stopping. Oracle-prompt 87.8 and predicted-prompt 75.2 use different information access.

**Tasks and benchmarks.** RefCOCO/+/g, gRefCOCO, VQAv2 and zero-shot ReasonSeg evaluation.

**Relevant sections.** Sections 3.1–3.3; Sections 4.1–4.3; Section 5, Table 6; Appendix Sections 7–8, Tables 7–9.

## OMG-LLaVA: OMG-LLaVA  : Bridging Image-level, Object-level, Pixel-level Reasoning and Understanding

2024-06-27 · first submission · NeurIPS 2024 · Read version: 2406.19389v2

[Paper](https://arxiv.org/abs/2406.19389) · [PDF](https://arxiv.org/pdf/2406.19389v2) · [Code](https://github.com/lxtGH/OMG-Seg) · [Body](https://arxiv.org/html/2406.19389v2) · [Venue](https://papers.nips.cc/paper_files/paper/2024/hash/83eb86be3e2f9fd66c44d9073c51ba4d-Abstract-Conference.html)

**Task and protocol:** OMG-LLaVA pretraining freezes perception and the LLM, updating visual/text projectors with a squared object-token reconstruction regularizer through the projector pair. Instruction tuning additionally updates LLM LoRA and applies mask CE/Dice. Compare Table3 default frozen-decoder and ft rows under their respective settings and matched splits for cIoU. Separate Table2 GranD-pretraining flags, visual-encoder counts and PQ/VPQ/GCG metrics. Shared perception priors, additional data and decoder-update access jointly define comparison conditions.

**Proceedings and version:** The NeurIPS 2024 main-conference page lists OMG-LLaVA in volume 37, DOI 10.52202/079017-2291, with 8 ordered authors matching the read version. Date precision is the year 2024; the exact publication month and day remain empty.

**Implementation scope:** The OMG-LLaVA branch provides the model and pretraining/instruction-tuning configurations. Each selected configuration uses 1 epoch: per-device batch16 with accumulation2 for pretraining, and batch8 with accumulation2 for tuning. The README launches 8 processes, giving nominal global batches256/128. The model decodes masks from [SEG] hidden states and returns 0.1×Dice and 0.4×mask losses for valid pairs; object-projection supervision uses 10×mean squared error. Compare configuration budgets, paper hardware records and measured runtime costs separately.

**Authors.** Tao Zhang; Xiangtai Li; Hao Fei; Haobo Yuan; Shengqiong Wu; Shunping Ji; Chen Change Loy; Shuicheng Yan

**Dates.** First submission: 2024-06-27 · Body updated: 2024-10-01 · Formal publication year: 2024

**Contribution.** A unified perception module encodes pixel/object tokens and connects language outputs to a frozen mask decoder through perception priors, reducing duplicate visual encoders.

**Mechanism.** OMG-Seg predicts masks/confidence; softmax yields per-pixel object weights, fusing object queries and image features into pixel tokens while foreground object queries enter directly. Two visual MLPs and a text MLP map language/pixel spaces. Pretraining enforces round-trip object-embedding projection consistency. SEG states prompt the frozen OMG decoder; attention scope encodes point/box/mask inputs.

**Models and foundations.** ConvNeXt-L OMG-Seg plus InternLM2-7B, with Phi3/Qwen2 comparisons; one visual encoder.

**Training and supervision.** Projection pretraining for 1 epoch, then multitask instruction training for 1 epoch. LLM LoRA/projections train with frozen perception, using language CE and mask CE/Dice. Data: LLaVA665K, Osprey74K, MDVP200K, RES74K, semantic26K and GranDf200K. Task-specific fine-tuning may unfreeze the decoder, a separate configuration. Table 6 reports SEED-Bench 68.9 versus 56.5 and MME 1448/282 versus 1177/235 for LLaVA-only versus segmentation co-training of OMG-LLaVA. The training mixture changes in this comparison.

**Complete budget.** 1024² input with 64× downsampling gives 256 pixel tokens plus object tokens; maximum sequence 2048. The body reports 4 × A800-80GB and 7 h pretraining + 48 h instruction training, while appendix per-GPU/total-batch combinations imply 8 GPUs. Retain the discrepancy without deriving a unified GPUh total.

**Controlled results.** Table 5 RefCOCO cIoU: simple frozen interface 58.7 → perception prior 72.5 → added object inputs 74.4. Table 6 LLaVA-only → segmentation mixture: MMBench 67.5 → 47.9, SEED 68.9 → 56.5 and POPE 89.7 → 80.0. Table 3 base/task-fine-tuned with unfrozen decoder RefCOCO val is 75.6/78.0.

**Protocol and denominators.** Table 5 module ablations differ from Table 3 final fine-tuning. Failure to generate SEG counts as an empty mask, retaining parse failures. Point/box/mask-conditioned static outputs are distinct from automatic post-mask multi-turn correction.

**Output interface.** Pixel/object visual tokens plus perception priors → LLM SEG → frozen OMG decoder.

**Comparative setting.** Distinguish LISA dual visual modules, SELF1E single-SEG feature readout and STAMP parallel patches. A single visual encoder can coexist with a dedicated decoder and language-capability trade-offs.

**Conditions and limitations.** The authors report reduced image/text capabilities under joint segmentation training and no part-level segmentation. OMG-Seg video perception and OMG-LLaVA pixel-level temporal reasoning are separate capabilities. Some SEED/other values differ across Tables 6/7 and prose; keep table configurations separate.

**Tasks and benchmarks.** RefCOCO/+/g cIoU; GranDf/GCG METEOR/AP50/mIoU; MME, MMBench, SEED, POPE and AI2D; retain OMG-Seg base-perception scope.

**Relevant sections.** Sections 3.1–3.3, Equations 1–5; Section 4, Tables 2–5; Appendices A.1/A.2, Tables 6–7, A.3, Tables 8–10, and A.5 limitations; 2406.19389v2.

## PSALM: PSALM: Pixelwise SegmentAtion with Large Multi-Modal Model

2024-03-21 · first submission · ECCV 2024 · Read version: 2403.14598v1

[Paper](https://arxiv.org/abs/2403.14598) · [PDF](https://arxiv.org/pdf/2403.14598v1) · [Code](https://github.com/zamling/PSALM) · [Body](https://arxiv.org/html/2403.14598v1) · [Venue](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/4964_ECCV_2024_paper.php)

**Task and protocol:** PSALM assigns100 mask-token proposals to GT through bipartite matching. Stage two freezes the visual encoder and trains the other modules, adding pixel BCE/Dice to conditional classification: CE for category conditions and BCE otherwise. Defaults use Swin-B, Phi-1.5 1.3B and Mask2Former initialization:56K system-comparison iterations,9K ablation iterations, equal task steps, batch64, aspect-preserving padding to1024² and16 V100 GPUs. Classify universal segmentation, interactive/video transfer and implicit reasoning by actual inputs and supervision; retain the selected-source loss-branch scope.

**Proceedings and version:** The PSALM chapter for ECCV 2024 appears in LNCS 15092, pages 74–91, DOI 10.1007/978-3-031-72754-2_5. First Online and Published are 2024-10-31, while the recommended citation and copyright use 2025. The ECVA index form yeyao ma and publisher form Yeyao Ma are retained by source; the read body uses Yeyao Ma.

**Implementation scope:** The selected language-model segmentation branch aggregates mask, Dice, SEG, class-name and region-classification losses; its image–text conversation branch returns language loss. The released training script configures 10 epochs, per-device batch 4, gradient accumulation 1 and maximum length 2048. Compare task sampling and pixel/language branches separately.

**Authors.** Zheng Zhang; Yeyao Ma; Enming Zhang; Xiang Bai

**Dates.** First submission: 2024-03-21 · Body updated: 2024-03-21 · Formal publication year: 2024

**Contribution.** Separates LLM-updated mask proposals from conditional classification, unifying class-, sentence- and visual-prompt segmentation.

**Mechanism.** Swin features connect to Phi-1.5. The LLM updates 100 mask tokens for a Mask2Former-style generator. Mean-pooled class embeddings, sentence REF tokens and visual-region features provide classification conditions.

**Models and foundations.** Phi-1.5 1.3B, Swin-B and Mask2Former initialization.

**Training and supervision.** CC3M visual/language alignment precedes equal-mixture joint training on 4 tasks. Stage 2 freezes vision and trains remaining components with matching, classification and BCE/Dice losses.

**Complete budget.** 16 × V100, 1024 × 1024 and batch 64. Main experiments use 56k steps, most ablations 9k. Single-task 18k and joint 56k have different total training budgets.

**Controlled results.** Main RefCOCO val is 83.6 cIoU. Mask-count ablation 1 → 100 changes 75.3 → 76.5. DAVIS2017 without video training gives J&F 68.8, with J 65.9/F 71.7.

**Protocol and denominators.** Video conditions the current frame on the previous predicted region, with a reference mask supplied on frame 1. This differs from language-referring video segmentation. Table 13 notes SEEM samples only 345 frames, while other methods use all frames.

**Output interface.** LLM mask proposals → Mask2Former plus conditional classification.

**Comparative setting.** The 1.3B count describes only the language model; include visual/pixel modules when comparing end-to-end costs.

**Conditions and limitations.** DAVIS performance is below SegGPT 75.6 and video-trained XMem 87.7. Interactive point/box rankings also depend on metric, giving task-specific effects of unification.

**Tasks and benchmarks.** COCO panoptic, RefCOCO/+/g, COCO-Interactive, LLaVA1.5, gRefCOCO, ADE20K and DAVIS2017.

**Relevant sections.** Sections 3.1–3.4; Sections 4.1–4.5; Tables 2/4/6–8/10–13; appendix Tables 15–17.

## OMG-Seg: OMG-Seg  : Is One Model Good Enough For All Segmentation?

2024-01-18 · first submission · CVPR 2024 · Read version: 2401.10229v2

[Paper](https://arxiv.org/abs/2401.10229) · [PDF](https://arxiv.org/pdf/2401.10229v2) · [Code](https://github.com/lxtGH/OMG-Seg) · [Body](https://arxiv.org/html/2401.10229v2) · [Venue](https://openaccess.thecvf.com/content/CVPR2024/html/Li_OMG-Seg_Is_One_Model_Good_Enough_For_All_Segmentation_CVPR_2024_paper.html)

**Task and protocol:** OMG-Seg serves as universal-segmentation/perception-backbone navigation. Joint image/video entity-mask training uses Hungarian matching and CLIP text class embeddings across taxonomies. VIS/VPS use query matching for IDs; VOS uses first-frame mask matching; interactive tasks accept point/box prompts; open vocabulary combines mask-pooled and learned scores. Preserve first-frame GT, interactive-prompt and class-vocabulary permissions separately, reporting PQ, VPQ and task-specific mask metrics. Count the general interface separately from implicit-language reasoning research.

**Proceedings and version:** The CVPR 2024 proceedings PDF first page lists 9 ordered OMG-Seg authors, matching the read 2401.10229v2. This entry provides unified visual-segmentation background; image, video and open-vocabulary protocols retain their original task-specific comparisons. The exact publication month and day remain empty.

**Implementation scope:** The selected mixed-training configuration freezes ConvNeXt, uses 300 queries, classification/mask-BCE/Dice weights 2/5/5 and no-object class weight 0.1, and imports a 12-epoch schedule with Cityscapes in the data mixture. The mask head separates Hungarian target matching from the prompted SAM branch. Compare this release configuration separately from paper main results and the OMG-LLaVA language branch.

**Authors.** Xiangtai Li; Haobo Yuan; Wei Li; Henghui Ding; Size Wu; Wenwei Zhang; Yining Li; Kai Chen; Chen Change Loy

**Dates.** First submission: 2024-01-18 · Body updated: 2024-10-01 · Formal publication year: 2024

**Contribution.** Unifies image/video/open-vocabulary/visual-prompt segmentation as query-mask classification, supplying shared perception for later MLLM pixel interfaces.

**Mechanism.** Frozen ConvNeXt-CLIP supplies multiscale features. Mask2Former-style pixel/mask decoders handle semantic and point/box location queries. Video concatenates temporal features with 3D positions to output tube masks/IDs. Interactive queries use isolated self-attention. CLIP class-name embeddings unify dataset labels; masks use dot products with high-resolution features.

**Models and foundations.** OpenCLIP ConvNeXt-L/XXL plus shared pixel/mask decoders, without a language-reasoning model.

**Training and supervision.** Joint COCO panoptic/COCO-SAM, VIPSeg and YT-VIS19; extended versions add ADE20K/YTVIS21. Images form pseudo videos. Hungarian matching precedes class CE and mask CE/Dice. Uses 32 × A100, 1 sample/GPU and balanced data sampling; default 24 epochs versus 12-epoch ablations.

**Complete budget.** Shared ConvNeXt-L is 221M. Table 3's 1326M sums several specialist models. Table 5 shared/separate decoders are 221/243M with the same 868 GFLOPs, default 1200 × 800. Complete matched-task wall-clock controls are unreported.

**Controlled results.** Table 3 specialist → shared frozen model: ADE PQ 41.2 → 28.2, VIPSeg VPQ 42.3 → 46.9. Table 5 shared/separate decoder: COCO PQ 53.0/53.6 and VIPSeg VPQ 48.5/46.2, a task trade-off.

**Protocol and denominators.** COCO-SAM prompts derive from GT boxes/centers, evaluating supplied visual prompts rather than implicit intent or autonomous click correction. Separate open-vocabulary settings and versions with additional datasets. Identity-query matching leaves language-temporal reasoning as another task.

**Output interface.** Semantic/location queries → shared Mask2Former-style decoder → image/tube masks and CLIP classification.

**Comparative setting.** Record OMG-LLaVA language capability separately. A frozen shared perception module preserves its weights, with language-reasoning retention requiring independent evaluation.

**Conditions and limitations.** Multitask negative transfer is substantial. Larger CLIP models/more epochs have metric-dependent open-vocabulary returns. Native scope is unified perception; later models such as OMG-LLaVA add reasoning. This entry serves as a directly related classical foundation.

**Tasks and benchmarks.** COCO PQ/mAP, VIPSeg VPQ, YT-VIS tube-mAP, ADE open-vocabulary PQ, DAVIS J&F and COCO-SAM mIoU.

**Relevant sections.** Sections 3.1–3.3; Section 4, Tables 2–7; Appendices A/B, Table 10; 2401.10229v2.

## GLaMM: GLaMM: Pixel Grounding Large Multimodal Model

2023-11-06 · first submission · CVPR 2024 · Read version: 2311.03356v3

[Paper](https://arxiv.org/abs/2311.03356) · [PDF](https://arxiv.org/pdf/2311.03356v3) · [Code](https://github.com/mbzuai-oryx/groundingLMM) · [Body](https://arxiv.org/html/2311.03356v3) · [Venue](https://openaccess.thecvf.com/content/CVPR2024/html/Rasheed_GLaMM_Pixel_Grounding_Large_Multimodal_Model_CVPR_2024_paper.html)

**Task and protocol:** GLaMM GranDf contains214K image/grounded-text pairs with2.5K val and5K test samples. Separate approximately24K RefCOCOg,31K PSG and158K Flickr-caption sources and the manual subset. GPT-4 description merging, HQ-SAM box-to-mask conversion and human refinement carry different annotation permissions; audit reused source images as groups. Mask recall applies one-to-one assignment, requiring both mask IoU>0.5 and BERT text similarity>0.5, and normalizes TPs by GT-mask count. Report thresholds, text-model versions, phrase counts and pixel IoU separately.

**Implementation scope:** The selected GCG evaluator first takes the globally highest-IoU pair. IoU and BERT-cosine thresholds are both 0.5; accepted pairs clear their rows/columns, and failure of either threshold for the highest pair ends matching for that image. Recall accumulates GT phrase labels in its denominator. The GCG tuning script uses LoRA 8, 10 epochs with 500 steps each and five-source weights 3/9/9/9/1. Report training presentations, matching rules and effective image counts separately.

**Authors.** Hanoona Rasheed; Muhammad Maaz; Sahal Shaji; Abdelrahman Shaker; Salman Khan; Hisham Cholakkal; Rao M. Anwer; Eric Xing; Ming-Hsuan Yang; Fahad S. Khan

**Dates.** First submission: 2023-11-06 · Body updated: 2024-06-02 · Formal publication year: 2024

**Contribution.** Interleaves conversational phrases and pixel masks, supporting dense language grounding with GranD and grounded-conversation generation protocols.

**Mechanism.** CLIP global features, RoI region encoding, a Vicuna language model, SAM image encoding and pixel decoding. Phrasewise SEG hidden vectors project into decoder space.

**Models and foundations.** Vicuna-7B, CLIP ViT-H/14, SAM encoding and SAM-style decoding.

**Training and supervision.** Global/grounding image encoders are frozen; region encoders, projections and pixel decoder train fully, with LLM LoRA. GranD pretraining uses 35k steps/batch 160, followed by 5k GCG steps.

**Complete budget.** Includes GranD automatic annotation, pretraining and downstream fine-tuning. Annotation scale and interface design contribute jointly.

**Controlled results.** GCG test GLaMM mask mIoU/recall is 65.6/40.8 versus GCG-adapted LISA* 61.7/35.5. RefCOCO val is 79.5.

**Protocol and denominators.** GCG val/test contains 2.5k/5k images. Mask recall uses one-to-one matching and requires both IoU and BERT similarity > 0.5 for a true positive; GT-mask count is the denominator.

**Output interface.** Phrase-level SEG plus region inputs → SAM-style decoder.

**Comparative setting.** Separate correct object mention, phrase binding and boundary accuracy, while retaining pretraining scale in comparisons.

**Conditions and limitations.** GCG mask recall jointly requires mask overlap and phrase-semantic matching, a different task from ReasonSeg IoU. GranD includes automatic labels, and main tables leave data/structure effects entangled.

**Tasks and benchmarks.** GranD, GranDf/GCG, RefCOCO/+/g, Visual Genome, Flickr30k and NoCap.

**Relevant sections.** Sections 3.1–3.2; Section 4; Section 5, Tables 3–4; Appendices A.1–A.3.

## LISA: LISA: Reasoning Segmentation via Large Language Model

2023-08-01 · first submission · CVPR 2024 · Read version: 2308.00692v3

[Paper](https://arxiv.org/abs/2308.00692) · [PDF](https://arxiv.org/pdf/2308.00692v3) · [Code](https://github.com/dvlab-research/LISA) · [Body](https://arxiv.org/html/2308.00692v3) · [Venue](https://openaccess.thecvf.com/content/CVPR2024/html/Lai_LISA_Reasoning_Segmentation_via_Large_Language_Model_CVPR_2024_paper.html)

**Task and protocol:** Read LISA v3 describes1218 ReasonSeg image/instruction/mask samples, split into239 train,200 val and779 test, from OpenImages and ScanNetv2 with short phrases and long sentences. Record splits and filtering by source image/scene and effective sample population; preserve later papers754-image test scope separately. gIoU equally averages sample IoUs while cIoU pools intersections/unions. Stratify target sizes on the same effective population, separating additional239-sample ReasonSeg fine-tuning from conventional referring-data fine-tuning.

**Implementation scope:** The selected model/training entry defaults to language-CE/BCE/Dice weights 1/2/0.5. Pixel BCE is averaged within each mask, then aggregated by mask count. Validation thresholds logits at 0, ignores label 255, equally accumulates mask IoUs for gIoU and assigns 1 to an empty-union branch; cIoU pools foreground intersections/unions. Match valid pixels, empty-target handling and mask counts.

**Authors.** Xin Lai; Zhuotao Tian; Yukang Chen; Yanwei Li; Yuhui Yuan; Shu Liu; Jiaya Jia

**Dates.** First submission: 2023-08-01 · Body updated: 2024-05-01 · Formal publication year: 2024

**Contribution.** Connects a SEG output hidden vector to pixel decoding and introduces ReasonSeg for implicit-query segmentation.

**Mechanism.** An MLP maps the final-layer SEG state to a SAM prompt. Dense image features and the prompt jointly decode masks; text CE and BCE/Dice train together.

**Models and foundations.** LLaVA-7B/13B with SAM ViT-H; additional LLaVA1.5 variants.

**Training and supervision.** Trains LLM LoRA, token embeddings, output head, MLP and mask decoder with frozen visual backbones. Mixtures include semantic/referring segmentation and VQA; ReasonSeg fine-tuning uses 239 training examples.

**Complete budget.** 8 × 24GB RTX3090, per-device batch 2/accumulation 10. Distinguish backbone/input settings by variant.

**Controlled results.** ReasonSeg test LISA-7B gives 36.8 gIoU/34.1 cIoU, increasing to 47.3/48.4 after 239-example fine-tuning. These are original-LLaVA variants, separate from LLaVA1.5 results.

**Protocol and denominators.** ReasonSeg has 1218 image–instruction–mask samples, split 239/200/779 into train/validation/test. gIoU equally averages sample mask IoUs; cIoU pools intersections/unions, equivalently weighting sample IoUs by union size. Training excludes COCO images appearing in RefCOCO(+/g) validation sets. Report 239-sample training separately from the 439-sample train-plus-validation setting.

**Output interface.** SEG hidden vector → SAM decoder.

**Comparative setting.** First match original/LLaVA1.5, 7B/13B and 239-example fine-tuning settings, then compare interface effects.

**Conditions and limitations.** Comparisons vary segmenters and training recipes alongside hidden representations. SAM-backbone LoRA underperforms freezing in the reported ablation.

**Tasks and benchmarks.** ReasonSeg: 1218 image–instruction–mask samples from OpenImages/ScanNetv2, with short phrases and long sentences. Additional evaluation uses RefCOCO/+/g; training also uses ADE20K, COCO-Stuff and part datasets.

**Relevant sections.** Section 3.2; Sections 4.1–4.2; Sections 5.1–5.4, Tables 1/3/6.

## RISE: Reasoning via Implicit Self-supervised Emergence for Instruction Segmentation

2026 · publication_year · AAAI 2026 · Read version: AAAI2026-38382

[Paper](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344) · [Code](https://github.com/mrazhou/RISE) · [Body](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344) · [Venue](https://ojs.aaai.org/index.php/AAAI/article/download/38382/42344)

**Task and protocol:** The formal RISE AAAI-26 PDF supports publication year2026; first-submission and read-revision month/day stay empty. Separate default2,000 RefCOCOg image/text pairs from ClsOnly2,000 ImageNet-1K image/class pairs. Training uses CLIP ViT-B/32 crop/text cosine and format rewards with GRPO; inference uses frozen SAM2-Large. Defaults use group8 and lr1e-6. Table1 ReasonSeg test7B default58.7/52.5 versus ClsOnly54.5/44.0 are gIoU/cIoU. Interpret transfer jointly through training sources, base pretraining and deployed-mask permissions, retaining original Seg-Zero rows separately from this paper reproductions.

**Proceedings and version:** The RISE proceedings PDF first page identifies AAAI-26 and 7 ordered authors, with article pages 13746–13754; the unknown publication month and day remain empty. This bibliographic check covers the first page and final page number; existing method analysis retains the formal version.

**Implementation scope:** The selected reward entry returns three components: think format, JSON format and cropped-region/text CLIP similarity. ViT-B/32 features are L2-normalized before direct cosine scoring. The text-feature entry allows 77 tokens and falls back to similarity 0 on its error branch. The RefCOCOg script uses group 8 and KL coefficient 0.005; retain image–text training sources separately from pixel evaluation.

**Authors.** Qing Zhou; Lichang Yang; Yuyu Jia; Junyu Gao; Weiping Ni; Junzheng Wu; Qi Wang

**Dates.** Formal publication year: 2026

**Contribution.** Trains localization using frozen-CLIP semantic similarity between predicted regions/instructions without training GT boxes or masks, then connects SAM2.

**Mechanism.** Qwen outputs CoT, a box and 2 interior points. CLIP ViT-B/32 cosine similarity of box crops/text supplies reward alongside think/JSON format terms. Training omits SAM2 calls; inference geometry prompts frozen SAM2-Large.

**Models and foundations.** Qwen2.5-VL-3B/7B, frozen CLIP ViT-B/32 and inference-time SAM2-Large.

**Training and supervision.** 2k RefCOCOg image-text pairs with geometry labels removed. ClsOnly instead uses 2k ImageNet-1K image-class pairs. GRPO group 8/lr 1e-6; foundation pretraining supervision remains.

**Complete budget.** Removes training-time SAM segmentation/GT-geometry rewards while retaining multiple rollouts and CLIP crop scoring. Complete GPUh/inference latency is unreported. The pinned 3B launcher specifies 8 GPUs/group 8; configuration and measured training wall-clock time are separate quantities.

**Controlled results.** Table 1 ReasonSeg test: 7B 58.7/52.5, 3B 52.9/45.1 g/c and ClsOnly-7B 54.5/44.0. Table 4 3B format-only gives 28.6/21.1, semantics-only 51.5/44.0 and full 52.9/45.1; without think, 48.7/41.1.

**Protocol and denominators.** RefCOCOg training uses 2k examples from that dataset, while ClsOnly supports an outside-target-dataset setting. Keep original Seg-Zero-7B 57.5/52.0 separate from this reproduction 58.2/52.4.

**Output interface.** Image/text → box/points; CLIP-crop training feedback → SAM2 inference masks.

**Comparative setting.** Compare supervision sources with Seg-Zero/SAM-R1 GT geometry/pixel rewards, with full budgets beyond training-example counts.

**Conditions and limitations.** Background-removed CLIP crops may favor category matches while missing relations/negation. Compositional reasoning from spatially agnostic feedback is an explanatory hypothesis. Format rewards leave CoT semantics unvalidated; GRPO adds no separately trained implicit reward model. The repository's related work WISE uses arXiv 2604.02040, a distinct paper/identity from RISE.

**Tasks and benchmarks.** ReasonSeg and RefCOCO/+/g; RefCOCOg-trained and ImageNet ClsOnly versions remain separate.

**Relevant sections.** AAAI2026-38382 formal PDF: Sections 3–4, Equations 1–6; Section 5, Tables 1–6; 9-page main text.

## OpenEndedSeg: Benchmarking Open-ended Segmentation

2026 · publication_year · ICLR 2026 · Read version: ICLR2026-986125cd

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf) · [Code](https://github.com/BCV-Uniandes/open-ended_segmentation_benchmark) · [Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf) · [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/file/986125cd550dc80cbd9241410190f733-Paper-Conference.pdf)

**Task and protocol:** OpenEndedSeg organizes LAC through four cumulative lexical levels: exact, synonym, hyponym and meronym. A description subject maps preferentially to the GT class when a lexical relation exists; otherwise use the strongest relation, or background for an empty set. Record this GT-assisted step as evaluation access. On ADE20K/Cityscapes val, report levelwise PQ/mIoU/AP and curve area with matched mask sources and dictionary-generation versions. Pair OPAL/Osprey training data and region-mask access, separating description recognition from query-driven target-mask generation.

**Proceedings and version:** The OpenEndedSeg proceedings PDF first page states publication at ICLR 2026. Its 5-author order retains the accents in Cristina González, Santiago Rodríguez and Pablo Arbeláez; the exact publication month and day remain empty, and LAC and OPAL conditions retain the read formal version.

**Implementation scope:** LAC evaluates free-form descriptions at four cumulative lexical levels: exact match, synonym, hyponym and meronym. Evaluation mapping prioritizes the GT category when a lexical relation exists; otherwise it uses the strongest available relation, with an empty relation set mapped to background. Fix the vocabulary and levels, plot recognition metrics across the levels and aggregate curve area. Report mask quality, level-wise semantic scores and LAC area together, documenting GT participation in the evaluation mapping. OPAL uses description generation and region–text contrastive alignment as two forward-pass learning objectives; account for both training paths.

**Authors.** Cristina González; Santiago Rodríguez; Kevis-Kokitsi Maninis; Jordi Pont-Tuset; Pablo Arbeláez

**Dates.** Formal publication year: 2026

**Contribution.** Examines mapping free descriptions to closed-set classes, introduces lexical-alignment curves and improves OPAL region descriptions through contrastive training.

**Mechanism.** An LLM prebuilds cumulative exact/synonym/hyponym/meronym noun-to-class relations. Description subjects map to classes; unmatched nouns become background. If GT belongs to multiple candidate relations, GT has priority. Osprey-based OPAL uses one forward pass each for description CE and region/text contrastive learning.

**Models and foundations.** Osprey/CLIP mask-aware visual extraction with LLaMA-7B LoRA; descriptions/mapping operate on supplied segmentation regions.

**Training and supervision.** Uses Osprey-742K like original Osprey, on 4 × A100 80GB. The last 2 stages each run 4 epochs, maximum sequence 2048. Reported contrastive overhead is 1% training FLOPs with unchanged inference, excluding complete evaluation/dictionary-building API costs.

**Complete budget.** Human review covers 2800 Cityscapes region descriptions, particularly mapping disagreements. LAC is area under a curve with 4 uniformly positioned semantic levels, distinct from raw single-point PQ/mIoU/AP. Noun coverage and LLM table-building add costs.

**Controlled results.** Table 1 Osprey → OPAL LAC-PQ summary: ADE20K 46.6 ± 1.1 → 48.8 ± .6; Cityscapes 50.2 ± 1.0 → 52.8 ± .6. Table 2 OPAL Cityscapes GPT4/Gemini mapping PQ is 52.4/48.3: ranking persists with a 4.1-point absolute difference.

**Protocol and denominators.** GT-prioritized many-to-many mapping is an evaluation convention, unavailable for selecting the correct deployment class. Meronym matching can count part descriptions as whole-object classes; report strict-to-permissive levels separately. The 84.4% support on disagreement samples has that conditional denominator.

**Output interface.** Mask region → free description → hierarchical lexical mapping/curve evaluation.

**Comparative setting.** Treat as an evaluation study in the annual collection, separating label semantics, regional correctness and mapping tolerance.

**Conditions and limitations.** Mapping/vocabulary changes and GT-priority selection affect scores alongside visual masks. OPAL descriptions depend on supplied mask sources, unlike implicit-query-to-mask ReasonSeg. Small objects, absent targets and relational faithfulness require separate evaluation.

**Tasks and benchmarks.** ADE20K/Cityscapes open-description and cross-dataset evaluation; Osprey/OPAL outputs; noun-list coverage ablations.

**Relevant sections.** ICLR2026 formal 19-page PDF: Section 3 lexical mapping; Section 4 OPAL; Section 5, Tables 1–2/Figures 3–5; embedded Appendices A/B.

## WordsToPixels-Survey: From Words to Pixels: A Comprehensive Survey on Large Language Models in Visual Segmentation

2026 · publication_year · ACL 2026 · Read version: ACL2026-2155

[Paper](https://aclanthology.org/2026.acl-long.2155/) · [PDF](https://aclanthology.org/2026.acl-long.2155.pdf) · [Project](https://github.com/wyzjack/Awesome-LLM-Visual-Segmentation) · [Body](https://aclanthology.org/2026.acl-long.2155.pdf) · [Venue](https://aclanthology.org/2026.acl-long.2155/)

**Task and protocol:** WordsToPixels is survey navigation. Cross-read Table1 interface categories and Table2 technical matrices against original versions. Seg-Zero uses geometric box/point prompts with segmentation tools; retain SAM4MLLM actual Qwen-VL and point-prompt process from its body. Record overview SEG/training-paradigm fields separately from original implementations. Figure4 illustrates LISA/READ failures for small regions, irregular regions and spatial reasoning, retaining model versions and color legends. Match cross-paper results to their own training, splits and metrics; count appendix evaluation proposals separately from newly measured results.

**Proceedings and version:** The WordsToPixels proceedings PDF lists ACL 2026 long-paper pages 46447–46461 and 6 ordered authors. Its footer range 2026-07-02 to 2026-07-07 is recorded as conference dates; the individual publication day remains empty. This paper is survey navigation, with research-paper counts reviewed by actual scope.

**Authors.** Yizhou Wang; Mang Tik Chiu; Lingzhi Zhang; Xuan Shen; Sohrab Amirghodsi; Yun Fu

**Dates.** Formal publication year: 2026

**Contribution.** Reviews LLM segmentation along task goals, language/vision interfaces and information flow, discussing reasoning evaluation beyond pixel metrics.

**Mechanism.** Taxonomy covers reasoning, grounding/RES, open vocabulary, video and unified architectures. Tables 1/2 list interfaces/modules; Figure 1 separates sequential/parallel/hierarchical/adaptive integration, and Figure 2 maps task/technical axes. This is a survey framework.

**Models and foundations.** Reviews diverse LLM/MLLMs, visual backbones and mask interfaces, without a common newly trained backbone.

**Training and supervision.** Literature review without new training or independent reproduction of all models. Methods vary data, backbones, task fine-tuning and pixel supervision; actual training records determine zero-shot conditions.

**Complete budget.** No reevaluation under common GPU/resolution/call budgets. Qualitative architecture-complexity discussion differs from a unified speed experiment.

**Controlled results.** Table 5 Seg-Zero test 57.5/52.0 matches its original table. LISA 61.3/62.2 lacks unified fine-tuning/version conditions and remains separate from version-specific cards. Table 6 cross-method 7B/13B means of 55.5/63.0 gIoU vary architecture/data as well as scale.

**Protocol and denominators.** Appendix step consistency, IoU conditional on correct subanswers and constraint satisfaction are proposed metrics, separate from new completed benchmark results. Report denominators for conditional metrics.

**Output interface.** Survey framework: task taxonomy × integration patterns × information flow.

**Comparative setting.** Use as a second background survey for navigation, returning to original designated paper versions for numbers/interfaces and retaining aggregation discrepancies.

**Conditions and limitations.** Table 1 assigns Seg-Zero a special-token-embedding-to-mask-decoder interface, differing from its boxes/points. Table 2 labels training zero-shot and generically calls the decoder adaptive, requiring comparison against its actual training/interface. Imagewise/instance gIoU and class mIoU retain different denominators.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg, video referring and general segmentation resources; formal ACL Tables 4–7 review comparisons.

**Relevant sections.** ACL2026.long.2155 formal 15-page PDF: Sections 3/4, Tables 1–3/Figures 1/2; Sections 10/11, Tables 4–6; embedded Appendix B.

## R2-Seg: R2-Seg: Training-Free OOD Medical Tumor Segmentation via Anatomical Reasoning and Statistical Rejection

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-R2-Seg

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_R2-Seg_Training-Free_OOD_Medical_Tumor_Segmentation_via_Anatomical_Reasoning_and_CVPR_2026_paper.html)

**Task and protocol:** R2-Seg applies three rejection levels: maximum probability/ROI positive-pixel ratio/KS; candidate area/mean probability/organ coverage; and a case score of mean probability times square-root area. Ten datasets use patient-level80/20 splits, with1:1 positive/negative test slices; baseline training uses positive training slices, while adaptation accesses held-out test slices. With fixed thresholds, jointly report Dice, slice sensitivity/specificity and scan FROC across prevalence settings, retaining double-empty Dice and BH-test conditions.

**Authors.** Shuaike Shen; Ke Liu; Jiaqing Xie; Shangde Gao; Chunhua Shen; Ge Liu; Mireia Crispin-Ortuzar; Shangqi Gao

**Dates.** Formal publication year: 2026

**Contribution.** Plans anatomical-anchor ROIs with an LLM, then combines frozen BioMedParse, distribution tests and tiered gates to suppress out-of-domain tumor false positives.

**Mechanism.** Cancer-type text maps to anatomical organs and padding/scale rules; anchor-organ masks localize ROIs. Original/flipped predictions are max-fused and split into components. Normalized-intensity MMD permutation testing and BH screening combine with 3 gate levels using probability, occupancy, KS, area/organ coverage and case scores. Eq. 4 compares candidate and normal-organ ROI percentile-normalized intensities using unbiased MMD² with a Gaussian kernel. The permutation p-value is (count at least as large as observed+1)/(B+1); cap each group at 4k pixels and use median bandwidth. Apply BH to K candidates with p(i)≤ς·i/K. Candidates use threshold .4 and discard components under 50 px. Global gates check max probability, ROI positive fraction and KS; candidate gates check area, mean probability and organ overlap. The case score is maxk(P̄k√|Ck|). Spatial dependence and data-selected candidates affect permutation exchangeability.

**Models and foundations.** Frozen BioMedParse plus an LLM anatomical planner; the main text leaves the exact planner model/full prompts incompletely specified.

**Training and supervision.** No parameter updates. The 10 tumor datasets use patient-level 80/20 splits; baselines use training tumor slices, while R2 adapts on retained test slices. Main evaluation balances positive/negative slices 1:1, a different prevalence from clinical populations.

**Complete budget.** 3 TTA types across multiple ROIs/prompts plus permutation tests; at most 4k samples per class, complexity O(KB(m+n)^2). Complete latency/hardware/permutation counts are incompletely reported. Test compute remains despite frozen parameters.

**Controlled results.** Bladder BioMedParse Dice/sensitivity/specificity .069/1.0/0 → R2 .297/.335/.536; LoRA .578/.960/.456. Prostate Dice .047 → .465 with sensitivity 1 → .645. Breast specificity .030 → .728 accompanies sensitivity .998 → .412.

**Protocol and denominators.** Both-empty Dice equals 1, so negative-slice composition affects means. Any predicted pixel makes a slice positive; scan-level FROC is separate. Bladder Dice and several sensitivities remain below LoRA despite broad body improvement claims. BH guarantees depend on test/dependence assumptions and have a different scope from unconditional clinical false-positive guarantees. After Eq. 4 the smoothed permutation p is (count of statistics ≥ observed + 1)/(B+1), with minimum 1/(B+1). BH selects the largest rank i satisfying p(i)≤αi/K among K candidates. For the minimum p to cross the first-rank threshold, B+1≥K/α is necessary; rejection can also depend on later ranks. The main text does not fully specify B. FDR concerns the expected false-discovery proportion and does not directly give case-level false-positive rates. Section 3.2.3 subsamples each class to at most 4,000 pixel features and uses a median-heuristic Gaussian kernel bandwidth. Pixel spatial dependence and data-dependent candidate selection can challenge permutation exchangeability; BH alone does not establish valid p-values. Section 4.1 states additional tumor:normal slice ratios 1:2, 1:3 and 1:4 in the appendix; the 1:1 main protocol remains distinct.

**Output interface.** Text anatomical plan → organ ROI → frozen segmenter → statistical filtering/empty mask.

**Comparative setting.** Separate AG-VAS learned normal anchors. Before comparing MedSAM box conditioning, state who generates ROIs and the negative-sample fraction.

**Conditions and limitations.** Gates can reject true lesions. Compared with no gates, bladder sensitivity falls .540 → .335 and CA .770 → .762. Frozen weights coexist with changed rejection behavior; retained-task performance needs separate evaluation.

**Tasks and benchmarks.** 5 OOD MR tumor and 5 ID CT tumor datasets; AMOS22 CT/MR and M&Ms organ-retention evaluation; main-table results are slicewise.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–5, Tables 1–3 and Figures 4–5.

## CG-Reasoner: CG-Reasoner: Centroid-Guided Positional Reasoning Segmentation for Medical Imaging with a Robust Visual-Text Consistency Metric

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-CG-Reasoner

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.pdf) · [Code](https://github.com/lpmm2025/CG-Reasoner) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Polamreddy_CG-Reasoner_Centroid-Guided_Positional_Reasoning_Segmentation_for_Medical_Imaging_with_a_CVPR_2026_paper.html)

**Task and protocol:** CG-Reasoner T2C maps text to normalized2D coordinates supervised by GT-mask centroids in[-1,1], with top-left(-1,1) and bottom-right(1,-1). A frozen Sentence-BERT and trainable regression head use SmoothL1 pretraining for10 epochs, approximately10 minutes on one A100. Freeze T2C afterward and backpropagate spatial loss into the LoRA language branch. Separate text, pixel and spatial-loss weights; evaluate centroid agreement, PRScore and contour/multiple-instance coverage independently, retaining baseline-retraining and patient-split conditions.

**Proceedings and version:** The CVPR 2026 directory lists Lakshmikar Reddy Polamreddy and Ming Ma; the paper first page uses Lakshmikar R. Polamreddy and Ming Ma. The expanded directory form and abbreviated printed form are recorded separately.

**Authors.** Lakshmikar R. Polamreddy; Ming Ma

**Dates.** Formal publication year: 2026

**Contribution.** Maps textual locations to lesion centroids, jointly trains language/segmentation with spatial loss and introduces a three-part PRScore.

**Mechanism.** LLaVA-Med semantics condition an enhanced multiscale/channel ConvNeXt-Tiny and lightweight FiLM decoder. Frozen SBERT plus a regression head maps text to 2D centroids, pretrained with SmoothL1 then frozen. PRScore equally combines semantic similarity, textual-location similarity and predicted-text/mask-centroid consistency.

**Models and foundations.** LLaVA-Med with LoRA 16, enhanced ConvNeXt-Tiny and FiLM decoder; the final mask decoder is independent of SAM.

**Training and supervision.** Location QA/pixel supervision across 6 modalities, with CE, Dice/BCE and spatial losses. T2C trains 10 epochs on one A100 for approximately 10 min. Main training: 20 epochs/batch 4/AdamW 1e-4; validation selects approximately epoch 18.

**Complete budget.** Main training takes approximately 2 days on 2 × A100 80GB. The 51M count is the visual encoder, excluding the MLLM from that parameter figure. Complete inference latency/matched-budget tables are unreported.

**Controlled results.** Lung X-ray mDice/mIoU .977/.958. Polyp .716/.636 is below PRS .843/.791, and breast .765/.669 below PRS .817/.729. T2C changes breast PRScore .721 → .755 and skin .719 → .730.

**Protocol and denominators.** Brain MRI Dice .819 exceeds PRS .803 while IoU .731 is below .757, illustrating differing aggregate rankings. PRS baselines are retrained under the authors' setting, separate from original PRS recipes. Centroids omit multi-instance/contour information; PRScore is a proxy without direct reasoning-faithfulness labels. Equations 4–6 use ncos=(cos+1)/2, Sspatial=.5[ncos(pgt,ppred)+1−d(pgt,ppred)] and Svis=.5[ncos(ppred,m)+1−d(ppred,m)], with m the predicted-mask centroid. Ssem uses SBERT text embeddings; PRScore weights all three equally. T2C supervision uses [−1,1] coordinates, while the text describes distance on [0,1] coordinates. Raw 2D Euclidean distance can reach √2, so the stated score range requires a further normalization or clipping convention.

**Output interface.** Text → learned centroid proxy; semantic-conditioned FiLM → mask.

**Comparative setting.** Compare PRS-Med GT-location QA and SPIRE runtime feature feedback. Centroid supervision and feedback loops have different information flow; text–centroid consistency leaves boundary accuracy separate.

**Conditions and limitations.** The polyp gap is larger than the body's slight-decline description suggests. Sharing a learned centroid proxy between training/scoring can favor its geometry; external location/contour/human evaluation provides another test. Main-text patient separation/split details are incomplete, limiting clinical extrapolation.

**Tasks and benchmarks.** 6 PRS-Med-related modalities: breast ultrasound, brain MRI, lung CT, lung X-ray, polyp and skin; these are not all unseen-modality zero-shot settings.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Tables 1–6; two main-PDF tables on page 7.

## CoSMo3D: CoSMo3D: Open-World Promptable 3D Semantic Segmentation through LLM-Guided Canonical Spatial Modeling

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-CoSMo3D

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.pdf) · [Code](https://github.com/JinLi998/CoSMo3D) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Jin_CoSMo3D_Open-World_Promptable_3D_Semantic_Segmentation_through_LLM-Guided_Canonical_Spatial_CVPR_2026_paper.html)

**Task and protocol:** CoSMo3D builds cross-category canonical alignment from200 categories and approximately17K shapes. An LLM groups categories into19 clusters, then functional parts and discrete rotations establish common coordinates. Point/text contrastive learning weights part-boundary negatives and normalizes interior/boundary contributions by their weights. Compare canonical-map/box regularization separately from data curation. Use protocol-specific part naming, unseen-category and rotation tests, separating LLM-assisted data-semantic alignment from deployment-time stepwise reasoning. At pinned commit a068c0a2a8955899a4601f72e4f46837ce983f13, release training defaults to canonical-color weight 0.2 and bbox weight 5, dropping color for the last 30 epochs. The paper reports weights 1/10/3 and contrastive-only warm-up before adding regularizers. Keep release schedule and paper protocol separate. Selected training, model, data, box-loss and evaluation entries were inspected; weights, data and environment are separate. The canonical-color loss averages bidirectional Euclidean nearest-neighbor distances between predicted and target colors within parts containing at least two points, then averages valid parts per object and valid objects.

**Authors.** Li Jin; Weikai Chen; Yujie Wang; Yingda Yin; Zeyu Hu; Runze Zhang; Keyang Luo; Shengju Qian; Xin Wang; Xueying Qin

**Dates.** Formal publication year: 2026

**Contribution.** Uses LLM-assisted cross-category canonical-data alignment and shared geometric/language part representations to improve arbitrary-pose 3D part segmentation.

**Mechanism.** An LLM groups 200 classes into 19 groups, aligns functional directions within/across groups and supports PointTransformerV3/SigLIP part retrieval. Dedicated training-only canonical-map/box branches impose Chamfer distribution anchoring and box L1, alongside boundary hard-negative contrastive learning. Inference uses only the main branch. In Eq. 2, boundary points for negative labels receive weight 1+α, with α=0 for the positive label; normalize by the interior count plus weighted boundary count. Eq. 3 averages nearest-neighbor distances in both directions between predicted and target canonical part sets (L2 by default), avoiding pointwise correspondence for symmetries. Eq. 4 averages L1 over the six min/max XYZ box coordinates.

**Models and foundations.** PointTransformerV3 plus SigLIP-Base16-224, 768 dimensions. The LLM builds canonical supervision offline.

**Training and supervision.** 3Dcompat200 has approximately 17k shapes, normalized to unit boxes with 5,000 points. Contrastive learning converges before adding canonical map/box terms, weights 1/10/3. The main text names GPT generically, with model versions/manual-alignment details incompletely specified.

**Complete budget.** Reported per-shape time is .9 s versus PartSLIP++ approximately 2.5 min, excluding LLM data organization. GPU, complete epochs and training duration are incompletely reported in the main text.

**Controlled results.** Coarse canonical part-of-object: retrained Find3D 37.16 → 47.51; rotated 38.19 → 47.74. Full canonical progression: 36.89 → hard negatives 38.30 → map 41.71 → cross-data 43.34 → box 47.51. PartNet-E canonical single-word 17.19 is below PartSLIP++ 32.71.

**Protocol and denominators.** LLM data alignment and online language-chain reasoning are different roles. New data/model changes require the retrained Find3D control. Unseen classes differ from arbitrary compositional implicit queries; most main tests use part names.

**Output interface.** LLM-built canonical supervision → 3D point/text-similarity segmentation.

**Comparative setting.** Compare REALM scene agents and GeoCGA query parsing by separating offline semantic supervision, query planning and frozen geometry priors.

**Conditions and limitations.** Cross-category canonicalization assumes correspondences in function/direction. Materials and tiny parts retain domain gaps. Keep the PartNet-E single-word counterexample alongside aggregate state-of-the-art claims.

**Tasks and benchmarks.** 3Dcompat coarse/fine, ShapeNet-Part 16 classes and PartNet-E 45 classes; 4 protocols combine canonical/random rotation with single-word/part-of-object queries.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Tables 1–2.

## GeoCGA: Geometry-Aware Cross-Modal Graph Alignment for Referring Segmentation in 3D Gaussian Splatting

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-GeoCGA

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Tao_Geometry-Aware_Cross-Modal_Graph_Alignment_for_Referring_Segmentation_in_3D_Gaussian_CVPR_2026_paper.html)

**Task and protocol:** GeoCGA expands language into entity/spatial-relation graphs and builds3D scene graphs from Gaussian object clusters, aligning relational structure across modalities before pseudo-mask optimization. Account separately for CLIP text encoding, Grounded-SAM object candidates, reconstructed scenes and per-scene training. Match scenes, views, queries and object coverage for mIoU, retaining scene-specific changes and the25.0→30.2 improvement as20.8% relative/5.2 percentage points absolute. Separate illustrative BERT limitations from the actual CLIP encoder.

**Authors.** Yuwen Tao; Kanglei Zhou; Chang Li; Liyuan Wang

**Dates.** Formal publication year: 2026

**Contribution.** Parses spatial entity relations with an LLM, matches semantic and 3D-Gaussian object graphs and imposes cross-view geometric consistency.

**Mechanism.** GAPE expands queries into entity/relation triples, re-encoded by CLIP. Dr.Splat object clusters form kNN geometry graphs; edge-aware GNNs pass direction/distance information. Node similarity and relation matching train jointly, with squared cross-view response differences for consistency.

**Models and foundations.** Offline LLaMA3.1-8B expansion, CLIP-ViTB16, Dr.Splat and Gaussian graph modules.

**Training and supervision.** Per-scene 4 epochs/AdamW 1e-4 on one RTX5090; λgeo=.2, λrel=1 and temperature .07, following Ref-LERF pseudo-mask/OVS protocols. Scene-specific training remains required.

**Complete budget.** 128.48M parameters/25.28 GFLOPs count only trainable/graph-inference components, explicitly excluding the offline LLM. Full 3DGS construction, Dr.Splat and query-expansion latency is separate.

**Controlled results.** Ref-LERF ReferSplat 25.0 → 30.2 mIoU. LERF-OVS 52.6 → 55.6, with Figurines 64.1 → 63.1. 3DOVS 92.9 → 93.7, with bed 90.2 → 90.1/room 94.1 → 93.7. Ramen 28.3 → dual graphs 32.1.

**Protocol and denominators.** The reported +20.8% is relative change from 25 to 30.2, distinct from percentage points. CLIP is the practical language encoder; BERT appears as a general problem illustration. The 304M → 128M comparison excludes the 8B LLM from total-system accounting.

**Output interface.** Offline LLM relation parsing → text/geometry graph matching → Gaussian segmentation.

**Comparative setting.** Compare REALM runtime multiview/local optimization and ST4R temporal caching with separate scene fitting, text parsing and mask-query costs.

**Conditions and limitations.** Object discovery/clustering bounds candidate recall. Similar objects, long-range relations and multiregion targets remain difficult. Figure 6 recovers only 1 of 2 correct regions; individual scenes also delimit universal-gain claims.

**Tasks and benchmarks.** Ref-LERF, LERF-OVS and 3D-OVS, using query-view mean IoU; open-category and complex-referring tables remain separate.

**Relevant sections.** CVPR2026 official main PDF: Sections 5–6, Tables 1–6; Section 7 limitations.

## ST4R-Splat: ST4R-Splat: Spatio-Temporal Referring Segmentation in 4D Gaussian Splatting

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-ST4R-Splat

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.html)

**Task and protocol:** ST4R-Splat generates instance captions from DAM initial descriptions, object-contour highlighting/background processing and original RGB. State captions separately access whole-video summaries and local clips. Static identity embeddings, time-varying coordinate attention and instance-state caches serve distinct roles in per-scene4D fields. Evaluation covers6 scenes,26 objects,52 time-agnostic queries and8 time-sensitive queries. Separate temporal-score smoothing/thresholding, spatial masks and temporal-union-normalized vIoU, recording complete-video precomputed-state access.

**Authors.** Yuming Meng; Dong Wu; Hongbin Zha

**Dates.** Formal publication year: 2026

**Contribution.** Separates 4D instance identity from temporal state, using MLLM spatial/state descriptions to learn cross-time Gaussian referring fields.

**Mechanism.** Qwen3-VL-8B with DAM/red contours generates descriptions. Dynamic positions and text cross-attention enhance static Gaussian embeddings. Training combines mask BCE, object contrast and instance compactness/distinctness losses. State mapping uses precomputed per-instance/per-time text caches, with e5-mistral-7B similarity/smoothing/thresholds selecting active intervals.

**Models and foundations.** 4DGS, BERT spatial encoding, e5-mistral-7B temporal encoding and Unipixel/Grounded-SAM2 trajectories. MLLMs build supervision/caches.

**Training and supervision.** RGB reconstruction and semantic gradients are separated; semantics do not update reconstruction. Scene-specific fitting uses automatic instance masks/captions. Time caches represent observed states, distinct from a continuous dynamics model extrapolating future states.

**Complete budget.** Complete epochs, hardware and end-to-end scene/caption construction costs are unreported in the main text. Cache size grows with instances/times. Avoiding 2D state rendering per query leaves construction/storage costs separate.

**Controlled results.** Time-independent mIoU 77.67 versus ReferSplat 35.42/4DLangSplat 43.40. Time-dependent Acc/vIoU is 83.44/57.98 versus 52.24/12.14. Removing cross-attention gives 58.56, contrast 70.85 and instance loss 76.94.

**Protocol and denominators.** vIoU normalizes over the union of predicted/GT times, distinct from mean IoU over active frames. Novel-view 90.38 versus 51.92 is a special diagnostic supplying 4DLangSplat GT object masks, separate from full-pipeline main tables.

**Output interface.** Offline MLLM semantics → 4D identity field plus object/time state caches.

**Comparative setting.** Align PSG/TCoVP dynamic video predicates using separate object identity, query-satisfaction intervals and viewpoint visibility.

**Conditions and limitations.** The 8 temporal queries cover a small range. Precomputing states over full videos defines an offline observed-event setting. Omitted cached states limit query matching, and stable identities leave predicate timing as a separate endpoint.

**Tasks and benchmarks.** HyperNeRF extension: 6 scenes/26 objects, 52 time-independent queries plus 8 temporal queries, with the latter spanning only 4 scenes.

**Relevant sections.** CVPR2026 official main PDF: Sections 3.3–3.6; Section 4, Tables 1–2 and novel-view diagnostics.

## VIRST: VIRST: Video-Instructed Reasoning Assistant for SpatioTemporal Segmentation

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-VIRST

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Hong_VIRST_Video-Instructed_Reasoning_Assistant_for_SpatioTemporal_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** VIRST fuses segmentation-aware video features with ST tokens twice, enriching temporal/3D RoPE before generating mask prompts. MeViS val gives62.9 J&F with both fusions versus59.7/59.4 with single components. Dynamic anchors give62.9, first-frame57.9 and uniform3 sampling61.9; increasing nearby anchors from3 to8 gives62.9→63.2. Match whole-video sampling and visible-anchor access for propagation comparisons. ReVOS R measures hallucination robustness; report pixel J/F separately from R, retaining training sources, missing main-paper configurations and possible future-frame access.

**Authors.** Jihwan Hong; Jaeyoung Do

**Dates.** Formal publication year: 2026

**Contribution.** Combines whole-video semantics and local mask propagation through two spatiotemporal feature-fusion stages and dynamic multi-anchor memory.

**Mechanism.** ST tokens first cross-attend to downsampled SAM2 features, enter VideoChat, expand over time and fuse with 3D-RoPE features into framewise prompts. Uniform candidate anchors use the nearest 3 anchors' memory; non-anchors combine FIFO propagation. Training progresses through alignment, prediction from few images and propagation.

**Models and foundations.** VideoChat-Flash-7B/UMT visual encoder plus SAM2, newly trained STF and LoRA.

**Training and supervision.** Mixed image/video data include RefDAVIS, RefYTVOS, MeViS, ReVOS, LVVIS, the RefCOCO family, ReasonSeg, semantic/part data and VideoLLaVA instructions. These video datasets and ReasonSeg have training exposure.

**Complete budget.** 8 × H100 for approximately 3 days. Complete end-to-end inference FPS is unreported in the main text. A single VLM forward still accompanies framewise SAM2/memory processing. Anchor count ω=3 counts neighboring memories, distinct from total visible video frames.

**Controlled results.** ReVOS reasoning/overall/R is 66.1/68.4/21.8. MeViS is 62.9 versus first-anchor 57.9, CLIP 59.3 and fixed uniform-3 at 61.9. Increasing nearby anchors 3 → 8 changes 62.9 → 63.2. ReasonSeg 60.8 gIoU/65.0 cIoU is below InstructSeg 61.9/65.2.

**Protocol and denominators.** Training data, backbones and whole-video visibility differ from Refer-Agent/Streaming. R 21.8 is below RGA3 28.6, separating J&F accuracy from hallucination-rejection robustness.

**Output interface.** ST spatiotemporal tokens → framewise prompts plus dynamic-anchor/FIFO mask memory.

**Comparative setting.** Compare TrajSeg retention of all keyframes and Streaming causal-threshold recalls using anchor coverage, evidence visibility and complete budgets.

**Conditions and limitations.** Global sampling and nearest anchors can access future frames, defining an offline-context method. The main PDF delegates some training/speed details to a separate appendix, leaving those configurations outside the main-text specification.

**Tasks and benchmarks.** ReVOS, MeViS valid, RefYTVOS/RefDAVIS valid, image RefCOCO and ReasonSeg.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Tables 1–6.

## StreamingRVOS: Towards Streaming Referring Video Segmentation via Large Language Model

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-StreamingRVOS

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.pdf) · [Code](https://github.com/wkzhang636/StreamingRVOS) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Towards_Streaming_Referring_Video_Segmentation_via_Large_Language_Model_CVPR_2026_paper.html)

**Task and protocol:** StreamingRVOS inserts the previous SEG as INFO into the next MLLM input; first-frame INFO is an empty placeholder. OMCP jointly requires predicted mask-IoU confidence Pi>τ1 and adjacent-mask overlap Pc>τ2. A failed condition triggers regeneration of SEG from the current frame and context. Evaluate adjacent pixel overlap, semantic identity, motion magnitude and complete reinvocation counts separately. Preserve MeViS main-table1B/4B49.7/50.9 separately from valid_u ablations59.5/60.2, matching mask tools and training sources.

**Authors.** Wenkang Zhang; Kaicheng Yang; Xiang An; Qiang Li; Ziyong Feng; Wankou Yang; Jiankang Deng

**Dates.** Formal publication year: 2026

**Contribution.** Passes previous SEG semantics through INFO and recalls the MLLM on demand using mask confidence/adjacent-frame consistency.

**Mechanism.** SER encloses the last SEG embedding in context markers for the next MLLM call. SAM2 propagates first; predicted IoU and adjacent-mask IoU must both pass thresholds, otherwise SEG is regenerated. Two-stage mixed training and video fine-tuning on triggering cases address training/inference mismatch.

**Models and foundations.** InternVL2.5-1B/4B plus SAM2, LLM LoRA and frozen perception encoders.

**Training and supervision.** 8 × A800 80GB, lr 4e-5/context 8192. Video training uses 5-frame segments from RefYTVOS/MeViS/ReVOS/RefSAV plus image referring/GCG, excluding video QA without masks. Equations 6–7 combine autoregressive text CE, mask BCE and Dice, with all four loss coefficients set to 1. OMCP requires predicted IoU > τ1 and adjacent-mask IoU > τ2; otherwise the MLLM is re-invoked with contextual instruction. Thresholds τ1/τ2 are .7/.1 for 1B and .8/.2 for 4B.

**Complete budget.** 1B thresholds .7/.1 and 4B .8/.2. Dataset-level FPS includes variable MLLM recalls. For 1B, every-frame recall gives 3.4 FPS, every-5-frame 6.7 and OMCP 6.7; first-frame-only reaches 8.9 with lower accuracy.

**Controlled results.** Same-training 1B Sa2VA 75.2/52.4/57.8 → full 76.4/59.5/59.7 for DAVIS/MeViS valid_u/ReVOS referring. OMCP and every-5-frame recall both give 6.7 FPS, with DAVIS 76.4 versus 75.2. Three INFO embeddings give DAVIS 74.6 versus single INFO 75.0.

**Protocol and denominators.** Table 1 MeViS 49.7/50.9 and Table 4 valid_u 59.5/60.2 use different splits. Motion can reduce adjacent-mask overlap; a stable wrong identity can retain high overlap. Measure semantic correctness separately.

**Output interface.** Previous SEG → INFO → next-frame semantics; confidence/adjacent IoU triggers recall.

**Comparative setting.** Match temporal visibility before comparing accuracy/throughput with Refer-Agent whole-video selection and VIRST global semantics.

**Conditions and limitations.** Video fine-tuning changes 1B RefCOCO 80.7 → 80.3 and RefCOCO+ 75.4 → 75.0. Longer memory has configuration-dependent returns. Online frame access and queries depending on future events require separate task definitions; future-event prediction is outside the evidence.

**Tasks and benchmarks.** RefDAVIS17, RefYTVOS, MeViS and ReVOS referring. Separate MeViS valid/valid_u; the main results exclude ReVOS reasoning.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Tables 1–6 and Section 4.3.

## SPOT: SPOT: Spatiotemporal Prompt Optimization for Motion-Stabilized MLLM-Guided Video Segmentation

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-SPOT

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_SPOT_Spatiotemporal_Prompt_Optimization_for_Motion-Stabilized_MLLM-Guided_Video_Segmentation_CVPR_2026_paper.html)

**Task and protocol:** SPOT constructs its Brownian-bridge mean by linear interpolation between training-segment endpoint GT-mask centroids. Equation3 sums interior frames, averaging all K prompt points by1/K with denominator max(αt(1−αt),ε). This constrains positive/negative points jointly toward the center trajectory; point BCE separately supervises foreground/background labels and SmoothL1 supervises boxes. Separate training GT endpoints, complete video supervision and prediction-time access. Retain Ts=8,λbb=0.1,λtext=0.5 and σ²=1 by version, evaluating motion and object-boundary conditions separately.

**Authors.** Jiayi Fan; Zheyun Qin; Xiaoming Xi; Xiushan Nie; Yilong Yin

**Dates.** Formal publication year: 2026

**Contribution.** Uses GT endpoints to construct a Brownian-bridge prompt-trajectory constraint, adapting an MLLM with box/point-label supervision and frozen framewise SAM.

**Mechanism.** Two dialogue rounds first predict boxes, then classify foreground/background on a 5 × 5 in-box grid. Bridge loss attracts points toward linear means between GT first/last centroids, with higher endpoint weights. Box SmoothL1, point-label BCE and text CE train jointly. Inference uses neither GT endpoints nor test-time optimization. Equation 3 sums over interior frames and averages all K point errors ||P_tk−μ_t||²/max(α_t(1−α_t),ε), with α=(t−t0)/(Ts−1) and μ interpolated between GT endpoint centroids. The text first defines a foreground centroid, but the equation constrains all points. Equations 5–7 round and clip coordinates to the image and take BCE targets from the GT mask.

**Models and foundations.** Main implementation Qwen-VL-7B-Chat with LoRA and EfficientViT-XL1-SAM. A reported 13B setting has an incompletely specified backbone recipe in the main text.

**Training and supervision.** Video segments Ts=8, λbb=.1/λtext=.5 and σ²=1. Training boxes/centroids/point labels derive from video masks. Video supervision remains despite the no-video-pretraining description; complete splits/epochs/hardware are incompletely specified.

**Complete budget.** Two MLLM rounds plus SAM per frame. Complete system latency/GPU costs are unreported in the main text. SAM stays frozen while the full system receives training.

**Controlled results.** 7B RefYTVOS is 70.5 J&F, versus no bridge 65.2/no quality 62.7/no text 67.8; constant weights give 68.7 and endpoints only 67.3. For 13B, ReVOS reasoning/overall is 48.0/54.8; A2D overall 82.2 belongs to 7B. Table 1 J&F on RefYouTubeVOS/RefDAVIS17/MeViS is 70.5/76.0/50.0 for 7B and 71.8/77.2/51.2 for 13B. Tables 2–3 report 7B IoUOverall 82.2/75.0 on A2D/JHMDB. Table 4 ReVOS overall J&F is 52.7/54.8 and R is 16.5/18.0 for 7B/13B. Compare model scales and metrics separately.

**Protocol and denominators.** GT bridge endpoints are training-only. A common center trajectory for all points, including background, differs from SAM's positive/negative prompting roles. The authors assume monotonic IoU with more points; general empirical/theoretical support for black-box SAM is unspecified.

**Output interface.** Textual boxes/point labels → frozen SAM; training constrains cross-frame trajectories.

**Comparative setting.** Distinguish VIRST learned spatiotemporal tokens and Streaming runtime detection: smoothness priors, visible evidence and correction triggers address different errors.

**Conditions and limitations.** Linear center paths may mismatch sharp turns, occlusion and deformation; Ts=16–32 lowers performance. The SAM2 comparison changes loss/model together, leaving prompt-only temporal attribution open. ReVOS R measures hallucination robustness, separate from pure temporal stability.

**Tasks and benchmarks.** RefYTVOS, RefDAVIS17 and MeViS; A2D/JHMDB sentences; ReVOS referring/reasoning reported separately.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Equations 1–10 and Tables 1–7.

## FCLM: Hugging Visual Prompt and Segmentation Tokens: Consistency Learning for Fine-Grained Visual Understanding in MLLMs

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-Hugging

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Hugging_Visual_Prompt_and_Segmentation_Tokens_Consistency_Learning_for_Fine-Grained_CVPR_2026_paper.html)

**Task and protocol:** FCLM extracts mask/position tokens through crop-SAM, full-image pixel attention and global-semantic deformable attention, then reconstructs region masks from position tokens. Stage two reverses DAM detailed descriptions into DL-RES, freezes region extraction/decoding, and updates the LLM using same-region position tokens as cosine pseudo-targets for SEG. Training uses8 H20 GPUs with stage learning rates2e-5/1e-5. Separate GT-region training pairs, inference-grounding inputs and DL-RES data permissions. Preserve the general1−cos range[0,2] separately from the paper[0,1] statement.

**Authors.** Jing Yang; Sen Yang; Boqiang Duan; Ming Dai; Wei Zhang; Xiao Tan; Kunbin Chen; Wei He; Jingdong Wang; Hanli Wang

**Dates.** Formal publication year: 2026

**Contribution.** Aligns visual-region position tokens and output SEG through two-stage self-reconstruction/latent consistency, jointly supporting captioning and grounding.

**Mechanism.** A hybrid region extractor combines local-crop SAM, whole-image pixel attention and global-semantic deformable attention into mask/position tokens. First, position tokens reconstruct input masks. Stage 2 freezes the extractor/decoder and uses the same region's position token as a cosine pseudo-target for SEG.

**Models and foundations.** Qwen2.5-VL-3B/7B plus SAM pixel encoder/decoder and a hybrid region extractor.

**Training and supervision.** Stage 1 trains all modules across tasks; stage 2 updates only the LLM. DAM detailed descriptions are reversed into DL-RES pairs. Stage 1 includes ReasonSeg/MUSE, RefCOCO, GLaMM, Osprey and VG, giving those tasks training exposure.

**Complete budget.** 8 × H20; stage learning rates 2e-5/1e-5, Dice/BCE weights 1/2. Unified epochs/duration/FPS are incompletely reported. Region tokens/crops add costs beyond the 3B language-model count.

**Controlled results.** 3B DL-RES baseline 61.4 gIoU/76.2 cIoU → cosine 66.1/80.3; KL gives 65.6/79.3 and MSE 64.7/77.9. 7B ReasonSeg is 64.1/62.5 and MUSE test 51.5/57.4. Stage-2 dual loss gives 63.4 gIoU versus latent-only 65.8.

**Protocol and denominators.** DL-RES long descriptions differ in difficulty/splits from original RES. Position pseudo-targets come from GT-region training inputs; inference grounding has no such GT-mask requirement. The theoretical 1−cos range is [0,2]; the main-text [0,1] statement lacks a specified extra constraint.

**Output interface.** Input-region position token ⇄ output SEG; shared pixel-decoder supervision.

**Comparative setting.** Compare LENS-Keypoints frozen-feature heads and SCoSeg semantic/geometric branches by alignment location, trainable scope and independent capability retention.

**Conditions and limitations.** Continuing self-reconstruction can destabilize pseudo-targets. Fine-grained image-task gains leave original general-MLLM retention open; independent general VQA retention experiments are absent from the main text. Video extension is outside the study.

**Tasks and benchmarks.** RefCOCO/+/g, ReasonSeg val, MUSE, DLC-Bench generated/manually revised DL-RES, LVIS/PACO ROC and GCG.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, Tables 1–6, especially 6c/d.

## OVCOS-Binding: Training-Free Open-Vocabulary Camouflaged Object Segmentation via Fine-Grained Object Binding and Adaptive Hybrid Prompt

2026 · publication_year · CVPR 2026 · Read version: CVPR2026-OVCamo

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.pdf) · [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.pdf) · [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Ren_Training-Free_Open-Vocabulary_Camouflaged_Object_Segmentation_via_Fine-Grained_Object_Binding_and_CVPR_2026_paper.html)

**Task and protocol:** OVCOS-Binding is open-vocabulary camouflaged-object navigation. Offline object/background descriptions feed CLIP probes and patch-semantic binding. Entropy ranking selects high-entropy foreground and low-entropy background prototypes, with α=γ=0.3. Top10% patches select categories; threshold τm=0.8 produces foreground/background points, deduplicated and sent with box prompts to SAM. Account separately for description generation, semantic ranking, candidate points and SAM. Record class vocabularies, image visibility and description-cache granularity by actual setting, separating cIoU from explicit reasoning evaluation.

**Authors.** Peng Ren; Cheng Jiang; Chuande Yang; Fuming Sun; Tian Bai

**Dates.** Formal publication year: 2026

**Contribution.** Binds SAM prompts to offline MLLM descriptions and CLIP region statistics for open-vocabulary camouflaged objects.

**Mechanism.** LLaVA1.5-7B generates object/background descriptions offline; CLIP ViT-L/14 scores patch–probe similarity. Equation 3 averages object and background description scores separately. The K highest/lowest category-softmax entropy patches form foreground/background visual prototypes. Equations 9–11 combine foreground and text prototypes with α=.3, remove the background-direction projection from text, then fuse with γ=.3. Mean top-10% patch scores select categories; threshold .8 generates candidate points. Deduplicated points and a box expanded by .1 guide SAM ViT-H.

**Models and foundations.** Frozen LLaVA1.5-7B, CLIP ViT-L/14 and SAM ViT-H; the training-free pipeline retains pretrained models and offline descriptions.

**Training and supervision.** No task-parameter training; alpha/gamma are both 0.3. Description, ranking, foreground/background prototypes and box/point combinations form a hand-designed pipeline.

**Complete budget.** A40, 336²; reported 30.2 FPS/8.26 GB excludes offline 7B description generation. These numbers cover only part of system throughput/memory.

**Controlled results.** cIoU .371 exceeds ResCLIP .144 but is below supervised SuCLIP .540. Removing LLaVA gives .333, boxes .346 and points .321.

**Protocol and denominators.** Count description generation, CLIP ranking and SAM separately. cIoU measures output quality; extra mathematical guarantees for ranking require separate evidence.

**Output interface.** Offline text descriptions → CLIP ranks/prototypes → points/boxes → frozen SAM, a distinct interface from native mask tokens.

**Comparative setting.** Compare GRTO open-vocabulary/camouflage tasks using supervision/tool conditions: this uses frozen components with hand-designed prompts, while GRTO optimizes policies/tools with labels.

**Conditions and limitations.** Pretrained frozen components retain compute costs. Initial camouflage semantics and candidate prompts constrain outputs. Per-class description caching and full end-to-end resources are incompletely specified.

**Tasks and benchmarks.** OVCamo open-vocabulary camouflage evaluation; report cIoU and structural/pixel metrics with supervised and training-free controls separately.

**Relevant sections.** CVPR2026 official main PDF: Sections 3–4, pp. 4–8; Equation 4 and main performance/module ablations.
