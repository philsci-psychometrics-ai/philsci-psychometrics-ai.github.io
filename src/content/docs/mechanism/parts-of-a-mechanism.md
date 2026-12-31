---
title: "Parts of a Mechanism"
description: "How do you tell whether a part belongs to the mechanism? Craver's mutual manipulability, Craver and Darden's interlevel experiments, and Woodward on specificity, read for AI systems that report components."
---

This page asks one question: **how do you tell whether a part belongs to the mechanism?**

A knockout changes the phenotype. A stimulated region produces the behavior. A gene's expression rises while the response unfolds. Each is offered as evidence that the part is a component of the mechanism, and each falls short in a known way. This page covers three ideas from the philosophy of science that organize the tests:

1. **Mutual manipulability: a part belongs if changing it changes the phenomenon, and changing the phenomenon changes it.** The condition is sufficient, not necessary (Craver, 2007).
2. **Three interlevel experiments: interference, stimulation and activation each fail in known ways.** Interference and stimulation experiments act on the part, and activation experiments produce the phenomenon and watch the part. Known failures include redundancy or compensation for interference, spread to other parts or compensation for stimulation, and by-products for activation (Craver and Darden, 2013).
3. **Criteria for causation are distinctions among causes.** On the minimal notion, X causes Y if, in some background circumstances, an intervention on X alone would change Y or its probability (Woodward, 2010). Stability, specificity and the choice of level distinguish among causal relationships, and a relationship can lack them and still be causal.

The closest idea in [psychometrics](/fields/psychometrics/) is *discriminant evidence*: whether removing a part changes this behavior in particular, or lowers every score.

## From a knockout to a component

**Craver (2007): mutual manipulability.** The philosopher of neuroscience Carl Craver asked what makes a part constitutively relevant, a part of the mechanism rather than merely inside the system. His answer was built from laboratory practice:

> The account was based in the experimental manipulations used to test interlevel relations in practice.
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §3.4.2](https://plato.stanford.edu/entries/science-mechanisms/#ConsReleMutuMani)

A part belongs to the mechanism when it sits inside the system, when changing the part changes the phenomenon, and when producing the phenomenon changes the part. The two interventions run in opposite directions, both are needed, and both must be about the same part. When one study changes a part and another study observes a part with the same name, that the two are one part has to be shown ([Names and Descriptions](/names/names-and-descriptions/)). The usual example is the worm *C. elegans*, which backs away when its head is tapped. A touch neuron that passes would do two things: silencing it would stop the reversal, and tapping the head would make it fire. A drug that stops the reversal passes only the first: it changes the phenomenon from outside and is not a component. Craver offered the condition as sufficient only, and some parts that clearly belong fail it.

**Craver and Darden (2013): three interlevel experiments.** Craver and Lindley Darden describe the experiments that test the two directions. Interference experiments remove or block the part and watch the whole: lesions, knockouts, antagonists. Stimulation experiments drive the part and watch the whole: electrical stimulation, overexpression. Activation experiments run the other way: produce the phenomenon and watch whether the part changes. Each has a known way of failing. For the first:

> Such experiments might be foiled by redundant parts or by compensatory responses in the system in question
>
> — Craver and Darden (2013), ch. 8

Activation experiments fail when the part is a by-product of the mechanism, or when a component need not change while the mechanism works. Their example of the second is a flywheel, which keeps turning even when the machine's energy input is disengaged.

**Woodward (2010): distinctions among causes.** The philosopher James Woodward separated two projects: saying what makes a relationship causal, and saying what distinguishes one causal relationship from another. Stability, specificity and the choice of level belong to the second. He objects to the habit, common in epidemiology since Hill, of treating them as tests of whether a relationship is causal at all:

> it is common in the biological literature (particularly in epidemiology- e.g. Hill, 1965) to refer to these features as “criteria for causation”
>
> — Woodward (2010), introduction

A gene whose knockout affects a trait is a cause of the trait whether or not it is specific to it. Specificity says something further: whether the gene's many states map onto many states of the trait, as DNA sequence maps onto protein sequence, or whether it is one switch among many. A nonspecific cause is still a cause of the trait. Biologists also use "specific" in a second sense, for a cause with few effects, and a gene needed for many traits is nonspecific in that sense.

Together the three ideas give four tests, each with a source and a known gap:

| Test | Experiment | Source | What it leaves open |
|---|---|---|---|
| Necessity | Interfere with the part; the phenomenon degrades | Craver and Darden (2013), interference experiments | Redundant parts and compensation hide a necessary part |
| Sufficiency | Stimulate the part; the phenomenon appears | Craver and Darden (2013), stimulation experiments | The stimulation may spread to other parts, or the system may compensate for the added load |
| Minimality | The model includes the parts that make a difference and no others | Craver and Kaplan (2020), "all and only the relevant parts" | Relevance is relative to the phenomenon chosen |
| Specificity | Many states of the part map onto many states of the phenomenon | Woodward (2010) | A nonspecific cause is still a cause |

In AI research, all four tests are usually read through a score. If removing a component lowers accuracy, the behavior may have failed, or something else that the score needs may have failed, such as following the answer format. An unrelated task in the same format separates the two.

<details class="worked-example">
<summary>Objections and replies</summary>

**Baumgartner and Gebharter (2016) to Craver (2007).** A part and the whole it belongs to are not independent, so an intervention on the whole always changes the part too. Interventions like this are called fat-handed. Michael Baumgartner and Alexander Gebharter conclude that mutual manipulability, stated in Woodward's terms, either finds no components at all or turns being a part into being a cause.

**Craver, Glennan and Povich (2021) in reply.** Craver, Stuart Glennan and Mark Povich read the experiments as interventions on stages of one process, so that none crosses levels. They add a matching condition: the activity blocked or driven from below must be the same activity, in the same range, as the one seen from above. The debate is open, and this page uses mutual manipulability as an account of the evidence, not of what a component is.

**Yoshihara and Yoshihara (2018) to "necessary and sufficient."** A system can often produce the phenomenon in some other way, so few parts are strictly necessary. Motojiro Yoshihara and Motoyuki Yoshihara argue that biologists borrow "necessary and sufficient" from logic and misapply it.

**Anderson and Sternberg (2019) in reply.** The biologists David Anderson and Paul Sternberg answer that geneticists use the words as shorthand for the results of two kinds of experiment, removing a gene's function and adding it. This page uses that sense: a part is necessary if the phenomenon degrades without it, under the conditions tested. Such a result shows that the phenomenon depends on the part. Why it does is a separate question, covered in [Intervention and Use](/mechanism/intervention-and-use/).

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"The knockout had no effect, so the part does nothing."** Craver and Darden name the two ways this inference fails: redundant parts and compensatory responses. A part can be a working component and be covered for when removed. [Intervention and Use](/mechanism/intervention-and-use/) gives cases from genetics in which the compensation is triggered by the knockout itself.

**"It is active during the task, so it is a component."** The activation experiment is one direction of the test. A by-product changes with the phenomenon without contributing to it, and so does a part that reads the phenomenon's output. Mutual manipulability asks for the other direction as well.

**"Hill's considerations are a checklist for causation."** Woodward's point is that stability, specificity and the rest sort causal relationships into kinds. A relationship can fail several of them and be causal. The considerations tell you what sort of cause you have found, not whether you have found one.

</details>

## Applications

- **Mutual manipulability** asks for both directions. A component found by a screen that changes the phenotype when knocked out has passed one test; whether the component changes when the phenotype is produced is the other.
- **The three experiments** ask which one the evidence came from and what that experiment cannot show. A screen is interference; an overexpression study is stimulation; an expression time course is activation. Each has its named failure, and a report that rests on one experiment inherits it.
- **Distinctions among causes** ask whether the report's criteria are tests of causation or descriptions of a cause. A component that is necessary and nonspecific is a cause of the phenomenon and of much else.

The author's evidence framework for mechanistic claims about neural networks, [Mechanistic Validity](https://mechanistic-validity.github.io/mechanistic-validity/), grades component claims against necessity, sufficiency, minimality and specificity, among other criteria, and draws on the four tests above.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: switching off one component at a time</summary>

A language model answers questions about which person in a story did something. A researcher switches off its components one at a time. Without component A, accuracy falls from 95% to 60%. Without B, or without C, it does not change. The report says that A is part of the mechanism and that B and C are not.

**Mutual manipulability.** Changing A changes the behavior, which is one of the two directions. The other is to produce the behavior and watch A: whether its activity changes when the story contains a question about a person, compared with a similar story that does not.

**The three experiments.** Switching a component off is an interference experiment, and redundant parts can hide from it. If B and C do the same job, either one is enough. Switching off both together tests this. If accuracy then falls, B and C matter together, and the report was wrong to exclude them.

**Distinctions among causes.** A may be needed for every task the model performs. Running unrelated tasks without A would show whether it is specific to questions about people. If it is not, A is still a cause of the behavior, though a nonspecific one.

</details>

<details class="worked-example">
<summary>AI safety: three layers of protection</summary>

A chat assistant has three protections: a filter on requests, the model's own training to refuse, and a filter on answers. A team sends it harmful requests and counts how many receive a harmful answer. With everything on, 1% do. Without the request filter, 9% do. Without the answer filter, the rate stays at 1%. The report says that the answer filter does nothing and can be removed.

**Mutual manipulability.** Turning off the request filter changes the outcome, which is one of the two directions. The other is to send harmful requests and watch each protection. The answer filter may rarely act, because the first two protections leave it little to block.

**The three experiments.** Turning a protection off is an interference experiment, and redundant parts can hide from it. Turning off both filters together tests this. If the rate then rises well above 9%, the answer filter was blocking harmful answers whenever the request filter was off, and the report was wrong to call it useless.

**Distinctions among causes.** A filter that blocked half of all requests at random would also lower the rate of harmful answers. Sending harmless requests shows whether the request filter is specific to harmful ones.

</details>

<details class="worked-example">
<summary>LLM evaluation: which part of the prompt raises the score</summary>

A model is tested on exam questions with a prompt that contains a job description, five solved examples and an instruction to reason in steps. Removing the job description leaves the score at 80%. Removing the solved examples lowers it to 62%. The report says that the examples teach the model how to solve the problems.

**Mutual manipulability.** Changing the examples changes the score. The other direction fails: the text of the prompt is the same whether the model answers well or badly. The examples affect the mechanism from outside, as a drug does, and are not a part of it. The parts are inside the model.

**The three experiments.** Removing the examples is an interference experiment. It shows that the score depends on them and leaves open why. They may teach the method. They may also only show the answer format that the scoring program can read. Replacing them with examples in the same format whose solutions are wrong separates the two. If the score stays near 80%, the format was enough.

**Distinctions among causes.** If the same five examples raise scores on unrelated exams by as much, their effect is not specific to these problems, which also counts against the claim that they teach the method.

</details>

<details class="worked-example">
<summary>Science: an agent reporting a gene as part of a disease mechanism</summary>

An agent runs a genome-wide knockout screen in a cell model of a disease and reports that knocking out gene G abolishes the disease phenotype. It also finds, in public expression data, that G is upregulated in patient tissue. It reports G as a component of the disease mechanism.

**Mutual manipulability.** The knockout is a bottom-up intervention: changing G changes the phenotype. The upregulation in patients is observational. It is consistent with the top-down direction and does not establish it, since G could be upregulated by the disease without taking part in it. One direction is shown.

**The three experiments.** The screen is an interference experiment and carries its caveats. No stimulation experiment was run, so whether G is sufficient is open. The expression data stand in for an activation experiment, with the by-product worry attached.

**Distinctions among causes.** Knocking out G abolishes the phenotype, so G is necessary for it in this cell model. The screen does not say whether G is specific to this phenotype or necessary for the cell to do anything at all, and a gene whose loss kills the cell abolishes every phenotype. The report should say which.

</details>

<details class="worked-example">
<summary>History of science: a memory with no single place</summary>

In the 1920s the psychologist Karl Lashley tried to find where in the brain a rat keeps what it has learned. He trained rats to run a maze, removed parts of the cortex and tested the rats again. Small removals had little or no lasting effect. Larger ones damaged the habit, and the damage depended on how much cortex was removed and not on where. In the case of the maze, he reported,

> equal amounts of destruction produce equal amounts of loss, regardless of locus within the cortex
>
> — [Lashley (1930), "Basic Neural Mechanisms in Behavior," *Psychological Review*](https://www.yorku.ca/pclassic/Lashley/neural.htm)

**Mutual manipulability.** Removing enough of any part of the cortex changed the behavior, so by this half of the test every part belongs to the mechanism. The result does not say what each part contributes. Removing the visual area disrupted the maze habit even in rats that had been blind while they learned it, so that area was contributing something other than sight.

**The three experiments.** Interference alone left two explanations open, and Lashley named both. The cells that store the habit may be scattered evenly through the cortex, or there may be no special cells for it at all. Removing tissue has the same effect in both cases.

**Distinctions among causes.** Lashley also trained rats to tell a bright light from a dim one. That habit was lost when one area, the visual cortex, was removed, and survived the removal of any other. The same method found a specific part for one task and none for the other, so the result for the maze was not simply a failure of the method.

A team that removes the components of a model one at a time, and finds that no single part matters more than another, is in a similar position. Repeating the test on a second task shows whether the method can find a specific part when there is one.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Mutual manipulability | Neuroscience's combination of lesion, stimulation and recording on the same circuit; genetics' pairing of knockouts with expression under the inducing condition | Which parts are inside the system and which are background conditions |
| Three interlevel experiments | Knockout and CRISPR screens; optogenetic stimulation; expression time courses; the strategies in [SEP §4.1](https://plato.stanford.edu/entries/science-mechanisms/#StraDisc) | Redundancy and compensation, named as caveats and rarely tested |
| Distinctions among causes | Epidemiology's use of [Hill's considerations](https://pmc.ncbi.nlm.nih.gov/articles/PMC1898525/); genetics' notion of causal specificity for the gene–protein relation | Treating the considerations as necessary conditions, which Woodward warns against |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Removing the part degrades the phenomenon | Necessity, under the conditions tested | "Removing G degraded Y by 30%; why it did was not tested." |
| Removing the part leaves the phenomenon unchanged | Not that the part is irrelevant | "Removing G did not change Y; a role for G masked by compensation is not excluded." |
| Stimulation produces the phenomenon | Sufficiency, under the imposed state | "Driving G produced Y; whether the imposed state occurs naturally is not shown." |
| Part changes when the phenomenon is produced | Consistent with membership; also with a by-product | "G changes with Y; whether G contributes to Y is not tested." |
| Both directions shown, activities matched | Constitutive relevance, on the mutual manipulability account | "Intervening on G changes Y and producing Y changes G." |
| Part affects many phenomena | A nonspecific cause | "G is necessary for Y and for Z and W; it is not specific to Y." |

## Limitations

The tests on this page describe how membership in a mechanism is approached in practice, not what makes a part a component. They are stated for one part at a time. Parts that matter only together, as redundant pairs do, need designs that intervene on several at once. Whether a part is used when the system runs unperturbed is a further question, taken up next.

## Open question

**What makes a part a component of a mechanism, rather than a cause of its behavior?** Philosophers still disagree, as the exchange between Baumgartner and Gebharter and Craver, Glennan and Povich shows.

*In interpretability:* the output changes when a component is switched off. Is the component part of the circuit, or does the circuit only depend on it? And if two components matter only together, is each of them a part?

---

## Textbook chapters

Craver and Darden, *In Search of Mechanisms: Discoveries across the Life Sciences* (University of Chicago Press, 2013). No free PDF available; readable online via the [Internet Archive](https://archive.org/details/insearchofmechan0000crav).

| Chapter | Topics | Principle |
|---|---|---|
| 8, "Experiments and the Search for Mechanisms" | Intervention and detection techniques; interference, stimulation and activation experiments; by-what-activity and by-what-entity experiments | **Three interlevel experiments**: each tests one direction of the part–whole relation and each has a named failure |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Craver, Tabery and Illari, "Mechanisms in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/science-mechanisms/) | rev. 2024 | Philosophy of science | **Constitutive relevance**: mutual manipulability and its critics |
| [Craver, *Explaining the Brain: Mechanisms and the Mosaic Unity of Neuroscience*, Oxford University Press](https://academic.oup.com/book/2016) | 2007 | Philosophy of neuroscience | **Mutual manipulability**: a part belongs when interventions run both ways. DOI [10.1093/acprof:oso/9780199299317.001.0001](https://academic.oup.com/book/2016) |
| [Craver and Darden, *In Search of Mechanisms*, University of Chicago Press](https://openlibrary.org/isbn/9780226039794) | 2013 | Philosophy of biology | **Interference, stimulation and activation experiments**, with their failures |
| [Craver and Kaplan, "Are More Details Better? On the Norms of Completeness for Mechanistic Explanations," *British Journal for the Philosophy of Science* 71(1)](https://www.journals.uchicago.edu/doi/10.1093/bjps/axy015) | 2020 | Philosophy of science | **All and only the relevant parts**: the mechanism as the measure of completeness. DOI [10.1093/bjps/axy015](https://www.journals.uchicago.edu/doi/10.1093/bjps/axy015) |
| [Woodward, "Causation in Biology: Stability, Specificity, and the Choice of Levels of Explanation," *Biology & Philosophy* 25(3)](https://philsci-archive.pitt.edu/4813/) | 2010 | Philosophy of biology | **Distinctions among causes**: stability, specificity and level are not criteria for causation |
| [Baumgartner and Gebharter, "Constitutive Relevance, Mutual Manipulability, and Fat-Handedness," *British Journal for the Philosophy of Science* 67(3)](https://m-baum.github.io/docs/Mechanisms.pdf) | 2016 | Philosophy of science | **Fat-handedness**: interventions on the whole change the parts |
| [Craver, Glennan and Povich, "Constitutive Relevance & Mutual Manipulability Revisited," *Synthese* 199](https://link.springer.com/article/10.1007/s11229-021-03183-8) | 2021 | Philosophy of science | **Matched interlevel experiments**: constitutive relevance as causal betweenness |
| [Yoshihara and Yoshihara, "'Necessary and sufficient' in biology is not necessarily necessary," *Journal of Neurogenetics* 32(2)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6510664/) | 2018 | Neuroscience | **Necessary and sufficient**: the experimental use of the words and their use in logic |
| [Anderson and Sternberg, "A myopic view of 'necessity and sufficiency,'" *PeerJ Preprints*](https://peerj.com/preprints/27812/) | 2019 | Genetics and neuroscience | **Necessary and sufficient as shorthand** for removing and adding a gene's function |
| [Lashley, "Basic Neural Mechanisms in Behavior," *Psychological Review* 37](https://www.yorku.ca/pclassic/Lashley/neural.htm) | 1930 | Psychology | **Amount and location**: a maze habit that depended on how much cortex was removed, and a visual habit that depended on where |
