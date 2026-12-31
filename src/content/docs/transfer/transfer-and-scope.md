---
title: "Transfer and Scope"
description: "When does a result found in one setting hold in another? External validity, Steel's extrapolator's circle, Cartwright's capacities and Pearl and Bareinboim's transportability, read for AI systems whose findings are used outside the setting that produced them."
---

This page asks one question: **when does a result found in one setting hold in another?**

AI systems for science produce results in one setting that are meant to be used in another: a drug effect found in cell lines and applied to patients, a model validated in one hospital and deployed in a second, a benchmark score read as a capability in the world. This page covers three ideas from the philosophy of science and [causal inference](/fields/causal-inference/) about what stands between a result and the setting it is used in:

1. **External validity: does the result hold beyond where it was tested?** A test establishes the effect in the population tested. Any claim beyond it needs a further argument (Campbell, 1957).
2. **The extrapolator's circle: checking that a model resembles its target requires studying the target.** If the target could be investigated that way, there would be no reason to study the model (Steel, 2008).
3. **Capacities and transportability: transfer is licensed by stable capacities or known differences.** A cause with a capacity continues to contribute to its effect when disturbing factors are present, which gives some reason to expect it to act in a new population (Cartwright, 1989). When the differences between two populations are encoded in a selection diagram, the diagram decides whether the effect in the target can be inferred from the study (Pearl and Bareinboim, 2014).

In [psychometrics](/fields/psychometrics/) and psychology, this is a question of *external validity*: whether a result holds beyond the population and setting that produced it.

## From test population to target

**Campbell (1957): external validity.** The social scientist Donald Campbell introduced the term for the reach of an experimental result beyond the population and setting in which it was obtained. A randomized trial is the standard of evidence in medicine, and philosophers of medicine point out how little it establishes about anyone outside it.

