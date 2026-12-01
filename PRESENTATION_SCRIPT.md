# LLM Preference Judge · 10-minute presentation script

**Team Overfit Happens · CSC 2701 · December 1, 2026**

Start on the [Welcome slide](https://jerryyao-uofc.github.io/csc2701-final-presentation/LLM-Preference-Judge-Deck.html#welcome). The clock includes the live demo and audience vote. Read the paragraphs aloud and use the italic cues to operate the deck. The [Q&A guide](PRESENTATION_QA.md) covers follow-up questions and the four appendix slides.

**Before presenting.** Sign in to the demo and MLflow in separate tabs. Open the prepared live comparison with swap averaging and the judge verdict hidden. Prepare a second pair in the blind collection tab and mark the rehearsal vote as a test. Open Monitoring to the active model and MLflow to the registered model page. Keep a captured real result and a local copy of the deck available. [Presenter runbook](PRESENTATION_RUNBOOK.md)

## 1. Welcome · 0:00–0:15

Hi, we’re Team Overfit Happens. We built a local judge that predicts human preferences between two chatbot answers. We’ll show it in action, then walk through training and deployment.

## 2. Motivation · 0:15–1:00

Think about the last time you compared two chatbot answers. One may get to the point quickly, while the other may explain the reasoning in more detail. Both can be useful, and two people can reasonably prefer different answers. Collecting that feedback takes time because someone has to read both responses for every prompt.

We wanted a way to estimate those preferences at scale and see when the estimates might stop being reliable. New models, different languages, and longer prompts can change what the judge sees. That is why we built a platform around the model that can collect feedback, track versions, and monitor changes after deployment.

## 3. Product · 1:00–1:45

The judge takes one prompt and two responses. It returns three probabilities that add to one. They estimate how a human voter would choose between A, B, and a tie. A close split leaves room for disagreement.

The platform has three parts. First, you can paste in answers or generate them live and ask our judge to score the pair. Second, a separate blind-collection flow asks for consent and shows anonymous answers before revealing the model identities. Third, operators can trace the deployed judge back to a versioned training run in MLflow and see its evaluation and live monitoring in the app.

## 4. Architecture · 1:45–3:00

*Trace the arrows across the lifecycle, then point to the workstation and feedback path.*

We start with versioned Arena data. Related prompts stay in the same split, and a fingerprint identifies the exact dataset. We train on the training split, use validation to select a checkpoint and calibrate its probabilities, then evaluate the selected model on held-out pairs.

MLflow records the training configuration, metrics, and the bundle that we registered. The startup script follows the champion alias, so FastAPI can load that bundle on the workstation’s RTX 4080 SUPER. If a release needs to be reversed, an operator can point the alias to a previous bundle and reload serving.

For live comparisons, OpenRouter generates two answers. Our own judge scores them locally. A Cloudflare HTTPS tunnel gives remote visitors access through a code, and MLflow has a separate read-only view. Serving metrics and consented votes go into separate SQLite stores. Genuine votes can be exported and reviewed for a future training run. The operator decides when to use them.

## 5. Live demo · 3:00–5:30

### 3:00–3:45 · Audience vote

*Switch to the prepared live comparison. Keep the verdict hidden. Give people time to scan both answers, then ask for hands.*

Here’s the prompt. Why doesn’t Python’s global interpreter lock prevent all race conditions? We gave GPT-6.2 Sol and Claude Opus 5.5 the same question and asked for a short code example. Read both explanations and think about which one you would rather receive. Who prefers A? Who prefers B? Who would call it a tie?

### 3:45–4:15 · Reveal the local judge

*Click Reveal and read the actual on-screen values. Point to whichever two or three probabilities best illustrate the result.*

Here’s the local judge’s estimate for that same pair. It gives A [read value], B [read value], and tie [read value]. Swap averaging scores the two answers in both orders and combines the results. Your vote is a way to try the interface. We’ll measure agreement on thousands of recorded votes in a moment.

### 4:15–5:00 · Blind feedback

*Switch to the separate prepared blind pair. Show the consent step, confirm test marking, submit one vote, and show the revealed identities.*

This is the separate feedback flow. Here the participant opts in, sees two anonymous answers, and submits their preference before seeing who generated them. The judge’s verdict stays out of the voting flow. I’ve marked this ballot as a test so it stays out of training exports. Genuine consented votes can be exported for human review before anyone uses them to retrain.

### 5:00–5:30 · Monitoring and registry

*Point to the active model and a latency or drift panel in Monitoring. Open MLflow and point to the active alias and the retained v3 entry.*

Monitoring shows which model served the request and how its performance and input patterns compare with reference data. In MLflow, version 4 has the champion and demo aliases. Version 3 is still registered as our tested rollback target. Now let’s look at what changed in training.

**If the demo stalls.** Switch to the prepared manual judge or labeled capture and use the same audience-vote and reveal narration. If the service is unreachable, open [Offline comparison](LLM-Preference-Judge-Deck.html#offline-demo). Say, “These are hand-written examples for discussion. The buttons record the room’s choice on this slide.” Use the request-path appendix or captures to explain the live flow. Return to slide 6 by **5:30**.

## 6. Training · 5:30–6:30

*Point to the three split counts, then to the frozen backbone and trainable components.*

Our Arena dataset has 57,477 comparisons. About 46,000 were for training, 5,796 for validation, and 5,834 for testing. Grouping related prompts keeps variants of the same question from appearing on both sides of a split.

We started with Qwen3-4B. We froze the base weights and trained low-rank adapters, called LoRA, plus a new three-class head. The head starts at zero and learns to turn the model’s representation of the pair into scores for A, B, and tie. We also swapped answer order for roughly half the training examples and flipped the A and B labels accordingly.

Validation determined which checkpoint to keep and how to calibrate its confidence. Our main metric is log loss. It rewards assigning probability to the actual human label and penalizes confident mistakes.

## 7. Failure and recovery · 6:30–7:45

*Point to v3, then trace B2, B4, and the full training run.*

Our first deployed judge, version 3, put most predictions close to one-third for each outcome. Its final choice depended on small differences between those probabilities, and it never picked tie on the test set.

We checked for problems in the data and inference pipeline and ran a smaller reproduction called B2. It used the same high LoRA scaling as v3. By step 25, very different inputs were producing nearly identical internal representations. Its validation log loss was 1.0990, close to a uniform guess.

In B4, we kept rank 64, lowered the scaling from 2 to 0.25, and raised the learning rate. With the same training subset and validation rows as B2, B4 brought log loss down to 0.9768. The experiments support the combined recipe because several settings varied.

We then trained that recipe for one full epoch on all 45,847 training pairs. Validation selected checkpoint 2,800. Its log loss on the full validation split was 0.9096.

## 8. Held-out results · 7:45–8:30

*Point to log loss first, then accuracy and the tie row of both matrices.*

On the same 5,834 test pairs, both judges used swap averaging and matched inputs. Log loss fell from 1.0966 to 0.9108, about a 17 percent reduction. Accuracy went from 35.3 to 56.5 percent.

In the confusion matrices, the rows are human votes and the columns are model predictions. In the bottom row, version 3 found zero of the 1,762 human-labeled ties. Version 4 found 667, about 38 percent. We’re better at matching recorded votes across the benchmark, and ties are still the hardest class.

## 9. Challenges and limitations · 8:30–9:15

We have one 16-gigabyte GPU, so a process lock coordinates training and judge serving. The separate blind voting flow uses external generation and can still collect votes while the local judge is busy.

Answer order can change a single-pass result. Swap averaging adds a second pass to make the prediction symmetric under reversal. The dashboard also tracks latency, confidence, predicted class mix, and input lengths without retaining prompt text in inference telemetry. Drift checks wait for enough samples, starting at 30. If the input mix shifts, we need fresh human labels to tell whether agreement actually dropped.

## 10. Conclusion · 9:15–10:00

We reduced held-out log loss by about 17 percent and shipped the selected checkpoint as a version we can trace back to training and roll back if needed. The same platform gives people a way to try the judge, provide consented feedback, and see how the service is behaving.

Next, we’d evaluate agreement across model families, languages, and context lengths. We’d also test whether a smaller judge could preserve enough of the accuracy at lower latency. New votes give us a route to improve, with a human reviewing the data and deciding when to promote a new model. Thanks. We’re happy to take questions.
