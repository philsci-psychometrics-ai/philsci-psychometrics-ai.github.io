---
title: "Intervention and Use"
description: "Does removing a part show that the system uses it? Hall on dependence and production, Waters on actual difference makers, and Ritchie, Kaplan and Klein on decoding, read for machine learning research that reports what a component does."
---

This page asks one question: **does removing a part show that the system uses it?**

Remove a component and the output changes. The sentence that reports this usually says more: that the system relies on the component when it runs on its own. The two can come apart, and the gap between them has a philosophy. This page covers three ideas from the philosophy of science that mark it:

1. **Dependence and production: needing a part and being brought about by it are different relations.** That the effect would not have happened without the part is one relation; that the part brought the effect about is another (Hall, 2004).
2. **Potential and actual difference makers: what could change the outcome is not always what does.** A part that would change the outcome if you changed it is one thing; a part whose variation accounts for the variation that actually occurs is another (Waters, 2007).
3. **The decoder's dictum is false: decodable is not used.** That you can read a variable off a part's activity does not show that anything downstream reads it (Ritchie, Kaplan and Klein, 2019).

The closest idea in [psychometrics](/fields/psychometrics/) is *the causal account of validity*: whether the thing a measure is named for produces the result, or only goes with it.

## From a knockout to a role

**Hall (2004): dependence and production.** The philosopher Ned Hall argued that causation comes in two varieties. The first is counterfactual dependence: c causes e when e would not have happened without c. The second is harder to define and easy to recognize:

> we evoke it when we say of an event c that it helps to generate or bring about or produce another event e
>
> — Hall (2004), p. 225

Production is what runs along a connected process from cause to effect; dependence is what a counterfactual test detects. Hall's argument is that the two come apart in both directions. Where two causes each suffice and one acts first, the first produces the effect, but the effect depends on neither, since the second would have brought it about anyway ([Actual Causation](/causation/actual-causation/) covers such cases, and a further test that holds the second cause fixed). Where a cause works by preventing something that would have prevented the effect, the effect depends on the cause, but the cause does not produce it: a guard who stops a vandal from cutting a power line is a reason the lights stay on, and the power station is what lights them. A knockout is a counterfactual test. It establishes dependence on the part under the state the knockout imposes. Whether the part produces the effect when the system runs undisturbed is the other relation, and the knockout does not reach it.

**Waters (2007): potential and actual difference makers.** The philosopher of biology C. Kenneth Waters asked why geneticists call one gene "the" cause of a trait when many genes are needed to produce it. His answer separates two things:

> identifying a mere cause (a potential difference maker) and identifying the cause that makes the actual difference (the actual difference maker)
>
> — Waters (2007), p. 5

Every gene needed for eye color is a potential difference maker: change it and the color changes. In Morgan's flies the purple gene was the actual difference maker because it was the gene that actually varied in the population and whose variation accounted for the variation in eye color. The other genes did not vary, so differences in them could not explain the differences in eye color. The definition therefore needs a population. An actual difference maker accounts for a difference among individuals, not for a property of one. A knockout manufactures a difference that the population did not contain. It shows that the gene is a potential difference maker. Whether it is an actual one depends on whether the gene varies, and whether that variation reaches the trait, in the organisms the claim is about.

**Ritchie, Kaplan and Klein (2019): decodable is not used.** The philosophers J. Brendan Ritchie, David Kaplan and Colin Klein examined the inference behind neural decoding, which they call the Decoder's Dictum:

> if information can be decoded from patterns of neural activity, then this provides strong evidence about what information those patterns represent
>
> — Ritchie, Kaplan and Klein (2019), abstract

They argue that it is false, and that decodability is a poor guide to what the activity represents. A decoder is a reader the experimenter built. That it can recover a variable from the activity shows the variable is present in the activity. It does not show that any part of the system downstream recovers it too, or acts on it. Decodability is the weakest of the three relations on this page: a knockout at least shows dependence, while a decoder shows presence.

<details class="worked-example">
<summary>Objections and replies</summary>

**The counterfactual theorist to Hall (2004).** If the effect would not have happened without the cause, the cause is a cause. Hall grants this: dependence is causation in one sense. His point is that the word names two relations, and each can hold without the other.

