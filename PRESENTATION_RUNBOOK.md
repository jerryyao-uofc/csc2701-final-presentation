# CSC2701 final presentation runbook

**Team Overfit Happens · December 1, 2026 · 10:00 including the demo**

| Elapsed | Slide | Talking point |
| --- | --- | --- |
| 0:00–0:15 | Welcome | Introduce the team and the preference judge. |
| 0:15–1:00 | Motivation | Two answers can both be useful. People weigh brevity, explanation and other qualities differently. |
| 1:00–1:45 | Product | Explain the A/B/tie distribution, blind human voting and the operator’s model lifecycle tools. |
| 1:45–3:00 | Architecture | Trace the Arena split through training, evaluation, MLflow, local serving and monitoring. Point to the operator-reviewed path from future consented votes back to training. |
| 3:00–4:00 | Training | Explain prompt-group splits, the frozen Qwen3-4B backbone, the trainable LoRA adapters and classification head, and selection and calibration on validation. |
| 4:00–5:15 | Failure and recovery | Describe the near-uniform deployed v3, B2’s collapse diagnostic, B4’s changed recipe and the full-epoch run. B2 and B4 shared the same training subset and evaluation cohort. The evidence supports a configuration-related failure and several settings varied across experiments. |
| 5:15–6:00 | Held-out results | Lead with 16.9% lower log loss on the same 5,834 pairs with swap averaging. In the tie row, point from zero hits to 667 of 1,762. |
| 6:00–8:30 | Demo | Run the four steps below. |
| 8:30–9:15 | Limitations | Explain what the GPU process lock protects, how swap averaging works and why drift needs follow-up with fresh labels. |
| 9:15–10:00 | Conclusion | Recap the verified gain and connect it to reproducible deployment, future human-reviewed retraining and monitoring. |

Arrows, Page Up/Down, Space and the footer dots navigate the main deck. End jumps to the conclusion. The last slide stops the main sequence. Open **Appendix** in the footer for the request diagram, original figure, training details and the offline vote. **Main deck** returns to the last main slide. Slides can also be opened by their URL fragments, such as `#demo` or `#offline-demo`.

## Before class

- Keep a local copy of the deck and its `diagrams/` folder. It opens directly from disk and the offline vote needs no network.
- Open and authenticate the application and the guarded, read-only MLflow viewer in separate tabs. Remote links require access-code sessions and expire. Confirm the current bundle digest, MLflow version and `@champion` / `@demo` aliases on the host. Identify a prior eligible version for rollback. Show lineage during the demo without changing the active alias.
- Optional launch tiles take the current endpoint URLs through `app` and `mlflow` query parameters. Use URL-encoded endpoint URLs and put `#demo` after the query. For a presentation browser on the Windows host, an example is `?app=http%3A%2F%2F127.0.0.1%3A8000%2F&mlflow=http%3A%2F%2F127.0.0.1%3A5000%2F#demo`. For remote use, substitute the current HTTPS URLs. Share credentials through the team’s private channel and enter access codes only at the service login screens.
- Pre-generate the premium pair in live compare with A/B-swap averaging and **Hide local judge verdict until reveal** enabled. Prepare a manual-judge tab with the answers and hidden verdict, or save a clean, labeled local capture of the actual answers and probabilities. Prompt: “Explain why Python’s GIL does not prevent all race conditions. Include a short code example. Limit your entire response to 150 words, including code.”
- Prepare a separate anonymous pair from the collection pool. Enable the test-vote marking for the demonstration and confirm consent before submitting. The two premium demo models are live-compare choices. Rehearsal votes are excluded from genuine exports. Have the monitoring tab ready on model provenance and latency or drift.

## Demo clock

| Demo time | Action |
| --- | --- |
| 0:00–0:45 | Show the prepared responses and ask for a show of hands for A, B or tie. |
| 0:45–1:15 | Reveal the local judge. Explain that the values estimate vote probabilities. One room poll illustrates the interface. Held-out evaluation is on the prior slide. |
| 1:15–2:00 | On the separate blind pair, show consent, cast a test-marked vote and reveal identities. Explain that genuine consented votes can be exported separately for future human-reviewed training. |
| 2:00–2:30 | Point to latency or sample-gated drift in monitoring, then to the active bundle, alias and previous version in MLflow. Return to the deck for limitations. |

If generation stalls, use the prepared manual judge or a captured real result. If the workstation or tunnel is unavailable, open **Sample comparison**, ask for A/B/tie and click the room’s choice. It uses hand-written examples and displays only the selected audience vote. Use the original results figure and request diagram to explain the score, monitoring and lineage, and return to the main deck at 8:30.

## Evidence and wording

| Claim | Evidence |
| --- | --- |
| Data splits, trainable model components, calibration, registry, monitoring and blind export | [Phase 2 handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase2-handoff.md), [Phase 3 handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-handoff.md) and [model code](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/src/prefjudge/modeling.py). |
| B2 collapse and B4 validation | [Stage B experiment report](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/6cc433fa06114652cd4958754df4894dd60235cb/docs/model-improvement-exploration.md). The matched validation comparison uses 1,024 rows and swap averaging. B2’s near-uniform probabilities could still yield a degenerate argmax. Zero tie recall refers to deployed v3 on the held-out test. |
| Full-epoch Phase 4 training | The team’s run summary reports 45,847 Arena training rows, 2,866 optimizer steps, checkpoint 2,800 selected on validation, 0.8894 on the matched validation subset and 0.9096 on full validation. The final training artifacts were unavailable in the Mac checkout. New blind votes did not enter this Arena run. |
| Held-out test | [Original evaluation figure](diagrams/image.webp). The chart labels A/B-swap inference and gives 1.0966 → 0.9108. The earlier slide copy used 1.0965. The figure’s diagonals give 2,060/5,834 → 3,297/5,834 correct, and the tie diagonals give 0/1,762 → 667/1,762. This is agreement with Arena votes on these pairs. |
| Remote serving and active version | The [remote repair handoff](https://github.com/UofT-CSC2701-2026/llm-preference-mlops/blob/cd7ec8ee27b2b4b32ae403ff5352307fab251919/docs/phase3-remote-repair-handoff.md) verifies access-code sessions and guarded, read-only MLflow at Phase 3. The [Nov. 29 deck](https://github.com/jerryyao-uofc/csc2701-final-presentation/blob/ceab7cbb040d667defa80c70930787e893d638ba/LLM-Preference-Judge-Deck.html) identifies `7cf4c979aa74` under `@champion` and `@demo`. The current Phase 4 alias target and numeric registry version need a demo-host check. |
