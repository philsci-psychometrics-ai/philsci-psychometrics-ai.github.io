---
title: "Causation and Intervention"
description: "When does a difference in the data show that one thing causes another? Hume, Lewis, and Woodward and Pearl, read for AI systems that report causes."
---

This page asks one question: **when does a difference in the data show that one thing causes another?**

AI systems for science report causes: a drug that lowers risk, a gene that drives a trait, an exposure that harms. This page covers three answers philosophers have given to what such a claim means, each with the evidence it asks for:

1. **Regularity: events like the cause are always followed by events like the effect.** A cause also precedes its effect and is contiguous with it. On this theory causation involves nothing more (Hume, 1739).
2. **Counterfactual dependence: had the cause not occurred, the effect would not have occurred.** On this view causation is a chain of such dependences (Lewis, 1973).
3. **Intervention: X causes Y when an intervention on X would change Y.** An intervention sets X and reaches Y only through X (Woodward, 2003; Pearl, 2000).

In [psychometrics](/fields/psychometrics/) and psychology, this is a question of *internal validity*: whether the treatment, and not something else, caused the difference observed.

## From association to intervention

**Hume (1739): constant conjunction.** The philosopher David Hume held that we never observe a necessary connection between cause and effect, only that events of one kind are followed by events of another. On the regularity theory that bears his name, *c* causes *e* when the two are close together, *c* comes first, and events like *c* are always followed by events like *e*. Nothing more is involved:

