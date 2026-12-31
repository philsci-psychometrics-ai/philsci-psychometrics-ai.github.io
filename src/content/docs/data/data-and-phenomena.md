---
title: "Data and Phenomena"
description: "When does a fit to the data tell you something about the world? Bogen and Woodward, Leonelli, and the Millikan case, read for AI systems trained and scored on datasets."
---

This page asks one question: **when does a fit to the data tell you something about the world?**

AI systems for science are trained on datasets and scored on datasets. This page covers three ideas from the philosophy of science about when a fit to the data says something about the world:

1. **The distinction between data and phenomena: data are evidence for phenomena.** A theory explains the stable phenomenon, not the readings used to detect it (Bogen and Woodward, 1988).
2. **Data packaging: data can travel.** Packaged with information about how they were produced, data can be reused as evidence for new claims. Researchers in the new setting judge their reliability by matching that information against their own criteria (Leonelli, 2009).
3. **Exclusions need reasons.** Excluding a data point requires an explanation of why it is spurious, beyond its disagreement with what was expected (Franklin, 1981, 1986).

In [psychometrics](/fields/psychometrics/), this is a question of *generalizability*: which differences between readings are error, and which belong to what is being measured.

## From data to phenomena

**Bogen and Woodward (1988): data are evidence for phenomena.** The philosophers James Bogen and James Woodward argued that scientific theories do not explain data. They explain phenomena, which data are used to detect. Nobody measures the melting point of lead with a single thermometer reading. Each reading depends on the purity of the sample, the thermometer, the moment it was read and much else, and the melting point is inferred from the scatter. The SEP entry adds the case of Bernard Katz: when he recorded electrical activity in nerve fibers, his numbers moved with his equipment, the placement of his electrodes, the nerve's slow deterioration, and vibrations from his teacher A. V. Hill walking on the stairs outside the lab. No theory of the nerve could predict those numbers. It could predict the regularities they were used to establish.

For scores, the scatter can be divided by source, which is the subject of generalizability theory ([Reliability](/measurement/reliability/)). If rewording the instructions moves a model's score more than changing the questions does, adding questions under the same wording will do little to make the score dependable.