**Waters (2007) to Woodward (2003).** Interventionism says what it is for a variable to be a cause, but not which of many causes made the difference that occurred. Waters offers the actual difference maker as the missing concept, added inside Woodward's framework rather than replacing it.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"No phenotype, so the gene does nothing."** Mutants without a phenotype are common, and the knockout can be the reason. El-Brolosy and colleagues found that when a mutant gene's messenger RNA is degraded, related genes are switched on and take over its function. Mutants whose gene is never transcribed escape this and show more severe defects. The null result reports how the perturbed organism responds, not whether the gene contributes in the unperturbed one.

**"It correlates with the behavior, so the system uses it."** Katz and colleagues recorded and inactivated two areas in monkeys deciding on the direction of motion. Area LIP carried strong decision-related activity and area MT weak. Silencing LIP had no measurable effect on decisions, while silencing MT impaired them. The authors conclude that a strong correlation with a decision can be a secondary signal the decision does not run through.

**"Biochemical activity is function."** The ENCODE consortium assigned function to about 80 percent of the human genome on the basis of transcription, binding and chromatin marks. Graur and colleagues replied that this counts anything a sequence does as its function. A sequence that binds a transcription factor by chance, where the binding changes nothing, has activity and no function. Their test is evolutionary: a sequence has a function only if mutation could destroy it and selection keeps it intact.

</details>

## Applications

- **Dependence and production** ask what an intervention established. Ablating, knocking out or lesioning a component shows that the output depends on it under the state imposed. A claim that the system uses the component when it runs on its ordinary inputs is a claim about what the component does in those runs, and needs evidence from them.
- **Actual difference makers** ask which population the claim is about and whether the component varies in it. A component that would change the outcome if edited, and never varies in the data, is a potential difference maker and no part of the explanation of the variation that occurs.
- **Decodability** asks who the reader is. A probe, a decoder or an explanation written from a component's activity shows that a variable is present there. Whether the system reads it is a separate question with a separate test.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: a component that seems to look up capitals</summary>

A researcher studies how a language model completes sentences such as "The capital of France is". The researcher replaces the activity of one component, H, with its average over unrelated text. The probability of the right capital falls from 90% to 30% across 150 countries. A probe trained on H's activity recovers the country almost perfectly. The report says that H is where the model looks up capitals.

**Dependence and production.** The answer depends on H when H is set to its average. H may supply the capital. It may also keep another component from overwriting a capital supplied elsewhere, in which case the answer depends on H and H does not produce it. The result also depends on the replacement: setting H to zero, to its average or to its value on another sentence are three different tests.

**Actual difference makers.** The sentences differ in their country, and the answers differ with them. To ask whether H accounts for those differences, give H the activity it had on the sentence about Japan while the model reads the sentence about France. If the answer moves from Paris to Tokyo, differences in H bring about differences in the answer among these sentences. If the answer only becomes less certain, the test has not shown that H makes the answers differ, since other components may also carry the country. Interpretability researchers call the swap activation patching.

**Decodability.** The country is written in the sentence, so a probe can recover it from many components. The probe shows that the country is present in H. It does not show that later components read it there.

A move from Paris to Tokyo also leaves open what H does. H may look up the capital, or it may pass the country along to a component that does. The report can say that the answer depends on H under this replacement and that the country is decodable from H. Where the capital is looked up was not tested.

</details>

<details class="worked-example">
<summary>AI safety: a probe that detects deception</summary>

A team trains a probe on a model's internal activity to tell honest answers from deceptive ones. It is right 95% of the time on a test set in which the model was instructed to lie in half of the conversations. The team proposes to run the probe on the deployed model and to report when the model is being deceptive.

**Dependence and production.** Nothing has been removed or changed inside the model, so neither relation has been tested. If the team erased the direction the probe reads and the model lied as often as before, the deceptive answers would not depend on it. The intact model might still use it, since another part could have taken over after the erasure.

**Actual difference makers.** In the test set, honest and deceptive conversations differ because of an instruction to lie. The probe may be reading the instruction. In deployment no one gives that instruction. Deceptive answers there have some other cause, which the test set did not include. They may also be rare. If one answer in a hundred is deceptive, a probe that is right 95% of the time raises about five false alarms for each deceptive answer it catches.