> In the world, there is—to use Hume’s phrase—just a “constant conjunction” between cause and effect.
>
> — [Andreas and Guenther (2026), "Regularity and Inferential Theories of Causation," SEP, §1.1](https://plato.stanford.edu/entries/causation-regularity/#HumeReguTheo)

The regularity theory makes causation something that can be read from the data, given enough of it. It cannot tell a cause from a second effect of a common cause, since a falling barometer is regularly followed by rain.

**Lewis (1973): counterfactual dependence.** In *An Enquiry concerning Human Understanding* (1748), Hume gave a second definition in the same breath as the first: a cause is something without which the effect would never have existed. The philosopher David Lewis built a theory of causation on that second clause:

> Where c and e are two distinct actual events, e causally depends on c if and only if, if c were not to occur e would not occur.
>
> — [Menzies and Beebee (2024), "Counterfactual Theories of Causation," SEP, §1.1](https://plato.stanford.edu/entries/causation-counterfactual/#CouCauDep)

The barometer does not cause the rain on this account: had the barometer been broken, the rain would have come anyway. Lewis had to rule out one tempting line of reasoning: had the barometer not fallen, the pressure would not have dropped, so the rain would not have come. That counterfactual runs backward through the common cause, and if it were allowed, every pair of effects of one cause would depend on each other.

**Woodward (2003) and Pearl (2000): intervention.** The counterfactual account says what a causal claim means without saying how to check one. The manipulability account ties the meaning to what would change under an intervention. Its working form comes from experimental design:

> The paradigmatic assertion in causal relationships is that manipulation of a cause will result in the manipulation of an effect.
>
> — Cook and Campbell (1979), quoted in [Woodward, "Causation and Manipulability," SEP, §1](https://plato.stanford.edu/entries/causation-mani/#Intr)

The philosopher James Woodward and the computer scientist Judea Pearl made the manipulation precise. An intervention is a surgical change: it sets A, and anything that then happens to B happens only by way of A. Pearl's notation separates seeing from doing. Observing a value tells you about its causes. Setting it does not:

> when we intervene, we override the normal causal structure, forcing a variable to take a value it might not have taken if the system were left alone
>
> — [Hitchcock (2018), "Causal Models," SEP, §4.7](https://plato.stanford.edu/entries/causal-models/#Inte)

In a randomized experiment, chance decides who receives the treatment, so no other cause influences both the treatment and the outcome. That is why its association can be read as an effect. In an observational study something else decides, and the association can be read as an effect only under conditions the data cannot check. The textbook by the epidemiologists Miguel Hernán and James Robins states the consequence:

> We only take our effect estimates as seriously as we take the conditions that are needed to endow them with a causal interpretation
>
> — [Hernán and Robins, *Causal Inference: What If*, §13.5, p. 177](https://miguelhernan.org/whatifbook)

<details class="worked-example">
<summary>Objections and replies</summary>

**The anthropocentrism objection to manipulability theories.** If causation is what manipulation would change, causes seem to need someone to manipulate them, yet the moon causes the tides. Woodward replies that an intervention is defined by its structure, not by whether anyone could carry it out. The claim is about what would happen to the tides if the moon's gravitational attraction were changed surgically.

**Cartwright to Woodward.** The philosopher Nancy Cartwright calls the account monolithic: it lets one mark of causation, usefulness for manipulation, override the others, such as contact or the transfer of energy. [Intervention and Use](/mechanism/intervention-and-use/) takes up one form of this objection, Hall's argument that "cause" names two relations.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Causal discovery and causal inference are the same thing."** Causal inference estimates the size of an effect given a causal structure. Causal discovery tries to learn the structure itself from data. Without assumptions about time order or functional form, the data narrow it down only to a set of graphs they cannot tell apart, and choosing among those takes knowledge of the subject. The [Causal Inference](/fields/causal-inference/) page maps the two.

**"Enough data turns association into causation."** Pearl's hierarchy says it does not, however big the data ([Models of Mechanisms](/mechanism/models-of-mechanisms/)). More data narrows the uncertainty around the association, not the gap between association and effect.

**"A counterfactual is a prediction."** A prediction is about what will be observed. A counterfactual is about what would have happened under a change that did not occur, for the same individuals. Only one of the two outcomes is ever observed for any one individual, which is why counterfactual claims rest on assumptions about the outcome that was not observed.

</details>

## Applications

- **Regularity** asks whether the reported cause is anything more than a pattern in the data, and what common cause would produce the same pattern.
- **Counterfactual dependence** asks what the claim says would have happened otherwise, and whether that was checked or only computed from a model.
- **Intervention** asks whether the evidence came from an intervention, and if not, which conditions turn the association into an effect and how they were argued.

The examples are hypothetical.

<details class="worked-example">
<summary>Mechanistic interpretability: the word the model attends to</summary>

A language model reads "Anna thanked Maria because she had helped" and is asked who had helped. In 90% of sentences like this one, the model attends most strongly to the correct name just before it answers. The report says that attending to the name causes the correct answer.

**Regularity.** Strong attention to the correct name comes just before a correct answer in nearly every case. On the regularity theory that is most of what causation requires. It would also be true if the model had already settled on the name, and the attention were a result of that.

**Counterfactual dependence.** The question is what the model would have answered, in this sentence, if it had not attended to "Maria." The record of what it did attend to cannot say.

**Intervention.** The researcher blocks attention to the correct name at the last step and changes nothing else. Accuracy falls from 90% to 86%. Blocking it from the start, for every word after the name, brings accuracy down to 50%, which is chance. The name matters, and most of its effect passes through words the model read earlier.

The strong attention at the last step was a sign of the answer more than a cause of it. An experiment that blocks one step at a time would show where the information about the name is used.

**In published work.** [Jain and Wallace (2019)](https://arxiv.org/abs/1902.10186) argued that attention is often a poor explanation of a model's output, and [Wiegreffe and Pinter (2019)](https://arxiv.org/abs/1908.04626) replied that the answer depends on what counts as an explanation and on how it is tested.

</details>

<details class="worked-example">
<summary>Machine learning: which change caused the gain</summary>

A team trains a new version of a model with three changes: more data, a longer training run and a filter that removes low-quality text. Accuracy rises by four points, and the report says that the filter caused the gain.

**Regularity.** In the team's earlier projects, filtered data and better models have gone together. The filter was always introduced along with other changes, so the pattern fits those changes equally well.

**Counterfactual dependence.** The claim is that the new version, with the extra data and the longer run but without the filter, would have been less accurate. No one trained that model, so the claim is about a case that was not observed.

**Intervention.** The team can train that model. Two versions that differ only in the filter, each trained with several random seeds, show what the filter does. The result holds with the other two changes in place. Adding the filter to the old version could give a different answer, for instance if filtering helps only when there is enough data left afterward.

</details>

<details class="worked-example">
<summary>AI safety: what makes a model flatter its users</summary>

A team compares forty language models and finds that those trained on more human ratings agree more often with users who are wrong. The report says that training on human ratings causes flattery.

**Regularity.** The pattern may hold across all forty models and still have another source. Models trained on more ratings may also be newer, larger and trained on more conversations, and any of these could produce the same pattern.

**Counterfactual dependence.** The claim is that the same model, trained on fewer ratings, would have flattered less. None of the forty was trained both ways, so the comparison uses different models in place of the one the claim is about.

**Intervention.** The team can start from one model and train several copies that differ only in the number of ratings, repeating each with different random seeds. If flattery rises with the number of ratings, the ratings cause it, for this model and this way of training. A patient cannot be treated and also left untreated, but a model can be copied before training and trained both ways.

</details>

<details class="worked-example">
<summary>Agent evaluation: agents that run the tests</summary>

A coding agent makes 200 attempts to fix bugs. In 100 of them it runs the project's tests before submitting, and 80 of those succeed. In the other 100 it submits without running the tests, and 45 succeed. The report says that running the tests causes success, so the agent should always be told to run them.

**Regularity.** The agent may run the tests only when it already has a fix that looks finished. Easy bugs would then produce both the test run and the success, as low pressure produces both the falling barometer and the rain.

**Counterfactual dependence.** The claim is that some of the 80 attempts would have failed without the test run. The logs can partly check this. In 60 of the 80, the tests passed at once and the agent changed nothing afterward. If it would otherwise have submitted at that point, it would have submitted the same code. Those 60 would then have succeeded anyway, and at most 20 depended on the test run. A tempting reply is that an agent that had not run the tests would have been a more careless agent. That changes the agent as well as the test run. It reasons backward from the missing test run to its cause, which is the step Lewis ruled out.

**Intervention.** The team can remove the test command from half of the attempts, chosen at random. Telling the agent to run the tests is a different intervention, since the instruction may change how the agent works from the first step. The instruction is what the report recommends, so it needs a group of its own.

Counterfactuals are usually about what no one can observe. Here the logs go a long way toward answering the question for 60 of the 80 successes.

</details>

<details class="worked-example">
<summary>LLM evaluation: does the judge like long answers?</summary>

A model writes two answers to each of 1,000 questions, and an LLM judge picks the better one. If length did not matter, the longer answer would win about half the time. It wins 70% of the time, and the report says that length causes the judge to prefer an answer.

**Regularity.** An answer may be longer because it covers more, and it may win because it covers more. The length and the win would then be two effects of one cause.

**Counterfactual dependence.** The claim is that a winning answer would have lost had it been shorter. That is a claim about the same content in fewer words. An answer that is shorter because it says less is a different case.

**Intervention.** Someone has to change the length and nothing else that matters to the judge, which is hard to do. Repeating sentences adds length and makes the answer tedious. Adding facts adds length and content. Suppose that each lengthened answer is compared with its own original, so that 50% would mean no effect. Answers with repeated sentences win 40% of the time, and answers rewritten in more words win 60%. Both experiments were careful, and they disagree about the direction of the effect.

Length is easy to measure and hard to change by itself. "The effect of length" has no single value until the report says how the length was changed. The team could have each answer rewritten both longer and shorter, have people confirm that the facts are the same, and ask the judge again.

Two kinds of validity are involved. Each experiment can be internally valid, so that the rewriting did cause the change in wins. Whether the rewriting changed length, and nothing else that the judge responds to, is a question of construct validity, asked here about the cause.

</details>

<details class="worked-example">
<summary>Science: an agent reporting a protective exposure</summary>

An agent mines electronic health records and finds that patients taking a common supplement have a lower rate of dementia ten years later. It fits a model adjusting for age, sex and twenty other recorded variables, finds that the association persists, and reports that the supplement protects against dementia.

**Regularity.** The association is a regularity. People who take supplements differ from those who do not in ways the records do not capture, such as diet, exercise and health-seeking behavior, any of which could produce the same pattern.

**Counterfactual dependence.** The claim is that the same patients would have had more dementia had they not taken the supplement. That outcome was not observed for anyone, so the claim rests on the patients who did not take it standing in for those who did.

**Intervention.** No one assigned the supplement. The estimate is causal only if, after adjusting for the twenty variables, takers and non-takers are exchangeable. The agent did not state that condition or argue for it, so the report is an adjusted association.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Regularity is not enough | Epidemiology's list of biases that produce associations without effects: confounding, selection, measurement error | Which bias is present in a given study |
| Counterfactual dependence | The potential outcomes framework of Neyman and Rubin, which defines an effect as a contrast between outcomes under two treatments for the same individuals | Outcomes for the treatment not received are never observed |
| Intervention | Randomized trials; target trial emulation, which designs an observational analysis as the trial it stands in for | Whether the observational data meet the trial's conditions |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Association in observational data | A regularity | "X is associated with Y; no causal claim is made." |
| Association adjusted for measured confounders | An effect, if the remaining confounding is absent | "Adjusted for L, X is associated with Y; this is the effect of X if no unmeasured common cause remains." |
| Randomized assignment | An average effect in the trial population | "Assigning X changed the rate of Y by d in this population." |
| Causal structure learned from observational data | A set of structures the data cannot distinguish | "The data are consistent with these graphs; the choice among them rests on background knowledge." |

## Limitations

The three accounts are theories of what causation is, and each faces counterexamples in the philosophical literature that this page does not cover. The account a scientist uses in practice is usually the interventionist one, with counterfactuals as its formal language. How one moves from that account to an estimate from data is the subject of a separate discipline, introduced on the [Causal Inference](/fields/causal-inference/) page.

## Open question

**Is there one relation called causation, or several?** Woodward's account rests on a single idea, what would change under an intervention. Cartwright objects that this lets one mark of causation override the others.

*In AI safety:* a report may say that the training data caused a behavior, that a prompt caused it, or that a component caused it. Do the three claims use "caused" in the same sense, and does the same kind of experiment test each of them?

---

## Textbook chapters

Hernán and Robins, *Causal Inference: What If* (Chapman & Hall/CRC, 2020). The authors keep a free, continuously revised PDF at [miguelhernan.org/whatifbook](https://miguelhernan.org/whatifbook).

| Chapter | Topics | Principle |
|---|---|---|
| 1, "A Definition of Causal Effect" | Individual and average causal effects; causation versus association | **An effect is a contrast between counterfactual outcomes**: association compares different people, causation compares the same people under two treatments |
| 2, "Randomized Experiments" | Randomization; conditional randomization; standardization; inverse probability weighting | **Randomization makes association causal**: it makes the treated and untreated exchangeable |
| 3, "Observational Studies" | Exchangeability, positivity and consistency; the target trial | **Identifiability conditions**: what an observational study must assume to stand in for an experiment |

Pearl and Mackenzie, *The Book of Why* (Basic Books, 2018), chapter 1, "The Ladder of Causation," for seeing, doing and imagining written for a general reader.

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Andreas and Guenther, "Regularity and Inferential Theories of Causation," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causation-regularity/) | rev. 2026 | Philosophy | **Regularity**: causation as constant conjunction |
| [Menzies and Beebee, "Counterfactual Theories of Causation," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causation-counterfactual/) | rev. 2024 | Philosophy | **Counterfactual dependence**: Lewis's analysis |
| [Woodward, "Causation and Manipulability," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causation-mani/) | rev. 2023 | Philosophy | **Intervention**: a cause is what changing would change the effect |
| [Hitchcock, "Causal Models," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causal-models/) | 2018 | Philosophy | **Seeing versus doing**; Markov equivalence |
| [Hume, *A Treatise of Human Nature*](https://davidhume.org/texts/t/) | 1739 | Philosophy | The regularity definition |
| [Hume, *An Enquiry concerning Human Understanding*](https://davidhume.org/texts/e/) | 1748 | Philosophy | The regularity definition restated, with a counterfactual definition given beside it |
| [Lewis, "Causation," *Journal of Philosophy* 70(17)](https://www.jstor.org/stable/2025310) | 1973 | Philosophy | Causal dependence defined by counterfactuals. DOI [10.2307/2025310](https://www.jstor.org/stable/2025310) |
| [Woodward, *Making Things Happen: A Theory of Causal Explanation*, Oxford University Press](https://academic.oup.com/book/4324) | 2003 | Philosophy | The interventionist account. DOI [10.1093/0195155270.001.0001](https://academic.oup.com/book/4324) |
| [Pearl, *Causality: Models, Reasoning, and Inference*, Cambridge University Press](https://www.cambridge.org/core/product/identifier/9780511803161/type/book) | 2000 | Computer science | The do-operator and causal graphs. DOI [10.1017/CBO9780511803161](https://www.cambridge.org/core/product/identifier/9780511803161/type/book) (2nd ed., 2009) |
| [Hernán and Robins, *Causal Inference: What If*, Chapman & Hall/CRC](https://miguelhernan.org/whatifbook) | 2020 | Epidemiology | **Identifiability conditions**: what makes an association an effect |