> investigators use data to infer facts about phenomena, i.e., events, regularities, processes, etc. whose instances are uniform and uncomplicated enough to make them susceptible to systematic prediction and explanation
>
> — [Boyd and Bogen (2026), "Theory and Observation in Science," SEP, §2.3](https://plato.stanford.edu/entries/science-theory-observation/#DatPhe)

Their view puts trust in the work of getting from data to phenomena, not in the data themselves:

> bearish on perception and bullish on data-analysis
>
> — [Bogen and Woodward (1988), "Saving the Phenomena," p. 352](https://sites.pitt.edu/~hpsdept//people/fac_pages/bogen/saving.pdf#page=51)

**Leonelli (2009): data can travel.** The philosopher of science Sabina Leonelli, studying biological databases, argued that data prepared with care can move to new contexts and remain useful, and that the preparation is real work done by researchers, archivists and curators.

> data need to be appropriately packaged to be circulated and used as evidence for new claims
>
> — [Leonelli (2009), "On the Locality of Data and Claims about Phenomena," §1](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article)

The package carries a record of how the data were made, and a new user needs that record to judge them:

> the reliability of facts can only be assessed by reference to how they are produced
>
> — [Leonelli (2009), §2](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article)

**Franklin (1981, 1986) on Millikan: exclusions need reasons.** Sometimes scientists do have to explain particular data, and outliers are the main case. The philosopher of science Allan Franklin traced how Robert Millikan, measuring the charge of the electron in 1912, wrote “Publish” beside one set of observations, then wrote “Won’t work” once he had calculated the charge they gave and found it out of line. He never published the data or why he dropped them. Franklin recalculated the drops from the notebooks and found that the exclusions did little to the value of the charge; what they changed was how consistent the data looked, and so how small the statistical error was.

> the result of his tinkering is to reduce the statistical error rather than to change the mean value of e
>
> — [Franklin (1981), "Millikan's Published and Unpublished Data on Oil Drops," *Historical Studies in the Physical Sciences*, p. 198](https://www.jstor.org/stable/27757478)

> Ignoring outliers without good epistemic reasons is just cherry-picking data
>
> — [Boyd and Bogen (2026), "Theory and Observation in Science," SEP, §2.3](https://plato.stanford.edu/entries/science-theory-observation/#DatPhe)

<details class="worked-example">
<summary>Objections and replies</summary>

**Leonelli (2009) to Bogen and Woodward (1988).** Leonelli objected that Bogen and Woodward tied data too closely to the experiment that produced them.

> B&W characterise data as unavoidably embedded in one experimental context
>
> — [Leonelli (2009), §1](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article)

Against this she holds that

> data can in fact be made non-local
>
> — [Leonelli (2009), §4](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article)

by packaging, while agreeing that judging their reliability in a new setting brings the local context back:

> Thus, data judged to be reliable become local once again: what changes is the research context that appropriates them.
>
> — [Leonelli (2009), §4](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article)

The Millikan case cuts across both: which data count as noise is itself a decision that needs a stated reason.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"A good theory explains the data."** On Bogen and Woodward's account it explains phenomena. The entry's example is a genetic theory of alcohol use disorder: it is reasonable to ask how likely the children of affected parents are to show symptoms, and unreasonable to ask it to predict one patient's score on one diagnostic test ([Boyd and Bogen (2026), SEP, §2.3](https://plato.stanford.edu/entries/science-theory-observation/#DatPhe)).

**"Then data never need explaining."** The same section says scientists sometimes must explain data: sources of noise, artifacts, and especially outliers, which can be dropped responsibly only once something explains them.

**"Cleaning data is neutral."** The Millikan case shows a cleaning decision made after the result, with no published reason. The decision did little to the value of the charge, but it shrank the statistical error.

</details>

## Applications

- **Bogen and Woodward** ask whether a model has learned the phenomenon or the process that produced the data: the instrument, the site, the way labels were assigned.
- **Leonelli** asks, when a system reuses a public dataset, whether the data came with what the new question needs to know about how they were made.
- **The Millikan case** asks, when a system filters or cleans data, whether each exclusion has a reason other than its effect on the result.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: the features that no one could label</summary>

A team breaks a language model's activity into features and draws 300 of them at random. Three people read passages that activate each feature and try to say what it responds to. For 90 features they cannot agree on anything, and the team removes those as noise. Of the other 210, 189 get a clear label. The report says that 90% of the model's features have a clear meaning.

**Bogen and Woodward.** The labels are data. The phenomenon the report describes is how much of the model responds to things that people can name. The 90 features without a label are evidence about that phenomenon, and they are part of the answer. With all 300 counted, the share is 63%.

**Leonelli.** The 90% travels easily. Someone who cites it to argue that models can be understood needs to know that 90 features were set aside, and by what rule.

**The Millikan case.** An exclusion needs a reason beyond disagreement with the expected result. Here the features were removed because they had no clear meaning, and the claim is that features have clear meanings. The rule for removing data and the conclusion are the same thing.

The team could give both figures and then study a few of the 90. Some may be faults of the method. Others may respond to a combination that no one thought to look for, or have a strong effect on what the model writes.

</details>

<details class="worked-example">
<summary>LLM evaluation: cleaning a medical benchmark</summary>

A benchmark has 1,000 multiple-choice medical questions. An evaluator notices that the five strongest models all miss the same 40, decides that those questions have wrong answer keys, and removes them. Every model's score rises.

**Bogen and Woodward.** A score is a piece of data. It depends on the wording of the questions, the order of the options and the instructions given to the model. The phenomenon of interest is how well the model answers medical questions, which should remain when those details change. If reordering the options moves a score by five points, one score is weak evidence about the phenomenon.

**Leonelli.** The questions were written for student examinations. A user of the benchmark needs to know who wrote them, when, and which guidelines were in force. Some answer keys may have been correct when they were written and be wrong now, and only that record would show it.

**The Millikan case.** The 40 questions were removed because strong models missed them, so the higher scores are partly a product of the removal. Doctors could review those 40 mixed with others, without knowing which ones the models missed. Questions that every model answered "correctly" need the same review, since a wrong key that the models agree with would go unnoticed.

</details>

<details class="worked-example">
<summary>AI safety: ten raters and two outliers</summary>

Ten people read the same 200 answers from a model and label each one harmful or not. The labels will be used to test a safety filter. Any two of the ten agree on 90% of the answers, on average. Two of them stand out, because each labels about 30 answers as harmful that the others call harmless. The team drops those two as unreliable. Agreement among the other eight is 95%, and the report says that the labels are of high quality.

**Bogen and Woodward.** Each label is a piece of data. It depends on the instructions, on how carefully the rater read and on what the rater knows. What it is evidence for depends on the phenomenon. If the phenomenon is what most readers would call harmful, the eight are a good guide. If it is which answers could hurt someone, a rater who notices more than the others may be the most useful of the ten.

**Leonelli.** The labels travel to other teams with the figure of 95%, and without a record that two raters were dropped or who they were. Both of them are nurses, and most of the 30 answers give doses of medicine. A team that builds a filter for medical questions needs to know it.

**The Millikan case.** Millikan's exclusions made the data look more consistent, and the same has happened here. Dropping the people who disagree raises agreement whether they were wrong or right. The rise from 90% to 95% is a result of the exclusion, and it is not evidence that the exclusion was correct.

The team could ask a pharmacist to check the 30 answers. If the doses are dangerous, the two nurses were right and the other eight labels are wrong. If the doses are safe, the team has a reason to drop the two raters' labels on those answers, beyond their disagreement with the rest.

</details>

<details class="worked-example">
<summary>Science: an agent detecting pneumonia from chest X-rays</summary>

An agent pools chest X-rays from two hospitals and trains a model to detect pneumonia. One hospital treats sicker patients and images many of them with a portable scanner that leaves a visible mark. The model scores well on held-out images from the same two hospitals. The agent then drops a few hundred images as label noise because the model gets them wrong, and the score rises.

**Bogen and Woodward.** The model may be detecting the scanner and the hospital, which predict pneumonia in this pool, rather than pneumonia. Its score is a fit to the data. Whether it detects the phenomenon shows only on images from a hospital it has not seen.

**Leonelli.** The pooled images travelled without the information that would have revealed the problem: which scanner, which ward, how sick the patients were. Packaging that information with the data is what makes reuse safe.

**The Millikan case.** The images were dropped because the model disagreed with them, after the result was seen. Without a reason independent of the result, the higher score is partly the product of the exclusion.

</details>

<details class="worked-example" id="oldest-people">
<summary>Humorous history of science: the secret of living to 110</summary>

The 2024 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2024) in Demography (a parody of the Nobel Prize, given for real research that makes people laugh and then think) went to Saul Newman, for finding that many of the people famous for very long lives came from places with "lousy birth-and-death recordkeeping." Researchers have looked for the secret of people who live past 110, in their diet, their family ties and their genes. [Newman](https://www.biorxiv.org/content/10.1101/704080v3) looked at the records. In the United States, 82% of the records of people that old came from before their state had complete birth certificates, and when a state began to issue them, the number fell sharply.

**Bogen and Woodward.** The records are data. One phenomenon that could produce them is a group of people who live a very long time. Another is a small rate of errors about age. Errors matter most at the oldest ages, because almost everyone truly born that long ago has died, and a mistaken record has not.

**Leonelli.** A list of the world's oldest people travels easily into books and studies of diet. How each age was established does not always travel with it, and that is what a reader needs to judge the list.

**Exclusions.** The dispute is about which records to leave out, and on what grounds. Researchers who study the regions known as blue zones [reply](https://pmc.ncbi.nlm.nih.gov/articles/PMC12709677/) that the ages there were checked against civil, church and other records by strict standards. Newman's paper has not been through peer review in the version cited here. Both sides agree that most unchecked claims of extreme age are false.

An AI evaluation has the same problem wherever the result of interest is rare. If a model does something remarkable once in 10,000 runs, and the logging is wrong once in 1,000, most of the remarkable runs will be faults in the logs.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Bogen and Woodward: fit the phenomenon, not the data | Evaluation at new sites and checks for shortcut features, as in [Zech et al.'s study of pneumonia models across hospitals](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683) | Which phenomenon the data are evidence for in the first place |
| Leonelli: data travel when packaged | [Datasheets for datasets](https://arxiv.org/abs/1803.09010), documenting how a dataset was made and what it is for | Whether a new question is one the data can answer |
| The Millikan case: exclusions need reasons | Exclusion criteria fixed before analysis; data-cleaning logs | Exclusions made before anyone started recording them |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Accuracy drops at a site not in the training data | A fit to site-specific data | "Accuracy is X at the training sites and Y at a new site." |
| Predictions depend on a feature of how the data were collected | A shortcut, not the phenomenon | "The model's predictions depend on Z, a feature of the data collection." |
| Dataset reused without a record of how it was made | Fitness for the new question unknown | "The dataset was built for Q1; its suitability for Q2 has not been checked." |
| Data excluded after their effect on the result was seen | Selection, not cleaning | "N points were excluded after analysis; with them included, the result is …" |

## Limitations

Bogen and Woodward wrote about experimental sciences in which instruments produce data. Many machine learning datasets were collected for other purposes and assembled later, so the line between data and phenomenon has to be drawn for each use. Leonelli's account comes from biological databases curated by specialists, which most training datasets are not.

## Open question

**What decides which variation is noise and which belongs to the phenomenon?** Bogen and Woodward need the distinction, and where the line falls has to be settled for each use.

*In LLM evaluation:* a model's score changes when a question is reworded. Is that noise around the model's ability, or is sensitivity to wording part of the ability being measured?

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Boyd and Bogen, "Theory and Observation in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/science-theory-observation/) | rev. 2026 | Philosophy of science | **Data and phenomena**: data are evidence for phenomena; outliers need explanations before exclusion |
| [Bogen and Woodward, "Saving the Phenomena," *Philosophical Review* (free scan)](https://sites.pitt.edu/~hpsdept//people/fac_pages/bogen/saving.pdf) | 1988 | Philosophy of science | **Phenomena, not data**: theories explain stable phenomena inferred from data shaped by many local causes. DOI [10.2307/2185445](https://www.jstor.org/stable/2185445) |
| [Leonelli, "On the Locality of Data and Claims about Phenomena," *Philosophy of Science* 76(5)](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article) | 2009 | Philosophy of science | **Data travel**: packaged data can be reused as evidence for new claims; their reliability is judged from how they were produced. DOI [10.1086/605804](https://www.cambridge.org/core/product/identifier/S0031824800012563/type/journal_article) |
| [Zech et al., "Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs," *PLOS Medicine*](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002683) | 2018 | Medical imaging | **Site effects**: performance measured within hospitals can fall at a new hospital |
| [Gebru et al., "Datasheets for Datasets"](https://arxiv.org/abs/1803.09010) | 2018 | Machine learning | **Dataset documentation**: recording how a dataset was made and what it is suited for |
| [Franklin, "Millikan's Published and Unpublished Data on Oil Drops," *Historical Studies in the Physical Sciences* 11(2)](https://www.jstor.org/stable/27757478) | 1981 | History of physics | **Exclusions and error bars**: recalculation of Millikan's drops from his notebooks; the dropped drops moved the mean little and the statistical error much |
| [Franklin, *The Neglect of Experiment*, Cambridge University Press](https://www.cambridge.org/core/product/identifier/9780511624896/type/book) | 1986 | History and philosophy of science | Analysis of Millikan's oil-drop notebooks and exclusions. DOI [10.1017/CBO9780511624896](https://www.cambridge.org/core/product/identifier/9780511624896/type/book) |
| [Newman, "Supercentenarian and Remarkable Age Records Exhibit Patterns Indicative of Clerical Errors and Pension Fraud," bioRxiv](https://www.biorxiv.org/content/10.1101/704080v3) | 2024 | Demography | **Errors at the extreme**: the oldest ages and the quality of the records |
| [Austad and Pes, "The Validity of Blue Zones Demography: A Response to Critiques," *The Gerontologist*](https://pmc.ncbi.nlm.nih.gov/articles/PMC12709677/) | 2025 | Demography | The case that the ages in blue zones were strictly checked |
