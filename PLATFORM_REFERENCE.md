# PrefJudge platform reference

**Team Overfit Happens · CSC 2701 · December 1, 2026 presentation**

This is the technical reference for the **Phase 4 release verified on November 29, 2026**. It records the implementation, measurements, operating commands, and evidence behind the presentation in one place. Use the [speaker script](PRESENTATION_SCRIPT.md) for narration, the [Q&A guide](PRESENTATION_QA.md) for prepared answers, and the [presenter runbook](PRESENTATION_RUNBOOK.md) for stage cues.

## Find a fact

| Question | Section |
| --- | --- |
| What is the platform and which model shipped? | [Release at a glance](#release-at-a-glance) |
| What can a visitor do, and what does the server do? | [Product and request paths](#product-and-request-paths) |
| What is stored, collected, or exported? | [Data, feedback, and privacy](#data-feedback-and-privacy) |
| Which dataset, parameters, and checkpoint were used? | [Training and the v3 diagnosis](#training-and-the-v3-diagnosis) |
| How much did v4 improve, and how was it tested? | [Evaluation and interpretation](#evaluation-and-interpretation) |
| What exactly did MLflow track and deploy? | [Tracking, registry, and rollback](#tracking-registry-and-rollback) |
| What does monitoring measure? | [Monitoring and retraining readiness](#monitoring-and-retraining-readiness) |
| How do we run it, share it, and recover from failures? | [Host operations and remote sharing](#host-operations-and-remote-sharing) |
| What should presenters show and say? | [Presentation crosswalk](#presentation-crosswalk) |
| Where are the code, source reports, charts, and receipts? | [Source and evidence map](#source-and-evidence-map) |

## Release at a glance

| Item | Verified value |
| --- | --- |
| Product | PrefJudge, a three-way predictor of human preferences between two answers to the same prompt |
| Output order | `model_a`, `model_b`, `tie` |
| Serving model | Frozen `Qwen/Qwen3-4B` backbone, trainable LoRA adapters and three-class head |
| Deployed candidate | Phase 4 Rank 1, checkpoint **2800**, adapter/head digest **`7cf4c979aa74`** |
| Model registry | `llm-preference-judge` version **4** held **`@champion`** and **`@demo`** at release verification |
| Prior champion | Ken’s version **3**, digest `539a514cbece`, tested rollback target |
| Headline result | **1.0966 → 0.9108** test log loss, about **17% lower**, on the same **5,834** Arena pairs with swap averaging |
| Other test results | Accuracy **35.31% → 56.51%**, macro F1 **0.2629 → 0.5527**, tie recall **0% → 37.9%** |
| Verified host | Windows workstation, NVIDIA RTX 4080 SUPER with 16 GB VRAM |
| Interfaces | Local FastAPI website, native local MLflow, optional access-code Cloudflare share |
| Release revision | `a52e1cb1c364b1f6cc0f32d3b3c424acbf11d2f4`, local tag `phase4-production-20261129` |

The outcome is agreement with recorded Arena votes. Voters can reasonably disagree, and class probabilities describe estimated preferences. Factual correctness, safety, and performance on new populations each need their own evidence. The table describes the verified release. For current runtime state, check the host’s status and registry. [Held-out figure](diagrams/image.webp) · [Live deck](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#welcome)

## Product and request paths

| Surface | User workflow | Main routes |
| --- | --- | --- |
| Tab 1A · Manual comparison | Paste a prompt and two answers or load an example. Score once or enable answer-order swapping. Reveal displays the result already computed. | `POST /api/predict`, `GET /api/examples` |
| Tab 1B · Live comparison | Pick two supported answer generators. Generate replies via OpenRouter and optionally score the pair with the local judge. | `POST /api/live-compare` |
| Tab 2 · Blind preference collection | Consent, read anonymous answers, submit a vote, then see the model identities. A participant can also skip. | `GET /api/collect/prompts`, `POST /api/collect/generate`, `POST /api/collect/vote` |
| Tab 3 · MLOps and monitoring | Inspect active-model provenance, offline evaluation, telemetry, drift, collection progress, and the experiment board. | `GET /api/status`, `GET /api/monitoring` |
| MLflow | Browse experiments, run parameters and curves, registered bundles, model versions, and alias targets. | Local port `5000`. The remote reviewer view is read-only. |

**Manual request.** FastAPI validates `prompt`, `response_a`, `response_b`, and the `tta_swap` flag. The input supports a single turn or aligned lists for multiple turns. The pair is encoded with the saved template and tokenizer. Qwen pools the last non-padding token and the model’s classifier outputs three logits. The engine applies the bundle’s temperature and softmax. With TTA enabled, it scores both input orders, swaps A/B probabilities back for the reversed pass, and averages the probability vectors. The tie component stays in place.

**Live request.** The frontend sends the prompt and two model IDs. FastAPI checks the provider allowlist and forwards both generation requests through OpenRouter. Two successful replies enable optional local scoring. One successful reply can be shown as a partial result without a judge verdict. The generators in the classroom example are **GPT-6.2 Sol** and **Claude Opus 5.5**. **Qwen3-4B is the judge.** The premium demo pair belongs to Live Compare. Blind collection uses a separate pool.

**Serving stack.** PowerShell manages the local MLflow server and a FastAPI/Uvicorn worker. PyTorch runs the judge on CUDA. The browser UI is served by the app. A shared GPU lock coordinates training and serving on the same device. With the web app and provider available, external generation and blind voting can operate while local scoring is unavailable. [Live request diagram](LLM-Preference-Judge-Deck.html#request-path)

## Data, feedback, and privacy

| Data or state | Where it belongs | Meaning |
| --- | --- | --- |
| Arena input | `data/arena55k-v0/` in the training workspace | Versioned Parquet dataset with manifest, splits, schema, and hashes |
| Prediction telemetry | `state/telemetry/predictions.db` | Derived fields such as duration, lengths, probabilities, version, and truncation, with raw prompts and answers excluded |
| Consented ballots | `state/collection/preferences.db` | Separate store for the consented blind comparison, ballot, and provenance |
| Provider usage | `state/openrouter/usage.db` | OpenRouter request and spend ledger |
| Experiment and registry | `state/mlflow/mlflow.db` plus managed artifacts | Run metadata, histories, bundles, aliases, and lineage |
| Release evaluation and drift | `state/eval/7cf4c979aa74/` | Active-digest evaluation summaries and reference predictions |

- **Dataset contract.** Examples have a unique ID, prompt and paired answers, canonical label, source, split, and group ID. Related or linked prompts stay together. The dataset fingerprint derives from the versioned files. Exported data needs the same schema checks and split hygiene before training.
- **Blind ballot.** A voter consents before generation. The UI withholds provider identity until a ballot is submitted and keeps judge scores out of the voting flow. Available choices include A, B, tie, both bad, and skip. Both bad maps to `tie` for the three-way learning task, with `label_raw` preserving the original choice. Demo ballots can be marked as engineering tests.
- **Export.** The normal operator export writes genuine consented completed ballots to versioned Parquet plus a manifest. Exclusions include test votes and skipped, pending, failed, or deleted comparisons. The team can review quality and consent, validate the schema and group boundaries, and then decide whether to train. **Phase 4 trained on Arena data.** Newly collected votes are a source for future reviewed runs.
- **Provider boundary.** In Live Compare and blind generation, the applicable prompt goes to OpenRouter and the selected answer providers. The local judge and native MLflow remain on the host. The optional remote reviewer proxy restricts MLflow to allowed reads and artifacts. Remote access codes, API keys, and individual ballots belong in private operational channels.

[Data contract](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/data-schema.md) · [Collection and deployment handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-handoff.md)

## Training and the v3 diagnosis

### Dataset and recipe

| Split | Comparisons | Prompt groups | Role |
| --- | ---: | ---: | --- |
| Train | 45,847 | 40,174 | Weight updates in the full epoch |
| Validation | 5,796 | 5,155 | Development, checkpoint selection and calibration, and broader validation replay |
| Test | 5,834 | 5,066 | Final paired evaluation after the Phase 4 candidate was fixed |
| Total | **57,477** | **50,395** | Arena55k v0 |

Dataset fingerprint `a1381540a7e727ee78fd189a1d3bd72255248b959ecbf9208f12666cf2179591`. Checks found unique example IDs and disjoint prompt groups. Overall class counts were A 20,064, B 19,652, and tie 17,761. The fixed 1,024-row selection cohort had 988 prompt groups.

| Phase 4 setting | Value |
| --- | --- |
| Base and revision | `Qwen/Qwen3-4B` at `1cfa9a7208912126459214e8b04321603b3df60c` |
| Fine-tuning | Frozen backbone, PEFT LoRA in sequence classification mode, zero-initialized trainable `score` head |
| LoRA | Rank 64, alpha 16, scaling `alpha / r = 0.25`. Adapter remains unmerged. |
| Optimization | AdamW, learning rate `1.5e-4`, 5% warmup, cosine schedule, effective batch size 16 |
| Precision and format | BF16 base with FP32 trainable parameters, v2 template, balanced 1,024-token budget |
| Reproducibility | Seed 42, length-grouped sampling, deterministic training swaps on 22,895 of 45,847 rows |
| Extent and runtime | One epoch, 2,866 optimizer steps, 297.995 minutes including setup and evaluations |
| Selection | Step 2,800 after 44,800 rows. Best uncalibrated single-pass loss on the validation selection cohort was 0.886745. Step 2,866 was retained as the final optimizer checkpoint. |
| Calibration | One positive scalar estimated on validation. Saved v4 temperature `1.0147526`, v3 temperature `1.0306823`. |

### Failure and recovery

1. **Deployed v3 collapsed toward a nearly uniform distribution.** Its internal representations were almost identical between very different pairs in the diagnostic probe. It never chose tie on the final test. Its probabilities were often close enough for small class-score differences to determine the top label.
2. **B2 reproduced the pattern on a smaller run.** Rank 64 and alpha 128 give scale 2.0. At step 25, mean pooled-representation cosine similarity reached 0.9956 and the maximum class-logit standard deviation was 0.0053. A collapse guard stopped the run at step 50. B2 validation TTA log loss was 1.0990. Its near-uniform distribution usually had a small edge for tie, so B2’s top-label pattern differed from saved v3’s.
3. **B4 used the same 4,800 training and 1,024 validation rows as B2.** It kept rank 64, lowered alpha to 16, raised learning rate to `1.5e-4`, and used a zero-initialized head. B4 scored 0.9768 validation log loss with TTA. The experiments support a configuration-related collapse and the combined B4 recipe. Their design leaves the separate effects of scaling, rank, learning rate, and other settings incompletely isolated.
4. **Rank 1 started from the pinned base with B4’s recipe and the full-data schedule.** On the matched 1,024 validation rows its TTA log loss was 0.8894 versus 0.9768 for B4. On all 5,796 validation rows it was 0.9096 versus 0.9806 for B4. Outside the selection groups, it was 0.9166 versus 0.9817 on 4,467 rows. These are validation results. The headline test result comes from the frozen candidate replay below.

[Stage B experiment report](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/6cc433fa06114652cd4958754df4894dd60235cb/docs/model-improvement-exploration.md) · [Training appendix](LLM-Preference-Judge-Deck.html#training-detail) · [Chatbot Arena paper](https://arxiv.org/abs/2403.04132)

## Evaluation and interpretation

The v3 and v4 test runs used the same ordered example IDs, labels, prompt groups, and verified token IDs for both answer orders. They shared the tokenizer, v2 template, 1,024-token cap, CUDA BF16 mode, batch size 8, and A/B/tie mapping. V3’s normal 2,048-token cap differs from the matched evaluation cap. Both saved validation temperatures were frozen. Earlier project work had evaluated v3 on this split. The Phase 4 candidate used train and validation for development, then ran its final held-out comparison after its weights and selection were fixed.

| Test metric | v3 single | v4 single | v3 TTA | v4 TTA |
| --- | ---: | ---: | ---: | ---: |
| Multiclass log loss ↓ | 1.0966 | 0.9207 | 1.0966 | **0.9108** |
| Accuracy ↑ | 35.12% | 56.39% | 35.31% | **56.51%** |
| Macro F1 ↑ | 0.1733 | 0.5522 | 0.2629 | **0.5527** |
| Tie precision ↑ | 0.0%* | 54.6% | 0.0%* | 53.5% |
| Tie recall ↑ | 0.0% | 38.5% | 0.0% | 37.9% |
| Tie AUROC ↑ | 0.5164 | 0.7061 | 0.5284 | **0.7117** |
| Multiclass Brier score ↓ | 0.6654 | 0.5446 | 0.6654 | **0.5383** |
| Expected calibration error ↓ | 0.0049 | 0.0219 | 0.0095 | 0.0177 |
| Mean confidence | 34.6% | 58.1% | 34.4% | 57.6% |

\* The report records zero tie precision for v3 because there were zero predicted ties.

- **Baseline and uncertainty.** Uniform log loss is `ln(3) ≈ 1.098612` nats. The empirical training-prior baseline was 1.096604. The paired calibrated TTA gain was **0.185886 nats** in v4’s favor. A 95% prompt-group bootstrap interval puts the gain at **0.171017 to 0.200909 nats**. The relative gain is about 17%, presented as 16.9% on the slides. At a shared temperature of 1, the TTA losses were **1.096609 vs. 0.910957**.
- **Metric meanings.** Log loss averages `-ln(p_human_label)`, so confidence on wrong predictions is costly. Accuracy counts top-label matches. Macro F1 weights each class equally. Tie AUROC measures ranking quality for tie versus other classes. ECE checks confidence against accuracy in bins. V3’s low ECE accompanies near-uniform confidence. V4’s log loss, Brier score, and tie AUROC show more useful discrimination.
- **Confusion matrices with TTA.** Rows are actual human labels, columns are predictions, both in A/B/tie order. V3 rows are `[1489, 534, 0]`, `[1478, 571, 0]`, `[1233, 529, 0]`. V4 rows are `[1292, 445, 286]`, `[418, 1338, 293]`, `[552, 543, 667]`. V4 matched 3,297 votes versus 2,060 and recovered 667 of 1,762 human-labeled ties. It also made 579 false tie calls. V4’s A recall fell from about 74% to 64%, with substantial gains in B and tie recall.
- **Latency.** One local v4 smoke-test prompt took about 58 ms single-pass and 105 ms TTA. The v3 comparison on that prompt was 58 ms and 115 ms. These are illustrative judge-only timings. The test replay took about 540 seconds per pass per model after load and peaked at about 8,770 MiB allocated by PyTorch. User-facing live comparison also includes provider and network latency.
- **Scope.** One dataset and one Phase 4 training seed support the reported Arena result. Long inputs may be truncated and ties remain hard. New model families, languages, tasks, and input lengths need fresh labels and slice evaluation. Swap averaging guarantees order symmetry after remapping, with test accuracy and log-loss effects that can vary by cohort.

[Confusion matrices and reliability figure](diagrams/image.webp) · [Evaluation appendix](LLM-Preference-Judge-Deck.html#evaluation-detail)

## Tracking, registry, and rollback

1. The Phase 4 training process logged during training to an isolated MLflow SQLite store, `runs/phase4/mlflow.db`. Source run ID `9301660942fd42a1a12d1c57f791990c`. The run recorded the resolved configuration, data provenance, training and validation metrics, learning curves, and bundle metadata. The training pipeline launched the job. MLflow tracked it.
2. After evaluation, the observed run was imported into production experiment **`llm-preference`** (ID **1**) as run **`phase4-rank1-b4-full`**, ID **`71ad509194db40deb7edd88eb463e52f`**. The import checked recorded parameters, metric history, and copied artifact hashes. The held-out report and the registered bundle are linked to this run.
3. The selected bundle contains the adapter/head, tokenizer, prompt template, calibration and inference metadata, and a reference to the pinned base. Registered model **`llm-preference-judge`** got version **4**. Operators promoted it after evaluation and local CUDA checks. Startup resolves **`@champion`** to a versioned bundle. **`@demo`** also targeted v4 at release verification.
4. Earlier model versions were retained. The rehearsal moved both aliases to v3, confirmed CUDA inference, then restored and verified v4. The accepted legacy v3 record has unknown Git provenance and requires the documented audited override for rollback. Alias changes and service restart are operator actions. Use the read-only registry display during class.
5. The release backup was verified against 118 files and SQLite integrity checks. The production release has a frozen source tag and a local release manifest. The accepted pre-Phase-4 platform tag and pre-promotion backup are also retained.

**Independent deployment.** A teammate can run fixture mode on CPU or use the production adapter with the pinned Qwen base on an appropriate machine. Fixture mode is synthetic and visibly identified. Collection-only mode exercises provider generation and voting with the teammate’s own key. Real CUDA and explicit real CPU are separate options. The portable v4 archive is **`prefjudge-phase4-7cf4c979aa74.zip`** (about 540 MB), SHA-256 **`f70107f6388437c397dc368632ecdce5a19086b92274cc938f09bb48ba954787`**. Obtain it through the team’s file-sharing channel. The base is cached separately. A clean teammate checkout uses its own state and credentials.

[Registry appendix](LLM-Preference-Judge-Deck.html#training-detail) · [Phase 3 platform and independent deployment handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-handoff.md)

## Monitoring and retraining readiness

| Signal | What to infer |
| --- | --- |
| Health, loaded tier, device, digest, registry version | Whether the expected release is actually serving |
| Request counts, errors, and latency | Service behavior and capacity signals |
| Confidence, predicted class mix, token and character lengths, truncation | Possible changes in the input or prediction distribution |
| Offline validation and test metrics, calibration, confusion matrices | Recorded performance against labeled evaluation data |
| Genuine vote counts and export status | Evidence available for human review before another training cycle |

The monitoring API resolves evaluation assets using the served model’s digest. Live single-pass and TTA comparisons use separate matching validation reference distributions. The held-out replay uses the full validation TTA reference. Drift checks compare enough data to a reference, normally at least **30** samples per side. The implementation includes frequency and quantile comparisons such as PSI and class-mix divergence. Drift alerts indicate a distribution change worth examining. Fresh labels are needed to measure a change in agreement. The retraining readiness check inspects inputs such as data, GPU availability, champion state, and vote counts. It reports readiness to an operator.

## Host operations and remote sharing

Run these on the configured Windows host from the **`llm-preference-mlops`** checkout. The production branch is `integration/phase4-model-promotion`. The local website is at [port 8000](http://127.0.0.1:8000/) and native MLflow is at [port 5000](http://127.0.0.1:5000/).

```powershell
.\scripts\start.ps1
.\scripts\status.ps1
```

With the owner’s share window approved, this starts the session-gated app and read-only MLflow links with remote live generation and blind voting. An enabled local OpenRouter key is also required for provider calls.

```powershell
.\scripts\share.ps1 -Action preflight -SessionGate -IncludeMLflow
.\scripts\share.ps1 -Action start -SessionGate -IncludeMLflow -AllowPaidRoutes
.\scripts\share.ps1 -Action status
```

- **Preflight** verifies the installed pinned connector’s SHA-256, confirms the upstream listeners are loopback-only, and checks that the requested adapter ports `8001` and `5001` are free. The share command opens the tunnels and verifies access guards before publishing links.
- **Session** lasts four hours from browser sign-in. While the same share is still running, sign in again with the same code. A share restart issues fresh URLs and codes. The app and MLflow use separate sessions.
- **Paid routes** enable remote Live Compare and blind generation/voting. A remote “disabled in server configuration” message can come from missing `-AllowPaidRoutes` even when local status reports OpenRouter ready. Changing this flag means restarting the share. Provider calls spend from the configured key. The model allowlist is in `configs/openrouter_models.json`.
- **Examples** include five curated examples by default. The five Arena held-out examples are an optional share setting, `PREFJUDGE_PQT_ALLOW_ARENA_EXAMPLES=1`, enabled through a validated dedicated `-EnvFile`.
- **Connector failure** before a verified hostname can be intermittent. Check local status and preflight, then retry. The app-only fallback omits `-IncludeMLflow`. If the host is unreachable, use the deck’s offline exercise. [Remote access design and procedures](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/remote-access.md)

For tunnel-only shutdown, run `./scripts/share.ps1 -Action stop` in PowerShell. For full shutdown and verification, run the following.

```powershell
.\scripts\share.ps1 -Action stop -StopLocalServices
.\scripts\share.ps1 -Action status
.\scripts\status.ps1
```

Expect the managed tunnels and local services to be down and the GPU lock to report `FREE`. For local-only shutdown, use `./scripts/stop.ps1`.

## Presentation crosswalk

| Slide | Time | Detail to emphasize |
| --- | --- | --- |
| Welcome | 0:00–0:15 | Team Overfit Happens and the three-way preference judge |
| Motivation | 0:15–1:00 | Human taste differs, paired review is expensive, and model traffic changes |
| Product | 1:00–1:45 | Judge probabilities, blind human feedback, and versioned model lifecycle |
| Architecture | 1:45–3:00 | Dataset → training → held-out evaluation → MLflow → serving → monitoring, with reviewed feedback for future runs |
| Live demo | 3:00–5:30 | Audience chooses between prepared GIL explanations, presenter reveals local probabilities, then shows a separate blind test vote, monitoring, and registry |
| Training | 5:30–6:30 | Grouped Arena splits, frozen Qwen, trainable LoRA/head, held-out evaluation after selection |
| Failure and recovery | 6:30–7:45 | Near-uniform v3, B2 diagnostic, B4 recipe, full-epoch Phase 4 |
| Held-out results | 7:45–8:30 | Same 5,834 pairs, roughly 17% lower log loss, tie row from 0 to 667 correct |
| Challenges | 8:30–9:15 | One-GPU coordination, order effects, drift versus quality, external generation reliability |
| Conclusion | 9:15–10:00 | Verified benchmark gain and deployable version. Future work is human-reviewed data collection, robustness by slice, and a smaller judge. |

**Demo prompt.** Ask why Python’s GIL does not prevent all race conditions and request a short code example. Prepare the two premium-model replies and hide the local verdict ahead of time. Reveal the actual values after the room votes. Show consent and a separate test-marked blind vote before showing identities. Show registry history without moving aliases. The app remembers a computed verdict, so the Reveal button does not require another provider or GPU call.

**Fallback.** If generation stalls, use a prepared manual pair or the labeled capture of a real result. If the service is unreachable, the offline slide uses hand-written responses for the audience vote. It shows only the room’s selection, so use the actual held-out figure for evaluation claims. Transition back to training at 5:30.

[Demo slide](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#demo) · [Request path](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#request-path) · [Full evaluation](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#evaluation-detail) · [Training and registry](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#training-detail) · [Offline comparison](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#offline-demo)

## Source and evidence map

Use the deck for presentation order, the training manifest for settings and split sizes, and the paired evaluation JSON for metric definitions and exact values. Use the release manifest for the verified alias targets and the host registry or `GET /api/status` for the model serving now. Keep the metric’s split, model, and inference mode together when quoting a number. The linked figure and this reference contain the headline numbers for readers who only have the presentation checkout.

### Code locations in `llm-preference-mlops`

| What to investigate | Repository-relative locations |
| --- | --- |
| Dataset schema, splits, formatting | `docs/data-schema.md`, `src/prefjudge/schema.py`, `data.py`, `dataset.py`, `formatting.py`, and `prompts/v2.txt` under `src/prefjudge/` |
| Model, training, calibration and prediction | `src/prefjudge/modeling.py`, `train.py`, `evaluate.py`, `metrics.py`, `predict.py`, `bundle.py` |
| Website, API, inference engine and provider access | `src/prefjudge/serving/app.py`, `engine.py`, `settings.py`, `openrouter.py`, and `static/` in the same directory |
| MLflow tracking and registration | `src/prefjudge/mlflow_tracking.py`, `src/llm_preference/tracking/`, `src/llm_preference/registry/` |
| Feedback and telemetry | `src/llm_preference/collection/`, `src/llm_preference/monitoring/`, `scripts/collect.ps1` |
| Host and remote operations | `scripts/start.ps1`, `stop.ps1`, `status.ps1`, `share.ps1`, `backup.ps1`, plus `src/prefjudge/gpu_lock.py`, `local_cli.py`, `remote_proxy.py`, `mlflow_guard.py` |

### Evidence files on the project workspace

| Claim or artifact | Path from its named checkout |
| --- | --- |
| Final held-out metrics, fairness checks, bootstrapping | **phase4-model-improvement** → `runs/phase4/promotion/heldout-comparison.json` |
| Exact training config, split fingerprints, artifact inventory | **phase4-model-improvement** → `docs/phase4-training-handoff.md`, `runs/phase4/phase4-run-manifest.json` |
| Learning curve and both validation comparisons | **phase4-model-improvement** → `runs/phase4/learning-curve.csv`, `learning-curve.png`, `matched-validation.json`, `full-validation-comparison.json` in the same directory |
| Checkpoint and bundle verification | **phase4-model-improvement** → `runs/phase4/verified-checkpoints.json`, `runs/phase4/promotion/release-manifest.json` |
| Promotion, rollback, restored v4 CUDA checks | **phase4-model-improvement** → `runs/phase4/promotion/registration.json`, `rollback-v3-check.json`, and `final-champion-check.json` in the same directory |
| Screenshots and browser acceptance | **phase4-model-improvement** → `runs/phase4/promotion/screenshots/`, including `browser-check.json` and the demo, monitoring, and registry captures |
| Release operations and teammate bundle instructions | **llm-preference-mlops** → `docs/phase4-production-handoff.md`, `docs/teammate-quickstart.md` |

**Verification scope.** The Phase 4 release handoff records 450 serving, route-guard, and remote-config tests passing. Local CUDA checks exercised probabilities, swap consistency, monitoring, collection prompts, registry loading, and alias rollback. Browser verification counted one prediction request before Reveal and one after. Provider-dependent regression tests used mocked providers. The earlier remote repair acceptance separately exercised actual HTTPS login, prediction, blind voting with test marking, and the guarded MLflow view under the prior release. The Phase 4 files listed above are workspace evidence, with the comparison figure and summarized results available in the presentation repository.

[Platform repository](https://github.com/UofT-CSC2701-2026/llm-preference-mlops) · [Remote acceptance handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-remote-repair-handoff.md) · [Recorded evaluation figure](diagrams/image.webp)
