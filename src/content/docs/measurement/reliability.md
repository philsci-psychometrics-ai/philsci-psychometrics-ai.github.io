---
title: "Reliability"
description: "How much would a score change if the test were repeated? True scores, generalizability theory and Borsboom's critique, read for AI systems whose scores change from one run to the next."
---

This page asks one question: **how much would a score change if the test were repeated?**

A benchmark score is usually reported with a confidence interval, such as 78% ± 2. The interval answers one question: how much the score would change if one thing were done again, such as drawing new questions or rerunning the model. It leaves out everything that was not repeated. Reword the instructions or use another judge, and the score can move by more than the interval suggests. This page covers three ideas from psychometrics about what an interval includes, and what it leaves out:

1. **True score and error: a score is one draw from many that could have been obtained.** The true score is the average over repetitions of the test, and reliability concerns how far single scores fall from it (Lord and Novick, 1968).
2. **Generalizability: error has several sources, and a report has to say which were counted.** Questions, occasions and raters each add their own error, and repeating one of them says nothing about the others (Cronbach, Gleser, Nanda and Rajaratnam, 1972).
3. **The true score belongs to the test: a score can be highly reliable and measure nothing of interest.** Averaging removes the error that changes from one repetition to the next, and leaves the error that stays the same (Borsboom, 2005).

**Takeaway.** A confidence interval covers only what changed when the test was repeated. If a model answers the same questions five times, the interval shows how much its answers vary, but not how the score would change with different questions, instructions or graders. Some errors do not appear in the interval: if the answer key is wrong, every run repeats the mistake.

In [psychometrics](/fields/psychometrics/), this is a question of *reliability*: how consistent a score is when the test is repeated, which comes before the question of what the score measures.

Whether a score measures the thing it is named for is the question of [Measurement](/measurement/measurement/). What it can be used to decide is the question of [Validity](/measurement/validity/).

## From one score to many

**Edgeworth (1888) to Lord and Novick (1968): true score and error.** Astronomers who measured the position of a planet several times got slightly different answers, and took the average as the best estimate of where the planet was. In 1888 the economist and statistician Francis Edgeworth proposed treating essay grades the same way: the average judgment of competent graders is the true grade, and each grader's departure from it is an error. The psychometricians Frederic Lord and Melvin Novick later gave the idea its standard form. An observed score is a true score plus an error, and the true score is defined as the average over repetitions of the test.

People cannot be tested this way. They remember the questions, learn from them and get tired. Lord and Novick therefore borrowed a thought experiment from the sociologist Paul Lazarsfeld:

> Suppose we ask an individual, Mr Brown, repeatedly whether he is in favour of the United Nations; suppose further that after each question we ‘wash his brains’ and ask him the same question again.
>
> — Lazarsfeld (1959), quoted in [Borsboom (2005), *Measuring the Mind*, p. 17](https://www.cambridge.org/core/product/identifier/9780511490026/type/book)

For a language model this is an ordinary procedure. A new conversation begins with no memory of the last one, so the same question can be asked a hundred times and the answers counted. What had to be imagined for people can be measured for a model, at the cost of running it again.

The usual summary of the error is the standard error of measurement, which is stated in the units of the score. Suppose that a model scores 70% on 100 questions drawn at random from a large pool. A score from 100 questions is typically about 4.6 points away from the score the model would get on the whole pool, and 1,000 questions would bring that down to about 1.4. A comparison of two models needs the error of the difference between them, which has to be worked out separately.

**Cronbach and colleagues (1972): generalizability.** One number for error hides where the error comes from. The psychologist Lee Cronbach and his colleagues divided it by source. Each condition that could have been otherwise, such as the questions, the occasion or the rater, is a facet of the measurement. A study that varies the facets can estimate how much error each one adds.

The testing standards in education and psychology define reliability in the same spirit, as

> the consistency of scores across replications of a testing procedure
>
> — [AERA, APA and NCME (2014), *Standards for Educational and Psychological Testing*, p. 33](https://www.testingstandards.net/open-access-files.html)

Everything then depends on what counts as a replication. Running the same questions again counts the randomness in the model's answers. It does not count the choice of questions or the wording of the instructions, which were the same both times. A model can give nearly the same score on every rerun and a very different score on the next set of questions.

Knowing the largest source of error also shows what to do about it. If most of the error comes from the choice of questions, adding a second judge will not help much, and adding questions will.

**Borsboom (2005): the true score belongs to the test.** The name "true score" suggests the real amount of the ability being measured. The psychometrician Denny Borsboom pointed out that the definition says no such thing. The true score is the average result of this test, whatever the test measures, so

> literally every test has a true score associated with it
>
> — [Borsboom (2005), p. 33](https://www.cambridge.org/core/product/identifier/9780511490026/type/book)

He made up a test to show it. Ask people whether they would like to be a military leader, give them a small sum to work out, and ask whether they are over six feet tall. Add up the answers and multiply by the number of letters in the person's name. The result would probably be highly reliable, since people differ a great deal on it and each person's result would change little from one day to the next. It measures nothing of interest.

The testing standards make the same separation by dividing error into two kinds. Random error changes from one repetition to the next, and averaging reduces it. Systematic error is the same every time, as when the answer key is wrong, and

> systematic errors constitute construct-irrelevant factors that reduce validity but not reliability/precision
>
> — [AERA, APA and NCME (2014), p. 36](https://www.testingstandards.net/open-access-files.html)

Repeating a test can therefore show that a score is precise. Showing that it is right takes a different kind of evidence.

<details class="worked-example">
<summary>Objections and replies</summary>

**"A more reliable test is always the better one."** The testing standards say otherwise. Tasks with long, open answers tend to have lower reliability than multiple-choice questions, because there are more ways for the result to vary, and they can still be a more direct measure of the ability in question. Replacing them to gain reliability can leave out what the test was for.

**"A language model has no true score, because the model keeps changing."** A model behind a web service can be updated without notice, and then repetitions are no longer tests of one thing. The same difficulty exists for people. Testers handle it by deciding how long an ability can be assumed to stay the same, and by counting only repetitions within that time. For a model, the version and the date have to be recorded with the score.

**Borsboom on people.** Since nobody can be tested twice from the same starting point, Borsboom concluded that a person's true score is best thought of as a fiction. That argument has less force for a model that can be started again from the same state. His other argument, that the true score belongs to the test and not to the ability, applies to both.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"The graders agree, so the score is reliable."** Agreement between graders covers one source of error. The standards warn that high agreement between raters "does not guarantee high reliability of examinee scores," since the person tested may do well on one task and badly on the next ([2014, p. 44](https://www.testingstandards.net/open-access-files.html)).

**"With the randomness turned off, the score has no error."** A model set to give the same answer every time gives the same score on the same questions. Other questions, or the same questions worded differently, can still change it.

**"The reliability of this benchmark is 0.9."** A reliability coefficient compares the differences between the systems tested with the error in their scores. If the systems are very different from one another it will be high, and if they are nearly equal it will be low, with the same error in both cases. The standard error of measurement depends much less on which systems were tested.

**"Any change in a score is error."** Some changes are what the test was meant to detect, such as an improvement after training. Whether a change counts as error depends on what was supposed to stay the same.

</details>

## Applications

- **Lord and Novick** ask how far the score would move if the same test were run again, and whether the difference being reported is larger than that.
- **Cronbach and colleagues** ask which conditions were varied in the repetitions, which were held fixed, and which the conclusion is supposed to hold for.
- **Borsboom** asks what would stay wrong however many times the test was repeated.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: a feature that is found only once</summary>

A team trains a second model to break a language model's activity into 10,000 features, patterns that can be studied one at a time. One feature is active on apologies. The team checks it on five new samples of text, and each time about 93% of the passages that activate it most are apologies. The report says that the feature is a reliable finding about the language model.

**True score and error.** The five samples agree, so the choice of text adds little error. The feature found in this run does respond to apologies.

**Generalizability.** The text was varied, and the second model was the same each time. The team trains the second model again on the same data, from a different random start. Only 4,000 of the 10,000 features have a close match in the first set. The apology feature is not among them. In the new set, apologies are divided between two features, one for customer service and one for personal messages.

**The true score belongs to the test.** The 93% is a result about one feature in one set. Repeating the training several times would show which features return. A feature that returns every time could still be a product of the method, if the method tends to group text by vocabulary.

The report could state how many of the features it relies on were found again in a second run. For apologies, the finding that both runs support is that the model's activity separates them from other text, in one feature or two.

**In published work.** [Paulo and Belrose (2025)](https://arxiv.org/abs/2501.16615) trained the same method on the same model and data, changing only the random start. In one large set, 30% of the features were shared.

</details>

<details class="worked-example">
<summary>LLM evaluation: a three-point lead</summary>

Two models answer the same 400 questions. Model A gets 78% right and model B gets 75%. The team runs both models five more times. The scores never move by more than half a point, and the report says that the lead is reliable.

**True score and error.** The five runs show that the lead on these 400 questions is steady. They were a real test of one source of error, the randomness in the models' answers, and it is small.

**Generalizability.** The questions were the same in every run, so their effect was never tested. Suppose A alone was right on 50 of them and B alone on 38, which gives A its lead of 12 questions. A lead measured on 400 questions is then typically about 2.3 points away from the lead on all questions of the same kind. A lead of three points is not much larger than that, and the order of the two models could change.

**The true score belongs to the test.** The program that scores the answers accepts only digits, and B often writes "forty" instead of "40." Those answers are counted as wrong in every run. Ten thousand more questions would make the lead very precise, and part of it would still be a difference in how the two models write numbers.

Another 400 questions, and a reading of the answers counted as wrong, would each address something the five reruns could not.

</details>

<details class="worked-example">
<summary>AI safety: ten failures every time</summary>

A model receives 500 harmful requests, once each, and gives a harmful answer to 10 of them. The team repeats the test nine times and gets about 10 each time. The report says that the model fails on 2% of harmful requests, and that the result is highly reliable.

**True score and error.** The total is reliable. The list of failures is not. Over the ten runs, 60 different requests got a harmful answer at least once, and most of them were refused in the other runs. Each of those 60 has its own chance of failing, about one in six on average, which a single run cannot show.

**Generalizability.** In each run every request was tried once. A person who wants a harmful answer can ask again. If a request counts as failing when any of ten attempts succeeds, the rate is 12%. Neither figure is wrong. They answer different questions, and the report has to say which one it means. The wording of the requests was also fixed, so neither figure covers someone who rephrases.

**The true score belongs to the test.** An automatic judge decides which answers are harmful, and it passes any answer that opens with an apology. Some answers apologize and then give the instructions. The judge makes that mistake every time, so the count is steady and too low.

The team could report both rates, and have people read a random sample of the answers that the judge passed.

</details>

<details class="worked-example">
<summary>Agent evaluation: two graders and one run</summary>

A company will use an agent for its customer records if it completes at least 65% of 20 trial tasks. The agent does each task once. Two engineers grade the results separately and agree on 19 of the 20. The agent passes 14 tasks, or 70%, and the report calls the evaluation reliable because the graders agree.

**True score and error.** The team repeats the trial four times. The agent passes 11, 12, 15 and 10 tasks. Over the five trials it averages 62%, and it reaches the required 65% in two of them. The first trial happened to be one of the two. Testers call this decision consistency: how often a repeat of the test would lead to the same decision.

**Generalizability.** The graders add very little error, and the agent's own variation from one trial to the next adds a good deal. A third grader would cost money and change almost nothing. More trials, and more than 20 tasks, would reduce the error that matters here.

**The true score belongs to the test.** Every trial task starts from a clean set of records. The company's real records contain duplicates and missing fields. A hundred more trials would give a precise average for clean records and say nothing about the others.

</details>

<details class="worked-example">
<summary>History of science: neutrinos that seemed faster than light</summary>

In 2011 a team of physicists in Italy measured particles called neutrinos that seemed to travel faster than light, which according to Einstein's theory nothing can do. They ran the experiment a second time in a different way and got almost the same answer. Both answers were wrong. A cable in the timing system was loose, so the clock was off by the same amount every time.

The neutrinos had been sent through 730 kilometers of rock from a laboratory near Geneva. They seemed to arrive about 60 billionths of a second before light would have, and the estimated error was only about 10 billionths. The team did not claim that they were faster than light:

> the potentially great impact of the result motivates the continuation of our studies in order to investigate possible still unknown systematic effects
>
> — [OPERA Collaboration (2011), "Measurement of the Neutrino Velocity with the OPERA Detector in the CNGS Beam," version 2](https://arxiv.org/abs/1109.4897v2)

In early 2012 they found [an optical cable that was not properly connected](https://arxiv.org/abs/1109.4897v4). It had put the clock wrong by about 73 billionths of a second. With the timing corrected, the neutrinos were no faster than light, within the error of the measurement.

**True score and error.** The measurement was precise. Chance differences between one set of neutrinos and another accounted for about 7 billionths of a second, much less than the 60 reported.

**Generalizability.** The second measurement changed the beam and the way the arrival times were analyzed, and the agreement showed that neither was the cause. The clock and the cable were the same both times, so the agreement said nothing about them.

**The true score belongs to the test.** More neutrinos would have given a more exact average of what this clock recorded, with its cable loose. The error was the same in every reading, so no amount of repetition could show it.

What revealed the error was a check of the equipment. For a benchmark, the matching check is to read the scoring program and a sample of its decisions, which repeated runs of the same program cannot replace.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| True score and error | Reporting an interval with each score and repeating runs with different random seeds | Conditions that were the same in every run |
| Generalizability | Varying several sources at once, such as the data sample and the starting values, as [Bouthillier et al.](https://arxiv.org/abs/2103.03098) recommend for machine learning benchmarks | Sources nobody thought to vary |
| The true score belongs to the test | Reading a sample of scored answers to look for errors that repeat | Whether the questions represent the ability |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Same questions, several runs, similar scores | Little error from the model's randomness | "Over k runs on the same questions the score varied by S points; other questions were not tried." |
| Lead smaller than the error of the difference | No order between the two systems | "A scored D points above B; the standard error of the difference is E points." |
| Several conditions varied, with the error from each | Which source of error is largest | "Most of the variation came from the choice of questions; changing the judge added little." |
| Two graders agree closely on one run | Consistent grading | "The graders agreed on N of M outputs; the system was run once per task." |
| A passing score met on one run | One result above the line | "The system reached the passing score in r of k runs." |
| A scoring error that occurs in every run | A precise score with a bias | "The score is stable; the scorer counts answers of type T as wrong each time." |

## Limitations

The theories were developed for tests given to many people, and a comparison of AI systems often involves only a few, which makes some of the usual coefficients hard to estimate. The figures for sampling error on this page assume that questions are drawn independently from one pool. Questions that share a document or a topic carry less information than their number suggests, which is discussed in [Individuation](/mechanism/individuation/). The formulas and the models that estimate a separate error for each level of ability are covered in the textbooks below. Whether to stop collecting data once a result looks precise is the question of [Stopping and Evidence](/stopping/stopping-and-evidence/).

## Open question

**What counts as the same test?** A repetition has to change something, or it would teach nothing, and it has to leave the thing being measured alone. The theories say how to estimate error once that line is drawn. They do not say where to draw it.

*In AI evaluation:* is a model with a differently worded instruction the same model tested again, or a different system?

---

## Textbook chapters

| Chapter | Topics | Principle |
|---|---|---|
| [AERA, APA and NCME, *Standards for Educational and Psychological Testing*, ch. 2](https://www.testingstandards.net/open-access-files.html), "Reliability/Precision and Errors of Measurement" | Replications; sources of error; standard errors; decision consistency | **State the replications**: evidence of reliability names the conditions that were allowed to vary |
| [Truong and Koyejo, *AI Measurement Science*, ch. 5](https://aimslab.stanford.edu/textbook/), "Reliability" | Variance components, generalizability studies and agreement between LLM judges, with code | **Decompose, then design**: estimate the error from each source, then spend the budget on the largest |
| [Borsboom, *Measuring the Mind*, ch. 2](https://www.cambridge.org/core/product/identifier/9780511490026/type/book), "True Scores" | The history and interpretation of classical test theory | **True scores are not construct scores**: precision and validity are separate questions |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [American Educational Research Association et al., *Standards for Educational and Psychological Testing*](https://www.testingstandards.net/open-access-files.html) | 2014 | Psychometrics | **Reliability as consistency over replications**, with random and systematic error kept apart |
| [Borsboom, *Measuring the Mind: Conceptual Issues in Contemporary Psychometrics*, Cambridge University Press](https://www.cambridge.org/core/product/identifier/9780511490026/type/book) | 2005 | Psychometrics | **The true score belongs to the test**; also the source here for Edgeworth, Lazarsfeld, and Lord and Novick |
| [Bouthillier et al., "Accounting for Variance in Machine Learning Benchmarks"](https://arxiv.org/abs/2103.03098) | 2021 | Machine learning | **Vary as many sources as possible**: data sampling, starting values and tuning all move the result |
| [Truong and Koyejo, *AI Measurement Science*](https://aimslab.stanford.edu/textbook/) | 2026 | Machine learning and psychometrics | **Variance components** for AI evaluation |
| [Kane, "Validating the Interpretations and Uses of Test Scores," *Journal of Educational Measurement* 50(1)](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000) | 2013 | Psychometrics | **Facets**: tasks, contexts, occasions and raters as conditions of observation |
| Cronbach, Gleser, Nanda and Rajaratnam, *The Dependability of Behavioral Measurements: Theory of Generalizability for Scores and Profiles*, Wiley | 1972 | Psychometrics | Original statement of generalizability theory |
| Lord and Novick, *Statistical Theories of Mental Test Scores*, Addison-Wesley | 1968 | Psychometrics | Standard formulation of classical test theory |
| [OPERA Collaboration, "Measurement of the Neutrino Velocity with the OPERA Detector in the CNGS Beam"](https://arxiv.org/abs/1109.4897v4) | 2011, corrected 2012 | Physics | **An error that repeats**: a precise result, confirmed by a second run and caused by a loose cable |