A probe is a test, and this evidence is a comparison of known groups. The psychologists Lee Cronbach and Paul Meehl accepted such comparisons as evidence, and warned that too close a match with the groups suggests the test is partly invalid, because it is meant to measure something other than membership of the group ([1955](https://psychclassics.yorku.ca/Cronbach/construct.htm)). A probe that separates instructed lies almost perfectly may be reading the instruction.

**Decodability.** The probe shows that the two kinds of conversation can be told apart from the model's activity. Whether the model uses that information when it answers is a separate question.

The report can say that the probe separates instructed lies from honest answers. Detection of deception in deployment was not tested.

</details>

<details class="worked-example">
<summary>LLM evaluation: does the assistant use its sources?</summary>

An assistant is given a web page with each of 500 questions, and it answers with a link to the page. In 96% of cases an evaluator can find the answer on the page. The team then removes the pages, and 80% of the answers stay the same. Half of the team says that the 96% shows that the assistant uses its sources. The other half says that the 80% shows that it mostly does not.

**Dependence and production.** Removing the page tests dependence, and 80% of the answers do not depend on it. The assistant may also know those answers from training. When the page is there, the answer may still come from the page, with memory ready to supply it otherwise. The second half of the team has not shown that the pages go unused.

**Actual difference makers.** This idea asks what differed among the cases that actually occurred, and whether it accounts for the differences in the answers. On the 400 questions whose answers did not change, the page and the assistant's memory seem to agree, so those questions cannot show which one the answers follow. In questions about recent events, pages say things that the assistant could not have learned. Differences between pages may account for differences between answers there.

**Decodability.** The 96% shows that a reader can find the answer on the page, and the reader is the evaluator. A link that was added after the answer was written would pass the same check.

Both halves of the team measured correctly and concluded too much. The next test leaves the page in place and changes one fact on it, such as a date. If the answer gives the new date, the assistant took it from the page.

</details>

<details class="worked-example">
<summary>Agent evaluation: the agent's notes to itself</summary>

An agent writes a plan in a notes file and reads the file before every step. With the file it completes 70% of long tasks. When the file is emptied halfway through, it completes 40%. A person who reads the notes can say what the agent will do next 95% of the time. The report says that the agent follows its plan, and that good planning is why it succeeds.

**Dependence and production.** Success depends on the file. The file may help without guiding anything. A list of finished steps would keep the agent from doing them twice, as Hall's guard keeps the lights on by stopping a vandal. The agent would be choosing its steps in some other way.

**Actual difference makers.** This idea asks what differed among the runs that actually took place. Every ordinary run has a notes file, so having one cannot explain why 70% succeed and 30% fail. What the files say does differ. To test whether that matters, the team can rerun a task that the agent failed, several times with its own plan and several times with the plan from a successful run.

**Decodability.** The evaluator can read the next step in the notes. The agent also has a record of everything it has done, and it may choose its next step from that record.

Having notes can be needed for success and still explain none of the difference between success and failure. Two tests would help. One replaces the notes with a bare list of finished steps. The other changes one line of the plan to a different, equally sensible step, and watches which step the agent takes.

</details>

<details class="worked-example">
<summary>Science: an agent reporting what a component does</summary>

An agent is given a trained model of a cell's response to perturbations and asked how it works. It ablates each internal module in turn, finds that removing module M changes the predicted response to a class of drugs, and trains a probe that recovers drug class from M's activity. It reports that the model uses M to represent drug class.

**Dependence and production.** The ablation shows that the prediction depends on M under the ablated state. Whether M contributes to the prediction on unablated inputs is production, and it has not been measured.

**Actual difference makers.** The report concerns the model's ordinary inputs. If drug class varies across those inputs and M's activity tracks it, M is a candidate actual difference maker; the ablation did not test this, since it manufactured a difference instead of using the ones present.

**Decodability.** The probe shows that drug class is present in M's activity. That the rest of the model reads it from M is the claim, and the probe is the agent's reader, not the model's.

The right report is that the prediction depends on M under ablation, and that drug class is decodable from M; whether the model uses M for drug class on its ordinary inputs was not tested.

</details>

<details class="worked-example" id="donkey-kong">
<summary>Humorous history of science: the Donkey Kong transistor</summary>

In an old joke, a scientist gives a frog treats until it learns to jump whenever someone shouts "Jump!" Then the scientist removes the frog's legs and shouts again. The frog does not move, and the scientist writes down that a frog without legs is deaf. In 2017 Eric Jonas and Konrad Kording made the same kind of mistake on purpose. They took a computer chip whose workings are completely known, the one in an early video game console, and studied it as neuroscientists study a brain. In a simulation they removed its 3,510 transistors one at a time and checked whether three games would still start. Some transistors stopped one game and not the other two, so by the usual reasoning

> perhaps there is a Donkey Kong transistor or a Space Invaders transistor
>
> — [Jonas and Kording (2017), "Could a Neuroscientist Understand a Microprocessor?," *PLoS Computational Biology*](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005268)

There is not. Each transistor does a small part of some simple operation, such as adding two numbers, and the games use those operations differently.

**Dependence and production.** The game did depend on the transistor, as the jump depended on the legs. That says the game would not start without it. It does not say what the transistor contributes, and "it produces Donkey Kong" is the wrong answer.

**Difference makers.** Removing one of these transistors would make a difference to the game. In a working chip none of them is ever missing, so they do not account for why one game is on the screen and not another. The cartridge does.

**Decodability.** The authors also tried methods that read information from the chip's activity. They found patterns, some of them real, and the patterns did not show how the chip works.

They had a predecessor. In ["Can a Biologist Fix a Radio?"](https://www.cmu.edu/biolphys/deserno/pdf/can_a_biologist_fix_a_radio.pdf) (2002), the biologist Yuri Lazebnik imagined his colleagues pulling parts out of a radio to see which ones stop the music. One team finds a long metal rod and names it the Most Important Component. A rival team finds another part and names it the Really Important Component. They argue until someone finds the switch between the two, which becomes the Undoubtedly Most Important Component. A reader who knows radios can work out that they have found the antennas for two kinds of station.

Switching off the parts of a language model one at a time is the same experiment. When a part turns out to matter for one task, the next question is what it does on all the others.

</details>

## In current practice

| Field | Where the relations came apart | What it shows |
|---|---|---|
| Decision neuroscience | [Katz et al. (2016)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4966283/): strong decision signals in LIP, no effect of inactivating it; weak signals in MT, strong effect | Correlation without dependence; a decodable signal the decision does not run through |
| Molecular genetics | [El-Brolosy et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6707827/): mutant mRNA decay triggers compensating expression; mutants without a phenotype | Weak dependence under one perturbation for a gene the organism uses |
| Genomics | [Graur et al. (2013)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3622293/) against ENCODE's 80 percent: activity assigned function without a test of consequence | Presence without use, the genome's version of the Decoder's Dictum |
| Language models | [McGrath et al. (2023)](https://arxiv.org/abs/2307.15771): ablating one attention layer led another layer to compensate | Weak dependence under ablation for a part the intact model uses |
| Language models | [Elazar et al. (2021)](https://arxiv.org/abs/2006.00995): how well a property could be decoded did not track how much removing it changed the model's predictions | Presence is a poor guide to use |
| Classical genetics | Waters (2007) on Morgan's eye-color experiments: one gene among many is "the" cause | The actual difference maker is the cause that varied in the population |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Ablation, knockout or lesion changes the output | Dependence under the imposed state | "Removing C changed Y; C's contribution on unperturbed runs was not measured." |
| Ablation or knockout leaves the output unchanged | Not that the component is unused | "Removing C did not change Y; compensation was not excluded." |
| Component's activity tracks a variable, read by a probe or decoder | The variable is present in the component | "V is decodable from C; whether the system reads V from C is untested." |
| Changing the component changes the outcome, and some of the differences in the outcome across the population come from differences in the component | An actual difference maker in that population | "In population P, differences in C caused some of the differences in Y." |
| Component's contribution measured on unperturbed runs | What the component contributed on those runs, which is evidence about production | "On the inputs tested, C contributes to Y." |

## Limitations

Hall drew his distinction for events in general. Applying it to the parts of a system running on many inputs is an extension, not his claim. Waters's definition needs differences to explain, so a single outcome has no actual difference maker. Many of the cases on this page come from neuroscience and genetics, where the same animal cannot be run twice, once with the perturbation and once without. A trained model can be run both ways. Backups and interactions between parts remain, and separating them takes interventions on several parts at once.

Which of several parts brought about one particular output is covered in [Actual Causation](/causation/actual-causation/).

## Open question

**How can production be shown, if every intervention tests dependence?** Hall found production easy to recognize and hard to define. Any experiment that changes a part also changes the system whose ordinary working is in question.

*In interpretability:* everything inside a model can be recorded while it runs undisturbed. What in that record would show that a component produced the output, and did not only accompany it?

---

## Textbook chapters

Craver and Darden, *In Search of Mechanisms* (University of Chicago Press, 2013), chapter 8, for the caveats on interference experiments: redundant parts and compensatory responses.

The *Stanford Encyclopedia of Philosophy* entry ["Counterfactual Theories of Causation"](https://plato.stanford.edu/entries/causation-counterfactual/), [§1.3](https://plato.stanford.edu/entries/causation-counterfactual/#TraPre), "Transitivity and Preemption," for the cases that drive Hall's distinction.

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Hall, "Two Concepts of Causation," in Collins, Hall and Paul (eds.), *Causation and Counterfactuals*, MIT Press, pp. 225–276](https://mitpress.mit.edu/9780262532563/causation-and-counterfactuals/) | 2004 | Philosophy | **Dependence and production**: two relations the word "cause" names |
| [Waters, "Causes That Make a Difference," *Journal of Philosophy* 104(11)](https://philsci-archive.pitt.edu/3833/) | 2007 | Philosophy of biology | **Actual difference makers**: the cause that varied in the population |
| [Ritchie, Kaplan and Klein, "Decoding the Brain: Neural Representation and the Limits of Multivariate Pattern Analysis in Cognitive Neuroscience," *British Journal for the Philosophy of Science* 70(2)](https://philsci-archive.pitt.edu/12915/) | 2019 | Philosophy of neuroscience | **The Decoder's Dictum is false**: decodability is not use |
| [Katz, Yates, Pillow and Huk, "Dissociated functional significance of decision-related activity in the primate dorsal stream," *Nature* 535](https://pmc.ncbi.nlm.nih.gov/articles/PMC4966283/) | 2016 | Neuroscience | **Correlation without causation**: inactivating the correlated area did nothing |
| [El-Brolosy et al., "Genetic compensation triggered by mutant mRNA degradation," *Nature* 568](https://pmc.ncbi.nlm.nih.gov/articles/PMC6707827/) | 2019 | Molecular genetics | **Compensation induced by the perturbation**: a mutant without a phenotype |
| [Graur et al., "On the Immortality of Television Sets: 'Function' in the Human Genome According to the Evolution-Free Gospel of ENCODE," *Genome Biology and Evolution* 5(3)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3622293/) | 2013 | Genomics | **Activity is not function**: the causal-role concept counts anything a sequence does |
| [McGrath et al., "The Hydra Effect: Emergent Self-Repair in Language Model Computations"](https://arxiv.org/abs/2307.15771) | 2023 | Machine learning | **Self-repair**: another layer compensates when one is ablated |
| [Elazar, Ravfogel, Jacovi and Goldberg, "Amnesic Probing: Behavioral Explanation with Amnesic Counterfactuals," *Transactions of the Association for Computational Linguistics* 9](https://arxiv.org/abs/2006.00995) | 2021 | Natural language processing | **Decodable is not used**: a test that removes the property and measures the change in behavior |
| [Menzies and Beebee, "Counterfactual Theories of Causation," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causation-counterfactual/) | rev. 2024 | Philosophy | The preemption cases behind the two concepts |
| [Jonas and Kording, "Could a Neuroscientist Understand a Microprocessor?," *PLoS Computational Biology* 13(1)](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005268) | 2017 | Neuroscience | **Methods tested on a known system**: removing parts of a chip finds dependence and not function |
| [Lazebnik, "Can a Biologist Fix a Radio? Or, What I Learned While Studying Apoptosis," *Cancer Cell* 2(3); reprinted 2004](https://www.cmu.edu/biolphys/deserno/pdf/can_a_biologist_fix_a_radio.pdf) | 2002 | Biology | **An essential part is not yet an explanation**: a satire of removing components |
