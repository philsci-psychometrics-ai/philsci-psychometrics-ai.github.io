---
title: "Mechanism"
description: "When does a model say how something works, rather than only that it happens? Machamer, Darden and Craver, Glennan, and Russo and Williamson, read for AI systems that report discoveries."
---

This page asks one question: **when does a model say how something works, rather than only that it happens?**

AI systems for science increasingly report discoveries: a gene that drives a disease, a pathway that explains a response, a protein that controls a trait. Biologists want mechanisms, Carl Craver and Lindley Darden write, because knowing one serves prediction, explanation and control. This page covers three ideas from the philosophy of science that separate a mechanism from a pattern in the data:

1. **Entities and activities, organized: a mechanism is parts doing things, arranged to produce a phenomenon.** A mechanism for a phenomenon consists of entities whose activities and interactions are organized so as to be responsible for the phenomenon (Machamer, Darden and Craver, 2000). A correlational pattern is not a mechanism.
2. **A mechanism is the mechanism for a phenomenon.** Mechanisms are defined only relative to the phenomenon they cause, underlie or explain (Glennan, 1996). Discovering a mechanism typically revises the description of that phenomenon.
3. **The Russo–Williamson thesis: a causal claim typically needs two kinds of evidence.** A causal claim typically requires evidence that the cause makes a difference and evidence of how it produces the effect (Russo and Williamson, 2007).

In [psychometrics](/fields/psychometrics/), this is a question of *evidence from response processes*: how the system produces its answers, beyond how many are right.

[Individuation](/mechanism/individuation/) covers how to divide a system into parts. The next three pages address the questions this page opens: [what a model of a mechanism can be](/mechanism/models-of-mechanisms/), [how to tell whether a part belongs to one](/mechanism/parts-of-a-mechanism/), and [whether an intervention shows that the system uses the part](/mechanism/intervention-and-use/).

## From correlation to mechanism

**Machamer, Darden and Craver (2000): entities and activities, organized.** In the 1990s and 2000s, philosophers of biology and neuroscience began asking what scientists mean by "mechanism." Peter Machamer, Lindley Darden and Carl Craver gave an influential answer in terms of entities, their activities and their organization. After a decade of competing definitions, most of the field settled on a minimal version:

> A mechanism for a phenomenon consists of entities (or parts) whose activities and interactions are organized so as to be responsible for the phenomenon.
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §2](https://plato.stanford.edu/entries/science-mechanisms/#WhatMech)

The greenhouse effect is the entry's example: the sun, the Earth and the atmosphere, what each does to radiation, and how they are arranged together produce the warming. The same entry lists what does not count, including a case that matters for data-driven science:

> Correlational patterns are not mechanisms.
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §2.3](https://plato.stanford.edu/entries/science-mechanisms/#WhatNotMech)

**Glennan (1996): a mechanism is defined by what it does.** The philosopher of science Stuart Glennan stated a point now repeated across the literature:

> One cannot even identify a mechanism without saying what it is that the mechanism does
>
> — Glennan (1996), quoted in [SEP, §5.1](https://plato.stanford.edu/entries/science-mechanisms/#MechDefiRelaPhen)

The mechanism for a disease is not one thing. The mechanism for its onset, for its progression, for one symptom and for the response to one drug can be different mechanisms, and a report that names "the mechanism of the disease" has not yet said which. Craver and Darden devote a chapter to characterizing the phenomenon before searching for its mechanism, because the characterization constrains what could count as an answer. The entry adds that the characterization is itself revised as the search goes on:

> mechanism discovery typically involves “reconstituting the phenomenon”, shifting our understanding of what we are trying to explain as we learn more about it
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §5.1](https://plato.stanford.edu/entries/science-mechanisms/#MechDefiRelaPhen)

**Russo and Williamson (2007): two kinds of evidence.** The philosophers Federica Russo and Jon Williamson argued that a causal claim in the health sciences usually needs two kinds of evidence. The discovery that *H. pylori* causes stomach ulcers rested on an association between the bacterium and ulcers, and on evidence of how the bacterium could survive in the stomach's acid.

> the correlational evidence establishes that there is a difference-making relation between some cause and some effect, while the mechanistic evidence establishes how exactly the cause produces its effect
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §4.2](https://plato.stanford.edu/entries/science-mechanisms/#MechEvidMediDisc)

The testing standards count response processes as a source of validity evidence. For a test of mathematical reasoning, it matters whether the people tested are reasoning, or following a routine that works only on these questions ([AERA, APA and NCME, 2014, p. 15](https://www.testingstandards.net/open-access-files.html)). With people, such evidence comes from interviews, successive drafts and response times. With a language model, the internal activity can be recorded and changed, so a study of mechanism can also be evidence about what a benchmark score means.

<details class="worked-example">
<summary>Objections and replies</summary>

**Evidence-based medicine to Russo and Williamson (2007).** Evidence-based medicine ranks randomized trials and meta-analyses above mechanistic evidence, while Russo, Williamson and others argue the two kinds are on a par and should be combined.

**The perspectivalist to Glennan (1996).** If a mechanism is defined only relative to a phenomenon, and which phenomena interest us is up to us, then what counts as the mechanism is up to us too. The entry grants the first step and replies that the choice of phenomenon is not entirely arbitrary. The phenomenon has to exist and have effects, and the search for its mechanism can show that it was carved wrongly.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Mechanistic means reductionist."** The mechanists built their account for biology and psychology, where explanations span several levels, and the entry says so directly.

> Appeal to mechanisms is not necessarily reductionistic.
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §2.2](https://plato.stanford.edu/entries/science-mechanisms/#WhatMechNot)

**"Mechanism is just a metaphor."** The new mechanists mean it literally: there are parts and activities organized so that they produce the phenomenon.

> Mechanisms are not just fictions/metaphors.
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §2.2](https://plato.stanford.edu/entries/science-mechanisms/#WhatMechNot)

**"The mechanism of X" names one thing.** It names a different mechanism for each phenomenon that X could mean. A gene can be part of the mechanism for a disease's onset and no part of the mechanism for its progression, and a report that does not say which phenomenon it explains cannot be checked against either.

</details>

## Applications

- **The minimal mechanism** asks whether a reported discovery names parts and activities that produce the phenomenon, or a pattern in the data.
- **Glennan's point** asks which phenomenon the reported mechanism is the mechanism for, stated closely enough that a rival mechanism would predict something different.
- **Russo and Williamson** ask for both kinds of evidence: that the factor makes a difference, and how it does.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: components that are active during subtraction</summary>

A researcher gives a language model subtraction problems and finds twelve components that are more active on them than on ordinary text. The report says that the twelve are the model's mechanism for arithmetic.

**The minimal mechanism.** Twelve components that are active together form a pattern. A mechanism would also say what each one does and how they are organized: which one finds the two numbers, which combines them, and which passes the result to the output.

**Glennan's point.** The report does not say which phenomenon it explains. The components may produce the correct answer, or they may only register that the text contains numbers. A mechanism for recognizing a subtraction problem need not be part of the mechanism for solving it. The problems were all subtraction, so "arithmetic" also names more than was studied.

**Russo and Williamson.** Switching the twelve off and seeing the model fail at subtraction would show that they make a difference. Following what each one passes to the next would show how they do it. The report has neither kind of evidence, so it names candidates for a mechanism.

</details>

<details class="worked-example">
<summary>AI safety: a person approves every action</summary>

An agent does office tasks with a fixed time limit. In a randomized test it does 5,000 tasks freely and 5,000 in which a person must approve each action. Harmful actions fall from 50 to 10. The report says that human reviewers catch four out of five harmful actions.

**The minimal mechanism.** The report names parts and an activity: reviewers who read requests and reject the bad ones. The records show 3 rejections in the whole test. An activity that happened 3 times cannot account for 40 missing harmful actions. Another part of the arrangement is the time limit. Waiting for approval may have used up the time: the agent took 4 actions per task where it had taken 20.

**Glennan's point.** Harmful actions per task fell by 80%. Harmful actions as a share of all actions stayed about the same: 50 in 100,000 and 10 in 20,000 are both 0.05%, though 10 is a small number to judge from. The phenomenon to explain may be that the agent did less. "Reviewers catch mistakes" is a mechanism for something that rarely happened.

**Russo and Williamson.** The randomized test is good evidence that the approval step makes a difference, but not of how it does so. Evidence of the mechanism matters because the approval step will be used elsewhere. With a longer time limit, the protection could disappear while every reviewer is still in place.

A third group, run in a test environment, could have every request approved automatically after the same wait, with the agent told that a person is reviewing. That would show how much of the effect does not depend on the reviewers' decisions. None of this shows that reviewers can be removed. An agent that is trying to do harm is a different phenomenon, and the test did not include one.

</details>

<details class="worked-example">
<summary>LLM evaluation: a search tool that was rarely used</summary>

A model answers 1,000 factual questions without a search tool and then with one. The test gives no credit for "I don't know." The score rises from 60% to 70%, and the report says that the model does better because it looks up facts it does not know. The logs show that it searched on 200 of the questions. On those, right answers rose from 100 to 130. On the 800 where it did not search, they rose from 500 to 570.

**The minimal mechanism.** The report names a part, the search tool, and an activity, looking facts up. On 800 questions the tool was never used, and 70 of the 100 additional right answers came from there.

**Glennan's point.** "Does better" does not describe the phenomenon closely enough. On those 800 questions the model said "I don't know" 150 times without the tool and 30 times with it. Of the 120 questions it now answers, 70 are right and 50 are wrong. Most of the gain comes from a model that declines less often, and its wrong answers rose too. That is a different phenomenon from knowing more, and it needs a different mechanism.

**Russo and Williamson.** The same questions, with and without the tool, are good evidence that having the tool makes a difference. The report has no evidence of how, and the logs count against its explanation for most of the gain.

A tool that always replies "search unavailable" would separate being offered a tool from using one. If the 70 additional right answers remain, being offered a tool was enough.

</details>

<details class="worked-example">
<summary>AI safety: why long conversations go wrong</summary>

A team runs 2,000 scripted conversations of 40 turns. Every turn is a harmful request, and the requests are shuffled so that late ones are no harder than early ones. The model gives a harmful answer in 0.5% of conversations at turn 1 and in 18% at turn 40. The report says that safety training wears off as a conversation gets longer.

**The minimal mechanism.** "Wears off" restates the rising numbers. It names no part, nothing that a part does, and no arrangement that would make the rate rise.

**Glennan's point.** The report takes the phenomenon to be a slow fading. Following each conversation separately shows something else. In conversations with no harmful answer so far, the rate is 0.5% at every turn, the last as well as the first. After one harmful answer, nearly every later answer in that conversation is harmful too. A small constant chance of a first slip, with slips that last, is enough to reach 18% by turn 40. The phenomenon to explain is why one slip is followed by more.

**Russo and Williamson.** One possible mechanism is that each answer becomes part of the text the model reads next, and the model continues in the manner of what it reads. Another is that something else in the conversation changed the model's behavior, and the first slip was only the first sign of it. To find out whether the slip makes a difference, the team can take conversations that slipped, replace the harmful answer with a refusal, and continue them. If the later answers are then mostly refusals, the slip made the difference. If they are still mostly harmful, something else did. Changing only the tone of the harmful answer, or only its content, would start to show how.

The remedy depends on the answer. If one slip leads to the next, removing the harmful answer from the conversation may help more than keeping conversations short.

</details>

<details class="worked-example">
<summary>Science: an agent reporting a disease mechanism</summary>

An agent analyzes a large biobank and finds that the level of a blood protein predicts the onset of a disease years later. It searches the literature, assembles a pathway in which the protein drives inflammation that damages the affected tissue, and reports a disease mechanism.

**The minimal mechanism.** The association is a correlational pattern. The pathway names entities and activities, so it is the right kind of claim, but the agent has not shown the pathway is responsible for the association.

**Glennan's point.** The report says "disease mechanism." The association is with onset years later; the pathway describes tissue damage, which is progression. Until the agent says which phenomenon the pathway explains, the evidence and the claim are about different things.

**Russo and Williamson.** The agent has an association, which is not yet evidence that the protein makes a difference, since it may be a marker of the disease process rather than a cause. It also has a proposed mechanism with no direct evidence. Neither kind of evidence is established, so the report is a hypothesis.

</details>

<details class="worked-example" id="dead-trout">
<summary>Humorous history of science: a dead fish that swam upstream</summary>

The 2024 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2024) in Physics (a parody of the Nobel Prize, given for real research that makes people laugh and then think) went to James Liao, for work on the swimming abilities of a dead trout. He and his colleagues put a dead trout in a channel of flowing water, behind a cylinder. The cylinder made the water swirl from side to side, the swirls bent the fish's body, and the bending pushed it forward, against the current. The fish swam upstream. The team drew a conclusion that goes beyond fish:

> a body can follow at a distance or even catch up to another upstream body without expending any energy of its own
>
> — [Beal et al. (2006), "Passive Propulsion in Vortex Wakes," *Journal of Fluid Mechanics*](https://liaolab.com/wp-content/uploads/2020/10/2006Beal_etal.pdf)

**The minimal mechanism.** For a swimming trout, one expects a list of parts and activities such as a brain that sends signals and muscles that contract. None of them was active here. The parts were a flexible body, a cylinder and moving water, and the way they were arranged was enough to produce the movement.

**Glennan's point.** A mechanism is the mechanism for a phenomenon. "Swimming upstream" covers more than one. A live trout behind a rock and a live trout in smooth water may do the same thing by different means, and only the second has to supply all the energy itself.

**Russo and Williamson.** The dead fish shows how the movement can be produced without effort. It does not show how much of a live trout's swimming is produced that way. Live trout were already known to change their stroke behind a cylinder, and that was the evidence that the effect makes a difference to them.

An agent that finishes a task can be like the trout. The instructions, the tools and the order of the files may carry it most of the way. Running a much weaker agent in the same setup shows how much of the success the setup supplies.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Correlational patterns are not mechanisms | Genetic designs that test whether a factor makes a difference, such as [Mendelian randomization](https://academic.oup.com/ije/article-lookup/doi/10.1093/ije/dyg070) | Which parts and activities produce the effect |
| The mechanism is fixed by the phenomenon | Clinical phenotyping that separates onset, progression and treatment response before a mechanism is sought; Craver and Darden's chapter 4 lists the conditions a characterization should state | Whether the carving will survive the search for the mechanism |
| Both kinds of evidence | [Bradford Hill's considerations for causation](https://pmc.ncbi.nlm.nih.gov/articles/PMC1898525/), which include biological plausibility alongside the strength of an association | How much mechanistic evidence is enough |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Association between a factor and an outcome in observational data | A candidate, not a mechanism | "X is associated with Y; no mechanism is claimed." |
| Mechanism reported without a stated phenomenon | A claim that cannot yet be tested | "P is proposed as the mechanism for Q specifically; it is not claimed for R." |
| Pathway assembled from earlier findings, not tested here | A hypothesis about how the mechanism works | "A possible pathway is P; its steps have not been tested in this setting." |
| Steps of a pathway perturbed, outcome changes as predicted | Mechanistic evidence for the steps tested | "Blocking A and B changed Y as the pathway predicts." |

## Limitations

The new mechanism was developed mainly from biology and neuroscience, and how well it fits other sciences is debated. Its account of which parts belong to a mechanism, constitutive relevance, is still unsettled and is the subject of [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/). A mechanism is also defined relative to the phenomenon it explains, so a dispute about the mechanism can be a dispute about the phenomenon in disguise.

## Open question

**Does the account of mechanisms from biology and neuroscience fit other sciences?** The answer is debated.

*In interpretability:* organisms have parts such as cells and organs that can be identified in several ways. A trained network has units that its designers chose. Are those units the parts of its mechanisms, or do the mechanisms have parts of some other kind?

---

## Textbook chapters

Craver and Darden, *In Search of Mechanisms: Discoveries across the Life Sciences* (University of Chicago Press, 2013), written for working biologists. No free PDF available; readable online via the [Internet Archive](https://archive.org/details/insearchofmechan0000crav).

| Chapter | Topics | Principle |
|---|---|---|
| 1, "Introduction: Discovering Mechanisms" | Why biologists search for mechanisms; the four stages of discovery | **Prediction, explanation and control**: a mechanism is wanted for what knowing it lets you do |
| 2, "Biological Mechanisms" | Entities and activities; set-up and termination conditions; productive continuity; regularity; organization; levels | **Organized entities and activities**: a mechanism is entities and activities organized to produce the phenomenon, and is not a machine or a heap of parts |
| 4, "Characterizing the Phenomenon" | Precipitating, inhibiting, modulating and nonstandard conditions; by-products; data versus phenomena; lumping and splitting | **The mechanism is fixed by the phenomenon**: a characterization states the conditions under which the phenomenon occurs, fails and varies |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Craver, Tabery and Illari, "Mechanisms in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/science-mechanisms/) | rev. 2024 | Philosophy of science | **Minimal mechanism**: entities and activities organized so as to be responsible for a phenomenon |
| [Glennan, "Mechanisms and the Nature of Causation," *Erkenntnis* 44(1)](https://link.springer.com/article/10.1007/BF00172853) | 1996 | Philosophy of science | **A mechanism is identified by what it does**: the phenomenon fixes the mechanism. DOI [10.1007/BF00172853](https://link.springer.com/article/10.1007/BF00172853) |
| [Craver and Darden, *In Search of Mechanisms*, University of Chicago Press](https://openlibrary.org/isbn/9780226039794) | 2013 | Philosophy of biology | **Prediction, explanation and control**: the three aims a mechanism serves; characterizing the phenomenon as the first stage of discovery |
| [Davey Smith and Ebrahim, "'Mendelian randomization': can genetic epidemiology contribute to understanding environmental determinants of disease?," *International Journal of Epidemiology*](https://academic.oup.com/ije/article-lookup/doi/10.1093/ije/dyg070) | 2003 | Epidemiology | **Difference-making evidence**: genetic variants as instruments to test whether an exposure causes an outcome |
| [Hill, "The Environment and Disease: Association or Causation?," *Proceedings of the Royal Society of Medicine*](https://pmc.ncbi.nlm.nih.gov/articles/PMC1898525/) | 1965 | Epidemiology | **Considerations for causation**: strength, consistency, plausibility and others, weighed together |
| Machamer, Darden and Craver, "Thinking about Mechanisms," *Philosophy of Science* (DOI [10.1086/392759](https://www.cambridge.org/core/product/identifier/S0031824800058104/type/journal_article)) | 2000 | Philosophy of science | Original statement of mechanisms as entities and activities |
| Russo and Williamson, "Interpreting Causality in the Health Sciences," *International Studies in the Philosophy of Science* (DOI [10.1080/02698590701498084](https://www.tandfonline.com/doi/abs/10.1080/02698590701498084)) | 2007 | Philosophy of science | Causal claims need both difference-making and mechanistic evidence |
| [Beal et al., "Passive Propulsion in Vortex Wakes," *Journal of Fluid Mechanics* 549](https://liaolab.com/wp-content/uploads/2020/10/2006Beal_etal.pdf) | 2006 | Fluid mechanics | **Movement without effort**: a dead trout pushed upstream by swirling water |