> the RCT can only establish that the treatment is effective in the test population
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §5](https://plato.stanford.edu/entries/medicine/#RandContTriaEvidBaseMedi)

The entry's examples are ordinary. Trials often exclude elderly patients and patients with other conditions, and the treatment is then marketed to them. The inference from the trial to the people who receive the treatment rests on clinical judgment.

> Typical test populations differ from the target populations
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §5](https://plato.stanford.edu/entries/medicine/#RandContTriaEvidBaseMedi)

**Steel (2008): the extrapolator's circle.** The philosopher Daniel Steel stated the problem for animal models, and it applies to any model studied in place of a target.

> What is true of a model can be presumed to be true of the target only to the extent that the model is similar to the target in relevant respects.
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §6](https://plato.stanford.edu/entries/medicine/#AnimMode)

The difficulty is that the model is studied because the target is hard to study. Checking the similarity directly would mean studying the target.

> To do so, we would have to investigate whether the target is relevantly similar to the model; but if we could do so, there would be no reason to study the model in the first place.
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §6](https://plato.stanford.edu/entries/medicine/#AnimMode)

Steel's way out is comparative process tracing: compare the causal process in model and target only at the stages where they are likely to differ, on the assumption that differences matter only downstream of where they occur.

> comparative process tracing avoids the extrapolator’s circle by demanding processes to be compared only at stages where they are likely to differ
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §6](https://plato.stanford.edu/entries/medicine/#AnimMode)

**Cartwright (1989), and Pearl and Bareinboim (2014): transfer is licensed by stable capacities or known differences.** The philosopher Nancy Cartwright grounds transfer in stable causal powers. A cause with a capacity keeps contributing to its effect when other factors interfere, so evidence that it has the capacity is some reason to expect it to act in a new population.

> If C has a causal capacity to bring about E, then C causes E in a somewhat stable or invariant manner.
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §6](https://plato.stanford.edu/entries/medicine/#AnimMode)

The computer scientists Judea Pearl and Elias Bareinboim gave the problem a formal treatment. They define transportability as

> a license to transfer causal effects learned in experimental studies to a new population, in which only observational studies can be conducted
>
> — [Pearl and Bareinboim (2014), *Statistical Science*, p. 1](https://arxiv.org/pdf/1503.01603#page=1)

Their method encodes what is known about how two populations differ in a selection diagram, and decides from the diagram, before any data are seen,

> whether causal effects in the target population can be inferred from experimental findings in the study population
>
> — [Pearl and Bareinboim (2014), p. 1](https://arxiv.org/pdf/1503.01603#page=1)

**When a score falls in a new setting.** The ability may be lower there, or the test may work differently there. Suppose a model's score falls from 80% to 65% when a benchmark is translated. Analysis of differential item functioning asks which questions are harder than the overall difference predicts, and those can be checked for a bad translation ([AERA, APA and NCME, 2014, p. 51](https://www.testingstandards.net/open-access-files.html)). A question that stands out is not always a faulty one, and the analysis cannot reveal a flaw that makes every question harder by the same amount.

<details class="worked-example">
<summary>Objections and replies</summary>

**LaFollette and Shanks (1997) on animal models.** Hugh LaFollette and Niall Shanks argue that animal models can serve only as sources of hypotheses to be tested in humans. Steel replies that their condition is too strict and that the answer depends also on how strong a claim is being exported: the claim that a stated percentage of a population will show poisoning is stronger than the qualitative claim that a substance is poisonous.

**Pearl and Bareinboim (2014) on mechanisms.** Pearl and Bareinboim hold that a transfer is licensed only by knowing the mechanisms that make the two populations differ.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"A held-out test set shows the result generalizes."** A test set drawn from the same population as the training data checks the result in that population. The question of the target remains.

> the RCT can only establish that the treatment is effective in the test population
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §5](https://plato.stanford.edu/entries/medicine/#RandContTriaEvidBaseMedi)

**"Transfer requires the target to be identical to the model."** Steel's process tracing requires comparison only where the two are likely to differ, and Pearl and Bareinboim's method allows known differences, provided they are encoded and the effect can still be derived.

**"There is a general rule for when model studies count."** The SEP entry concludes that the value of animal models must be judged case by case.

> there is no general answer to the question whether or not animal studies are valuable from a purely epistemic (as opposed to ethical, economic, or combined) view
>
> — [Reiss and Ankeny (2016), "Philosophy of Medicine," SEP, §6](https://plato.stanford.edu/entries/medicine/#AnimMode)

</details>

## Applications

- **External validity** asks whether a result was tested in the population it will be used on, or only in the one that produced it.
- **Steel** asks how the similarity between a proxy setting and the target is known, and whether the proxy and target were compared at the stages where they are likely to differ.
- **Cartwright, and Pearl and Bareinboim** ask whether the factor behind a result has a stable capacity or produces its effect only against a particular background, and what differences between the two settings are known and whether they permit the result to be carried over.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: a circuit found on one kind of sentence</summary>

Researchers study how a language model decides who receives something. They use 1,000 sentences built on one pattern: "When Anna and Ben went to the shop, Ben gave a book to." They find a small circuit of connected components that, working alone, does 90% as well as the whole model. The report describes how the model keeps track of who receives what.

**Campbell.** The result holds for sentences with this pattern. The report's claim is about a much larger set, which includes news stories, dialogue and names that are introduced several lines earlier.

**Steel.** One way to argue for the larger claim is to say that the pattern resembles ordinary text in the ways that matter. Finding out which ways matter requires studying how the model handles ordinary text, which the pattern was chosen to avoid.

**Cartwright, Pearl and Bareinboim.** The circuit may do the same work elsewhere, with other components helping or interfering. The researchers can list what differs: the length of the text, the distance between the names, and whether a name is repeated. Changing one of these at a time would show where the circuit stops being enough.

On sentences taken from novels, the circuit alone does 45% as well as the whole model. The finding about the pattern still stands. Describing it as a circuit for sentences of this kind would state what was shown.

**In published work.** [Wang and colleagues (2022)](https://arxiv.org/abs/2211.00593) described a circuit for sentences like these. [Nainani and colleagues (2024)](https://arxiv.org/abs/2411.16105) tested it on variants of the pattern and found that, unlike the circuit in this example, it carried over well.

</details>

<details class="worked-example">
<summary>Machine learning: a speech recognizer moved to phone calls</summary>

A new training technique lowers a speech recognizer's error rate from 8% to 5% on recordings of people reading sentences aloud. A company wants to use the technique for its customer phone calls.

**External validity.** The experiment establishes the gain for read sentences. Phone calls have noise, interruptions and unfinished sentences.

**Steel.** Read sentences were used because the correct words are already known, while phone calls have to be written down by hand. Comparative process tracing would look at the stages where the two are likely to differ. If the technique works by helping with rare words, calls and readings may be alike in what matters. If it works by using very clean sound, they are not.

**Cartwright.** A gain that appears across many accents, microphones and model sizes is some evidence of a stable capacity. A gain that appears with one microphone may depend on it.

**Pearl and Bareinboim.** Suppose noise is the only difference that affects the gain. If the team knows how the gain changes with noise, and how noisy the calls are, it can calculate the gain on calls from the experiment on readings. If other differences matter and nothing is known about them, it has to test the technique on calls.

</details>

<details class="worked-example">
<summary>AI safety: a training method tested on a small model</summary>

A new training method lowers a small language model's rate of harmful answers from 10% to 1%. The team proposes to use it on a model a hundred times larger, and does not plan to test it there first.

**External validity.** The experiment establishes the effect for the small model and the prompts it was tested on. The larger model is a different population.

**Steel.** The small model was studied because experiments on the large one are expensive. Knowing that the two are alike in the relevant respects would take experiments on the large one. Comparative process tracing would look only where they are likely to differ, for instance at whether the large model, partway through the training, refuses harmful requests in general or only requests worded like the training examples.

**Cartwright.** If the method worked in small models of several sizes, trained on different data, that is some evidence of a stable capacity. If it worked in only one of them, it may depend on something particular to that model.

**Pearl and Bareinboim.** The team would write down how the two models differ and which differences could change the effect. The diagram then shows whether the effect in the large model can be derived from the small-model experiment and what can be observed about the large model, or whether the experiment has to be repeated.

</details>

<details class="worked-example">
<summary>Agent evaluation: every task starts with a clean folder</summary>

An office agent completes 90% of 400 benchmark tasks. A company checks that the tasks are of the same kind as its own, and they are, so its report expects 90%. In the benchmark, every task starts with a fresh copy of the files. At the company, the agent will do twenty tasks a day in one shared folder.

**External validity.** The benchmark tested tasks that begin in a clean folder. After the first task of the day, the company's tasks may no longer begin in one.

**Steel.** Comparative process tracing looks at the stages where the two settings are likely to differ. The tasks, the tools and the agent are the same. What differs is what the previous task left behind. The benchmark's own recordings can show it. Comparing the folder before and after each run reveals that in 5% of runs the agent damaged a file that had nothing to do with the task. No one had noticed, because the grader checks only the answer.

**Cartwright.** Success stayed near 90% across many kinds of task, which is some evidence of a stable capacity. The state of the folder never varied, so the benchmark gives no evidence that the capacity survives a damaged one.

**Pearl and Bareinboim.** If each run has a 5% chance of leaving damage, independently of the others, and no one repairs it, the chance that the folder is still intact after twenty tasks is 36%. To calculate the company's success rate, the team also needs to know how the agent does when it starts in a damaged folder.

The tasks can be the same and the result can still fail to carry over. Running the 400 tasks many times, in shuffled chains of twenty without a reset, and comparing success by position in the chain would supply what is missing.

</details>

<details class="worked-example">
<summary>LLM evaluation: a prompt that helped the old model</summary>

A company finds that adding "work through the problem in steps" raises model A's score from 70% to 78%. It is moving to model B, and its report expects the same eight points. Without the instruction, model A writes out steps in 10% of its answers. With it, model A does so in 90%.

**External validity.** The instruction was worth eight points to model A on these problems. Model B is a different population.

**Steel.** Checking everything about model B would mean repeating the study on it. Comparative process tracing asks at which stage the two models are likely to differ. One such stage is whether they write out steps without being asked. The company reads 100 of model B's ordinary answers, and 95 already contain steps.

**Cartwright.** Writing out steps may have a stable capacity to help both models. The instruction can still add little to model B, because the steps are already there. A result of no gain would not show that steps are useless to model B.

**Pearl and Bareinboim.** With two assumptions the gain can be calculated. Suppose that the instruction works only by producing steps, and that steps help both models equally. In model A the instruction added steps to 80% of the answers and eight points to the score, which is one point for every 10%. In model B it can add steps to only about 5%, so the gain would be about half a point.

The capacity can carry over while most of the gain does not, because model B already writes the steps. Asking model B to answer without steps would test the second assumption. If steps help both models equally, its score should drop by nine or ten points.

</details>

<details class="worked-example">
<summary>Science: an agent extrapolating from cell lines to patients</summary>

An agent analyzes a large screen of cancer cell lines and finds that a drug kills cells carrying a particular mutation far more often than cells without it. It reports that patients with the mutation should receive the drug.

**External validity.** The screen establishes the effect in the cell lines. Patients' tumors grow in a body, with blood supply, immune cells and drug metabolism that a dish lacks.

**Steel.** Cell lines are studied because patients cannot be screened against hundreds of drugs. Knowing the lines resemble patients in the relevant respects would take patient data. Comparative process tracing would compare the two at the stages likely to differ, such as whether the drug reaches the tumor at the concentration used in the dish.

**Cartwright.** If the mutation confers sensitivity as a capacity, the effect should persist across the many genetic backgrounds in the screen. If it appears only in lines of one tissue type, it may depend on that background.

**Pearl and Bareinboim.** A selection diagram would mark where cell lines and patients differ, for instance in metabolism and tumor environment. It then says whether the effect in patients can be computed from the screen together with observational patient data, or cannot be obtained without a trial.

</details>

<details class="worked-example">
<summary>History of science: Google Flu Trends and a new virus</summary>

In 2008 Google launched Google Flu Trends, which estimated how much flu there was in the United States from what people searched for. Its estimates followed the official figures closely, with a correlation of 0.91 from 2003 to early 2009. Then a new flu virus, H1N1, arrived in the spring of 2009. In its first wave the correlation fell to 0.29. Every year used to build the model had been a year of ordinary seasonal flu, so nobody knew whether it would work for any other kind. As the later evaluation put it,

> in the absence of non-seasonal flu outbreaks, there was no way to test this hypothesis
>
> — [Cook, Conrad, Fowlkes and Mohebbi (2011), "Assessing Google Flu Trends Performance in the United States during the 2009 Influenza Virus A (H1N1) Pandemic," *PLoS ONE*](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0023610)

**Campbell.** The model had been checked on a flu season that was held out while it was built, and its estimates were accurate. That season was still seasonal flu. The check showed that the model worked for another year of the same kind.

**Steel.** Testing whether searches would follow a new virus required the official figures for that virus, and the purpose of the searches was to estimate those figures before they were available.

**Cartwright, Pearl and Bareinboim.** The model relied on a link between being ill and searching for certain words. About 42% of its searches were about complications such as pneumonia, and during the outbreak people searched for those less than before. The virus also came in spring and summer. Listing what might differ in a new outbreak, such as the season, the symptoms and the words people search for, would have shown which parts of the model were at risk.

An updated model followed the first wave closely, with a correlation of 0.95. It had been built using data from those same months, so the figure shows a good fit and does not show that the new model would carry over to the next new virus.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| The result holds where it was tested | Benchmarks that hold out whole hospitals, regions or time periods rather than random rows, such as [WILDS](https://arxiv.org/abs/2012.07421), and evaluations at new sites, as in [Zech et al.](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683) | Which differences between the sites caused the drop |
| A result is licensed for a stated use | Biomarker qualification, where an assay is qualified for one [context of use](https://www.fda.gov/media/119271/download#page=7) | How far the context of use can widen without new evidence |
| Measure at the destination | Reporting polygenic scores by ancestry, which showed scores [several times more accurate](https://pmc.ncbi.nlm.nih.gov/articles/PMC6563838/) in people of European ancestry | Why the scores fail to transfer, or how to repair them |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Result tested on a random held-out split of the same population | Performance in the study population | "The result holds in P; no claim is made about other populations." |
| Target differs from the study population on factors known to matter, not measured | Transfer not tested | "Q differs from P in A and B; whether the result holds in Q has not been tested." |
| Result held across many backgrounds in the study population | Some support for a stable capacity | "The effect held across the N backgrounds tested." |
| Result measured again in the target | Transfer tested, for that target | "In Q, the effect was X, against Y in P." |
| A stated context of use | A declared scope | "This result is validated for use U only." |

## Limitations

These accounts were developed for causal claims about organisms and people: treatments, toxins and exposures. A benchmark score is a measurement over a distribution of tasks. Pearl and Bareinboim's method also requires a causal diagram of how the settings differ, which for many AI applications nobody can write down. All of these accounts also assume that the variables mean the same thing in both settings; whether they do is the question of [Identity Across Systems](/identity/identity-across-systems/).

## Open question

**Does a score carry over to a new setting in the way that a causal effect does?** Cartwright, Steel, and Pearl and Bareinboim wrote about causes and their effects. A score measures performance on a set of tasks.

*In AI evaluation:* what would have to be the same about a benchmark and a workplace for a score on the first to predict performance in the second?

---

## Textbook chapters

Hernán and Robins, *Causal Inference: What If* (Chapman & Hall/CRC, 2020), written for epidemiologists and health researchers. Free PDF from the authors: [the book's page](https://miguelhernan.org/whatifbook).

| Chapter | Topics | Principle |
|---|---|---|
| 4.3, "Why care about effect modification?" and Fine Point 4.2, "Transportability" | Effect modifiers; versions of treatment; interference; reconstructing an effect in a target population from stratum-specific effects | **An unverifiable assumption**: an effect carries to another population only if the two are alike in these respects, and that likeness rests on subject-matter knowledge |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Reiss and Ankeny, "Philosophy of Medicine," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/medicine/) | 2016 | Philosophy of medicine | **External validity and extrapolation**: what trials and model organisms establish about other populations |
| [Pearl and Bareinboim, "External Validity: From Do-Calculus to Transportability Across Populations," *Statistical Science*](https://arxiv.org/abs/1503.01603) | 2014 | Causal inference | **Transportability**: when a causal effect can be carried to a new population, decided from a selection diagram |
| [Martin et al., "Clinical use of current polygenic risk scores may exacerbate health disparities," *Nature Genetics*](https://pmc.ncbi.nlm.nih.gov/articles/PMC6563838/) | 2019 | Statistical genetics | **Measurement at the destination**: polygenic scores lose accuracy outside the ancestry they were built in |
| [U.S. Food and Drug Administration, *Biomarker Qualification: Evidentiary Framework* (draft guidance)](https://www.fda.gov/media/119271/download) | 2018 | Regulatory science | **Context of use**: an assay qualified for one stated use |
| [Koh et al., "WILDS: A Benchmark of in-the-Wild Distribution Shifts"](https://arxiv.org/abs/2012.07421) | 2020 | Machine learning | **Distribution shift**: evaluation on held-out hospitals, regions and time periods |
| [Zech et al., "Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs," *PLOS Medicine*](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683) | 2018 | Medical imaging | **Site effects**: performance measured within hospitals can fall at a new hospital |
| [Steel, *Across the Boundaries: Extrapolation in Biology and Social Science*, Oxford University Press](https://academic.oup.com/book/5931) | 2008 | Philosophy of science | Original account of the extrapolator's circle and comparative process tracing. DOI [10.1093/acprof:oso/9780195331448.001.0001](https://academic.oup.com/book/5931) |
| [Cartwright, *Nature's Capacities and Their Measurement*, Oxford University Press](https://academic.oup.com/book/27760) | 1989 | Philosophy of science | Original account of causal capacities. DOI [10.1093/0198235070.001.0001](https://academic.oup.com/book/27760) |
| [Campbell, "Factors Relevant to the Validity of Experiments in Social Settings," *Psychological Bulletin* 54](https://psycnet.apa.org/doi/10.1037/h0040950) | 1957 | Psychology | Original statement of external validity as the generalizability of an effect to other populations and settings. DOI [10.1037/h0040950](https://psycnet.apa.org/doi/10.1037/h0040950) |
| [Cook, Conrad, Fowlkes and Mohebbi, "Assessing Google Flu Trends Performance in the United States during the 2009 Influenza Virus A (H1N1) Pandemic," *PLoS ONE* 6(8)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0023610) | 2011 | Epidemiology | **A new setting**: a model built on seasonal flu, tested by a pandemic |
