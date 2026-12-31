---
title: Claude Code Plugin
description: A plugin for applying the textbook's ideas to your own experiments, evaluations and papers.
---

The textbook's [repository](https://github.com/philsci-psychometrics-ai/philsci-psychometrics-ai.github.io) is also a plugin for [Claude Code](https://code.claude.com/docs), for applying the textbook's ideas to your own experiments, evaluations and papers.

## Installation

In Claude Code, run:

```
/plugin marketplace add philsci-psychometrics-ai/philsci-psychometrics-ai.github.io
/plugin install philsci-psychometrics-ai@philsci-psychometrics-ai
```

Then ask a question about a result. Claude uses the plugin when a question matches a chapter, or you can call it by name with `/philsci-psychometrics-ai:philsci-psychometrics`.

## What it does

1. **Finds the chapter.** It chooses one or two chapters by the question they answer, and reads each one in full.
2. **Assesses the evidence.** It says what the evidence supports, what it does not yet support, and what further evidence would settle the matter.
3. **Names its sources.** It links to the chapters it used, and is instructed to quote only text that appears in them.

Questions it is suited to:

- Does this benchmark score measure what it is named for?
- Would this result hold for another model or dataset?
- How many analyses stand behind this finding?
- Does this ablation show that the model uses the part?
- Which mistake caused this agent run to fail?

## Example

This is a real session with Claude Opus 5.6, recorded on December 31, 2026. The experiment in the question is hypothetical. The answer is complete and its wording is unchanged.

**Question**

> We trained a linear probe on a language model's activations. It tells honest answers from deceptive ones with 95% accuracy on held-out prompts. Can we say that the model uses this representation when it decides to deceive?

**Chapters read:** [Intervention and Use](/mechanism/intervention-and-use/), [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/)

<details class="worked-example" id="transcript">
<summary>Answer: decoding a representation does not show that the model uses it</summary>

No. The result shows that the honest/deceptive distinction can be linearly read from the activations. It doesn't show that the model reads it, or that it plays any part in producing the deceptive answer.

**What the evidence supports**

On prompts like your test set, the activations at that layer carry information that separates the two classes. If the held-out prompts share templates, topics or a method of eliciting deception with the training prompts, the 95% covers only that distribution.

**What it does not yet support**

- **Use:** The probe is a reader you built. Ritchie, Kaplan and Klein (2019) argue that decodability is a poor guide even to what activity represents, let alone what the system does with it. In language models, [Elazar et al. (2021)](https://arxiv.org/abs/2006.00995) found that how well a property could be decoded did not track how much removing it changed predictions.
- **Deception as the thing detected:** If the model was told to lie, the probe may be reading the instruction. It could also be reading topic, answer length, or the falsity of the answer.
- **The decision:** Activations taken during or after the answer may reflect a choice already made. A claim about deciding needs a signal from before the model commits, plus evidence that there is a distinct decision at all.

**What would settle it**

1. **Rule out confounds.** Compare the probe with a text-only baseline and a shuffled-label control. Test it on deception elicited in a different way, on honest mistakes, and on role-play that involves false statements.
2. **Check timing.** Probe token positions before the answer begins.
3. **Swap the representation.** On matched prompts, replace only the component along the probe direction with its value from the opposite case. Use random directions of equal size as a control. If honest answers become deceptive and vice versa, differences in that direction cause differences in behavior.
4. **Erase it.** Remove the direction and measure both the deception rate and performance on unrelated tasks. A drop in deception alone suggests a specific effect; a drop in both may be general damage.
5. **Trace it.** Identify which later components read the direction on ordinary, unmodified runs, and whether blocking those paths removes the effect.

Two cautions about interpretation:

- **A null erasure result does not prove non-use.** The information may be stored redundantly, or other parts may compensate, as in [McGrath et al. (2023)](https://arxiv.org/abs/2307.15771).
- **Successful steering alone does not prove ordinary use.** It shows that the direction can change the behavior, possibly by pushing activations into states that never occur naturally. Swapping in naturally occurring values reduces this problem.

**What you can write now**

> "A linear probe separates honest from deceptive answers with 95% accuracy on held-out prompts from [distribution]. Whether the model uses this information when producing deceptive answers was not tested."

If the swap and erasure tests succeed, you could say that the direction causally contributes to deceptive answers on the prompts tested. "The model uses it when it decides to deceive" would also need the timing and tracing evidence.

How were the deceptive answers elicited, and at which token position did you probe? Those two details determine which alternative explanation to test first.

**Chapters used:** [Intervention and Use](https://philsci-psychometrics-ai.github.io/mechanism/intervention-and-use/), which has a hypothetical example very close to yours, and [Parts of a Mechanism](https://philsci-psychometrics-ai.github.io/mechanism/parts-of-a-mechanism/) on erasure, stimulation and specificity. The specific baselines, timing check and tracing step are my additions.

</details>

## Limitations

The answers are written by a language model and may be incorrect. Another session may give a different answer to the same question. Check an answer against the chapters it links to before relying on it.
