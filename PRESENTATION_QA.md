# LLM Preference Judge · Q&A and technical notes

**Team Overfit Happens · CSC 2701 · December 1, 2026**

Use the first sentence under each question for a short answer. The rest gives the evidence or caveat to use if someone asks for more. [10-minute speaker script](PRESENTATION_SCRIPT.md) · [Presenter runbook](PRESENTATION_RUNBOOK.md)

| If asked about | Open |
| --- | --- |
| What happens from browser to model and back? | [Appendix 1 · Request path](LLM-Preference-Judge-Deck.html#request-path) |
| What improved, and where is the judge still weak? | [Appendix 2 · Held-out evaluation](LLM-Preference-Judge-Deck.html#evaluation-detail) |
| What changed in training, and how was it deployed? | [Appendix 3 · Training and registry](LLM-Preference-Judge-Deck.html#training-detail) |
| Can we do the audience exercise without the service? | [Appendix 4 · Offline comparison](LLM-Preference-Judge-Deck.html#offline-demo) |

## Product and request path

### What exactly does the judge predict?

It predicts the probabilities of a human voter preferring A, preferring B, or selecting tie for one prompt and two answers. The probabilities sum to one, and the largest is the displayed verdict. It learns from recorded preferences that can reflect style, brevity, perceived usefulness, or a voter’s own judgment. Factual correctness, safety, or agreement with a particular person would each require its own evaluation.

### Where do GPT-6.2 Sol, Claude Opus 5.5, and Qwen3-4B fit?

GPT and Claude are the two answer generators in the prepared demo, while our fine-tuned Qwen3-4B is the judge. In Live Compare, the browser submits the prompt and two model choices to FastAPI. After validation, the server requests both completions through OpenRouter. Once both succeed, the local judge can score the pair on CUDA. If one succeeds, the UI can show a partial result without a verdict. If both fail, it shows an error. In manual mode, pasted answers go straight to the local judge. [Request path](LLM-Preference-Judge-Deck.html#request-path)

### How does swap averaging work, and why is it useful?

We score the same pair in both orders and map the second result back to the first order before averaging. For example, suppose the first pass produces `(0.65, 0.25, 0.10)` and the B-then-A pass produces `(0.40, 0.45, 0.15)` in its own order. Swap back the first two entries of the second vector and average to get `(0.55, 0.325, 0.125)`, in A/B/tie order. Tie is unchanged by the remapping. This makes the combined prediction symmetric under reversal. It adds a local forward pass and can still preserve biases tied to the answers’ content or style. Training-time swap augmentation is a separate step that swaps the input order and training label for approximately half the pairs.

### How does blind collection avoid influencing the voter?

It reveals the generating model identities after the participant votes and keeps the judge’s probabilities out of the collection flow. The participant first consents, compares anonymous answers, and submits a vote. They can also skip the pair. The demo’s premium generators are Live Compare choices. The separate collection pool generates the blind pair. Mark in-class rehearsal votes as engineering tests so they are excluded from training exports. The app preserves the distinction between a tie and a “both bad” vote in the raw collection label, even though both map to the tie class in the three-way export. [Collection and export design](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-handoff.md)

### What is stored, and what leaves the workstation?

Inference telemetry stores derived values such as duration, input lengths, and predicted probabilities. The separate collection store can retain consented prompt and response text and the ballot for future review. In live generation, OpenRouter and the selected providers receive the prompt to produce the two replies. The preference judge itself runs locally. A temporary Cloudflare HTTPS link goes through an access-code gate. The remote MLflow view is limited to reviewed read operations and allowed metadata. Registry administration is done locally. [Remote access and collection handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-remote-repair-handoff.md)

## Dataset, training, and the v3 diagnosis

### Where did the data come from, and how did you prevent split leakage?

We used the team’s versioned Arena-55k dataset, with 45,847 training, 5,796 validation, and 5,834 test comparisons. Related prompts were assigned to one split together. The checks confirmed unique example IDs and no prompt-group overlap. The test contains 5,066 prompt groups. A fingerprint pins the precise dataset version. The Phase 4 run trained on the training rows and selected and calibrated the candidate on validation. The final comparison replayed the test set only after selection was fixed. Earlier project work had evaluated v3 on that split, so describe it as held-out for Phase 4 training and selection. The class demo and collected feedback are separate from this benchmark. [Arena paper](https://arxiv.org/abs/2403.04132) · [Experiment report](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/6cc433fa06114652cd4958754df4894dd60235cb/docs/model-improvement-exploration.md)

### Was this full fine-tuning? What do rank and alpha control?

It was parameter-efficient LoRA fine-tuning with a frozen Qwen3-4B backbone. LoRA learns small low-rank weight updates and the trainable three-class head maps the pooled representation to A/B/tie logits. Rank controls the size of the low-rank update. In our parametrization, alpha divided by rank scales that update. The successful recipe used rank 64 and alpha 16, giving scale 0.25. The earlier high-scale recipe used rank 64 and alpha 128, giving scale 2.0. The deployed adapter stays separate from the frozen base and is loaded with its classification head.

### How did you identify the failure in v3?

The deployed v3 model assigned nearly the same one-third distribution to very different pairs and never predicted tie on the final test. We checked label mapping, padding, pooling, truncation, and answer-order handling. Then the B2 diagnostic reproduced near-identical pooled representations under a high-scale LoRA recipe. At step 25 its mean pairwise cosine similarity was about 0.996 and its highest class-logit standard deviation was 0.0053. A collapse guard stopped training at step 50. B2 itself tended to pick tie because its nearly flat probabilities gave tie a small edge. That is consistent with a collapse and is a separate result from the deployed v3 model’s zero tie predictions. [Stage B diagnostic and matched comparisons](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/6cc433fa06114652cd4958754df4894dd60235cb/docs/model-improvement-exploration.md)

### What did you change to improve it? Can you isolate the cause?

The successful recipe used lower LoRA scaling, rank 64, learning rate 1.5 × 10⁻⁴, a zero-initialized head, and answer-order augmentation. The matched pilot runs used the same 4,800 training pairs and 1,024 validation pairs. B2 and B4 both used rank 64, and B4 changed alpha and the learning rate. B2 also changed rank and alpha together relative to the rank-16 anchor. The improvement and internal diagnostics support a configuration-related collapse and the combined B4 recipe. Isolating each factor would require single-variable ablations and multiple seeds. [Controlled experiment details](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/6cc433fa06114652cd4958754df4894dd60235cb/docs/model-improvement-exploration.md)

### Why was checkpoint 2,800 deployed when training reached 2,866?

Step 2,800 had the best checkpoint-selection loss on validation. The one-epoch run trained from the pinned base using the B4 recipe, processed all 45,847 rows, and finished after 2,866 optimizer steps. It took about five hours including setup, evaluation, and checkpointing on the RTX 4080 SUPER. The effective batch size was 16 and the input budget was 1,024 tokens. The final step remains available for reproducibility. The deployed adapter and head come from step 2,800 and have digest `7cf4c979aa74`.

### Which validation number should we quote?

Quote **0.9096** for v4’s full validation set with swap averaging, and **0.9108** for its held-out test. B4’s **0.9768** and v4’s **0.8894** are on the same 1,024-row validation cohort used for selection. On the full 5,796-row validation split, B4 and v4 were **0.9806** and **0.9096**. Removing all prompt groups used for selection left 4,467 validation rows, with B4 at **0.9817** and v4 at **0.9166**. Each comparison uses swap averaging. [Training evidence appendix](LLM-Preference-Judge-Deck.html#training-detail)

## Results and what they support

### Why use log loss as the main metric?

It evaluates the full probability distribution using the probability assigned to the recorded human label. Per example the loss is `-ln(p_human_label)`. A confident mistake costs much more than a cautious one. With three equally likely classes a uniform prediction scores `ln(3)`, or about **1.0986 nats**. On the test, the empirical training-prior baseline was **1.0966**. Accuracy counts the top choice, and macro F1 averages classwise F1 so one class cannot dominate. [Held-out evaluation figure](diagrams/image.webp)

### Was the comparison fair, and how large was the improvement?

Both judges saw the same 5,834 examples in the same order with matched tokenized inputs and the same inference protocol. We pinned the tokenizer and prompt template, used a shared 1,024-token cap and CUDA BF16 with batch size 8, and checked the labels, token IDs, and A/B remapping in both passes. V3 normally uses a 2,048-token cap, so the headline result describes the matched 1,024-token comparison. Each model used its frozen validation temperature. At common temperature 1, swap-averaged loss was still **1.0966 vs. 0.9110**. The calibrated gain was **0.1859 nats**, or **about 17%**, with a paired 95% bootstrap interval of **0.1710–0.2009 nats**. The bootstrap resampled prompt groups so related pairs remained together. This quantifies uncertainty on the tested dataset. Generalization across datasets, new model families, or training seeds needs separate measurements. [Evaluation appendix](LLM-Preference-Judge-Deck.html#evaluation-detail)

### Which metrics improved, and where did the new judge still struggle?

On the matched test, accuracy rose by **21.2 percentage points** and macro F1 more than doubled. Tie improved sharply and remained the hardest class. A recall fell from about 74% to 64%, while B recall rose from about 28% to 65%, and tie recall rose from 0% to about 38%.

| Held-out test metric with swap averaging | v3 | v4 |
| --- | ---: | ---: |
| Multiclass log loss ↓ | 1.0966 | 0.9108 |
| Accuracy ↑ | 35.31% | 56.51% |
| Macro F1 ↑ | 0.2629 | 0.5527 |
| Tie recall ↑ | 0.0% | 37.9% |
| Tie precision ↑ | 0.0%* | 53.5% |
| Tie AUROC ↑ | 0.5284 | 0.7117 |
| Multiclass Brier score ↓ | 0.6654 | 0.5383 |
| Expected calibration error ↓ | 0.0095 | 0.0177 |

\* The report uses zero for tie precision because v3 made zero tie predictions.

### How do I read the confusion matrices or explain false positives?

Read across each row to see the predictions for one human label. Correct matches sit on the diagonal, and the displayed percentages are within the human-label row. For tie, v4 matched **667 of the 1,762** human-labeled ties and missed **1,095**. It also predicted tie for **579** examples where humans preferred A or B. Its tie precision is therefore **667 out of 1,246 tie calls**, or **53.5%**. Across the entire test, v4 matched **3,297** votes versus **2,060** for v3. [Original confusion matrices and reliability plot](diagrams/image.webp)

| Class | False positives, v3 → v4 | False negatives, v3 → v4 |
| --- | ---: | ---: |
| A | 2,711 → 970 | 534 → 731 |
| B | 1,063 → 988 | 1,478 → 711 |
| Tie | 0 → 579 | 1,762 → 1,095 |

### Why does v3 have a smaller calibration error?

Expected calibration error measures whether confidence matches success frequency within confidence bins. V3 concentrated around one-third confidence and got roughly one-third of its predictions right, so that one region can look well calibrated even when predictions barely separate the outcomes. V4 assigned more useful probabilities across examples, reflected in lower log loss, lower Brier score, and higher tie AUROC. Temperature scaling rescales logits before softmax using one positive scalar fitted on validation. It adjusts confidence while preserving the single-pass class ranking. [Calibration plot](LLM-Preference-Judge-Deck.html#evaluation-detail)

### Does swap averaging always improve the model, and how much does it cost?

Its guaranteed benefit is order symmetry. On the held-out test, v4 log loss was **0.9207** with one pass and **0.9108** with two. On the 1,024-row validation selection cohort, single-pass was slightly better than swap averaging, so the gain depends on the cohort and metric. For one identical local smoke-test prompt, v4 took about **58 ms** with one pass and **105 ms** with swapping. These timings illustrate local judge cost. Live generation and network latency are separate, and timing varies with input size and workload.

## MLOps, deployment, and operational limits

### Did training actually use MLflow?

Yes. The training process logged to an isolated local MLflow store as it ran. The tracked data include configuration, metric history, dataset provenance, and the training output. After evaluation, the team copied the observed run into production MLflow, verified the parameters, metric history, and copied artifact hashes, and linked the selected bundle to the registered model. In the demo, look for **phase4-rank1-b4-full** in the **llm-preference** experiment. The UI displays the training lineage and registry. Training itself was launched by the local training pipeline.

### What is in a model bundle, and how do promotion and rollback work?

The bundle contains the LoRA adapter and classification head, tokenizer and prompt-format metadata, calibration and evaluation metadata, and the reference to a pinned Qwen3-4B base. MLflow model versions provide stable records and aliases are movable pointers. The promoted version is **v4**, with `@champion` and `@demo` pointing to it. The launch script resolves the champion and loads its bundle. The team rehearsed moving both aliases back to v3, verified CUDA inference, then restored and verified v4. A teammate can run independently using the portable adapter bundle and the pinned base. [Registry appendix](LLM-Preference-Judge-Deck.html#training-detail)

### What does monitoring tell you, and when would you retrain?

It tells us about service behavior and distribution shifts, including latency, confidence, class mix, and input lengths. Drift compares activity to the corresponding model’s validation reference, with separate references for single-pass and swap inference. The dashboard waits for at least 30 samples by default. A shift can reflect new tasks, models, or lengths. Quality still needs fresh human labels. Consented votes can be exported, checked, and used to train a candidate, which an operator evaluates before promotion. The readiness indicator is for human review.

### What happens if the GPU, tunnel, or provider is unavailable?

The managed GPU lock coordinates training and local CUDA serving on the 16 GB workstation. Blind collection can still run through external generation when the app is up and the judge is busy. For the talk, prefer the prepared live pair and keep a captured real result available. If the web service is unreachable, use the offline slide’s hand-written examples for an audience poll and show the request diagram and held-out figure. A Cloudflare sign-in lasts four hours. A teammate can re-enter the same code while the same share is running. Restarting the share typically brings a fresh URL and code for each surface. [Demo fallback](PRESENTATION_RUNBOOK.md)

### Can someone run the judge locally?

Yes. On a configured Windows checkout, the startup script launches the demo on loopback port 8000 and MLflow on 5000. For another machine, use the portable adapter bundle, pinned Qwen3 base, and teammate instructions. Local judging can work from cached weights with manually supplied answers. Live generation additionally requires an enabled OpenRouter account and network access. [Platform repository](https://github.com/UofT-CSC2701-2026/llm-preference-mlops)

### What would you improve first?

Collect fresh consented labels from underrepresented languages, model families, and long contexts, then report performance by slice. Next, investigate ties and answer-length sensitivity. The 1,024-token evaluation budget can truncate long inputs, and one benchmark with one training seed cannot establish broad validity. Compare a smaller distilled judge with v4 using the same test pairs, log loss, tie recall, and batch-one latency. Preserve a reviewed champion and a rollback target at each release.
