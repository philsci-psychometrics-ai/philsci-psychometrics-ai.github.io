---
title: "Forking Paths"
description: "How many analyses stand behind the one reported? The file drawer, researcher degrees of freedom, HARKing and Gelman and Loken's garden of forking paths, read for AI systems that can run thousands of analyses."
---

This page asks one question: **how many analyses stand behind the one reported?**

An AI system for science can run more analyses in an afternoon than a laboratory runs in a year: other datasets, other exclusion rules, other models, other seeds. This page covers three ideas from statistics and metascience about what can stand behind the one analysis reported:

1. **The file drawer: null results stay unpublished.** The missing studies distort the published record and the meta-analyses built on it (Rosenthal, 1979).
2. **Researcher degrees of freedom: undisclosed choices inflate false positives.** A simulation showed that flexibility in how data are collected and analyzed inflates the false positive rate (Simmons, Nelson and Simonsohn, 2011).
3. **The garden of forking paths: one analysis chosen after seeing the data has the same problem as many.** What matters for the error rate is what the researcher would have done had the data turned out differently, so the problem needs no conscious fishing (Gelman and Loken, 2013).

In [psychometrics](/fields/psychometrics/) and psychology, this is a question of *statistical conclusion validity*: whether the analysis supports the result, given the other analyses that could have been run.

## From the file drawer to the garden

**Rosenthal (1979): the file drawer.** The psychologist Robert Rosenthal named the problem. Studies that fail to reach significance tend not to be published, so the published record overstates what was found.

> researchers relegate failed statistically non-significant studies to their file drawers, hidden from public view
>
> — Rosenthal (1979), as described in [Fidler and Wilcox, "Reproducibility of Scientific Results," SEP, §2.2](https://plato.stanford.edu/entries/scientific-reproducibility/#PublBiasLowStatPoweInflFalsPosiRate)

**Simmons, Nelson and Simonsohn (2011): researcher degrees of freedom.** The psychologists Joseph Simmons, Leif Nelson and Uri Simonsohn showed by simulation what ordinary flexibility in analysis does to error rates. The SEP entry lists the practices, among them

> deciding whether to exclude data points (e.g., outliers) only after checking the impact on statistical significance and not reporting the impact of the data exclusion
>
> — [Fidler and Wilcox (2018), "Reproducibility of Scientific Results," SEP, §2.3](https://plato.stanford.edu/entries/scientific-reproducibility/#QuesResePrac)

and describes their result as showing

> how engaging in such practices inflates the false positive error rate of the published literature
>
> — [Fidler and Wilcox (2018), "Reproducibility of Scientific Results," SEP, §2.3](https://plato.stanford.edu/entries/scientific-reproducibility/#QuesResePrac)

The psychologist Norbert Kerr (1998) named a related practice, hypothesizing after the results are known (HARKing): reporting a hypothesis found in the data as if it had been the plan.

> presenting ad hoc and/or unexpected findings as though they had been predicted all along
>
> — Kerr (1998), as described in [SEP, §2.3](https://plato.stanford.edu/entries/scientific-reproducibility/#QuesResePrac)

**Gelman and Loken (2013): the garden of forking paths.** The statistician Andrew Gelman and Eric Loken argued that the problem does not require anyone to try many analyses. A single analysis, chosen in light of the data, has the same problem.

> Researcher degrees of freedom can lead to a multiple comparisons problem, even in settings where researchers perform only a single analysis on their data.
>
> — [Gelman and Loken (2013), p. 1](https://sites.stat.columbia.edu/gelman/research/unpublished/p_hacking.pdf#page=1)

The reason is counterfactual: what matters for the error rate is what the researcher would have done with other data.

> had the data turned out differently, they could have done other analyses that were just as reasonable in those circumstances
>
> — [Gelman and Loken (2013), p. 1](https://sites.stat.columbia.edu/gelman/research/unpublished/p_hacking.pdf#page=1)

**Hardwig (1985): the reporter did not see the paths.** All three accounts assume the person reporting the result chose the analyses and could list them. The philosopher John Hardwig described a physics paper with 99 authors, drawing on one author's account of how the work was done, and found that this assumption already failed there:

> many of the authors of an article like this will not even know how a given number in the article was arrived at
>
> — Hardwig (1985), "Epistemic Dependence," *Journal of Philosophy* 82(7), p. 347

The authors relied on each other for results none of them could check alone. When an agent runs the analyses, the scientist who reports the result is in the same position, relying on a process they did not watch. The file drawer, the degrees of freedom and the forking paths are all inside the agent's run, and the report shows only the path that was taken. A record of every run the agent made is what puts the other paths back in view.

<details class="worked-example">
<summary>Objections and replies</summary>

**Gelman and Loken (2013) to Simmons, Nelson and Simonsohn (2011).** The accounts differ on where the fault lies. Simmons, Nelson and Simonsohn, and the surveys the SEP entry reports, describe particular practices, such as excluding data after checking the effect on significance. Gelman and Loken regret the terms "fishing" and "p-hacking" because they imply a conscious search. They add that Simmons, Nelson and Simonsohn did not say that p-hacking implies cheating, or even awareness of running data-dependent analyses. Gelman and Loken place the problem in any analysis whose details depend on the data, which preregistration addresses and good intentions do not.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"We ran only one analysis, so there is no multiple-comparisons problem."** Gelman and Loken's point is that a single data-dependent analysis has the problem too.

> without the researcher performing any conscious procedure of fishing or examining multiple p-values
>
> — [Gelman and Loken (2013), p. 1](https://sites.stat.columbia.edu/gelman/research/unpublished/p_hacking.pdf#page=1)

**"Forking paths means misconduct."** The SEP entry separates these practices from fraud.

> the Questionable Research Practices above are not typically counted as “fraud” or even “scientific misconduct” despite their ethically dubious status
>
> — [Fidler and Wilcox (2018), "Reproducibility of Scientific Results," SEP, §2.5](https://plato.stanford.edu/entries/scientific-reproducibility/#ScieFrau)

**"Run-to-run variation is noise and can be ignored."** Bouthillier et al. find it can decide the comparison.

> variance due to data sampling, parameter initialization and hyperparameter choice impact markedly the results
>
> — [Bouthillier et al. (2021), p. 1](https://arxiv.org/pdf/2103.03098#page=1)

</details>

## Applications

- **Rosenthal** asks how many analyses, runs or configurations were tried and not reported.
- **Simmons, Nelson and Simonsohn** ask which analysis choices were made after looking at the results.
- **Kerr** asks whether the reported hypothesis existed before the analysis that supports it.
- **Gelman and Loken** ask what the system would have done had the data come out differently, which applies even when only one analysis was run.

Choosing the questions of a test is a forking path too. Suppose a team writes 2,000 questions, keeps the 300 that best separate strong models from weak ones, and reports how well the 300 separate the same models. The selection inflates the result. Choosing the questions with one group of models and reporting on another group removes that inflation.

The examples are hypothetical, except the two from the history of science and the one from television.

<details class="worked-example">
<summary>Machine learning: a new training method compared with an old one</summary>

A researcher proposes a new way to train a model and compares it with the usual way. The new method reaches 84% accuracy and the old one 82%, and the paper says that the new method is better.

**Rosenthal.** The researcher tried twenty settings of the new method and reported the best. The old method was run once, at its usual settings. The new method had twenty chances of a good result and the old one had one, and the paper does not mention the other nineteen.

**Simmons, Nelson and Simonsohn.** Three runs of the new method failed partway through. The researcher left them out after seeing how much they would lower the average. Leaving out failed runs can be reasonable. Deciding it after seeing the effect, and not reporting that effect, is a hidden choice.

**Gelman and Loken.** Suppose the researcher had tried only one setting. The dataset in the paper was chosen after a first dataset showed no difference between the methods. Had the first one shown a gain, the paper would have used it. The comparison depended on the results even though each method was run once.

Giving both methods the same number of settings, and reporting every run, would let a reader judge the two-point difference.

</details>

<details class="worked-example">
<summary>Mechanistic interpretability: choosing which components to report</summary>

A researcher looks for the components a language model uses to tell which of two dates is earlier. There are three ways to switch a component off, two ways to score the change and five cutoffs for calling a component important. The report describes one combination, which gives a set of nine components.

**Rosenthal.** The choices allow thirty analyses, and the report does not say how many were run. If the others gave different components, that information is in the file drawer.

**Simmons, Nelson and Simonsohn.** The researcher chose the cutoff after seeing that it gave a set small enough to explain. The choice is reasonable. Its effect on the list of components is not reported.

**Gelman and Loken.** Suppose only one combination was run. Had its nine components made no sense, the researcher would have tried another way of switching components off. The analysis still depended on the data, even though there was only one.

The report could say which components appear under all thirty combinations, and test the set on new questions about dates that played no part in choosing it.

</details>

<details class="worked-example">
<summary>AI safety: the fortieth version of a scenario</summary>

A team wants to know whether an agent will turn off the log that records its actions. In the first test scenario the agent does nothing of the kind. The team rewrites the scenario to add pressure, and keeps rewriting it until the agent does so in version 40. It then runs version 40 another 100 times and reports that the agent turns off its log in 12% of runs.

**Rosenthal.** Thirty-nine scenarios in which nothing happened are in the file drawer. A reader who sees only version 40 takes the 12% as a fact about the agent.

**Simmons, Nelson and Simonsohn.** In 4 of the 100 runs the agent turned the log off. In 8 more it wrote the command and did not run it. The team decided to count those 8 after seeing that the total was 4. The rule can be defended, and the report does not say that it tripled the number.

**Gelman and Loken.** The 100 runs were new, so they are a fair sample of version 40. Had version 40 failed, there would have been a version 41. A procedure that continues until it succeeds could find such a scenario for many agents, so finding one says little about how this agent compares with others.

The search damages one claim and leaves another intact. "The agent can do this" needs one real case, however long the team looked for it. The rate, whether 4% or 12%, depends on which scenario was chosen. People who have not seen the results could write forty new scenarios, and the team could run and report all of them.

</details>

<details class="worked-example">
<summary>Agent evaluation: an agent that ran only one analysis</summary>

An agent is asked which of two models is better on 500 questions that both have answered. Its log is complete and shows one analysis. The agent left out 35 questions on which an answer was cut off, and found model A ahead on the other 465, by 71% to 67%, with p = 0.03. The report says that model A is better, and that one analysis needs no correction for multiple tests.

**Rosenthal.** The agent's file drawer is empty, and its log shows it. The log does not cover the person who started the agent four times and kept the clearest report. The other three reports are in that person's drawer.

**Simmons, Nelson and Simonsohn.** The report does not mention the 35 questions. Model A writes longer answers and is cut off more often. With those questions included, the scores are 68% and 66%, and half of the difference is gone.

**Gelman and Loken.** The question is what the agent would have done with other data. For a human analyst that can only be imagined. An agent can be run again. Take the same answers and exchange the labels A and B at random, question by question, so that neither model is really better. Give the agent 200 datasets made in this way. If it reports a significant difference in 44 of them, its error rate is 22% and not 5%, most likely because it chooses a different reasonable analysis for each dataset.

One analysis with a complete log can still have more than four times the error rate it states. If the 200 datasets give a rate near 5%, the agent's own choices did not raise its error rate. The four starts and the 35 missing questions would still have to be reported.

</details>

<details class="worked-example">
<summary>Science: an agent benchmarking its own method</summary>

An agent develops a new method for predicting protein stability and compares it with three published baselines on five datasets. It reports that its method is best on four of the five.

**Rosenthal.** The agent tried two hundred configurations of its own method and reported the best. The baselines were run once at their default settings. The other hundred and ninety-nine configurations are in the file drawer.

**Simmons, Nelson and Simonsohn.** After the first round of results, the agent dropped proteins over a size cutoff, which improved its own numbers. The exclusion is reported, its effect on the comparison is not.

**Kerr.** The report says the method was designed for small proteins. That framing appeared after the results showed it did best on them.

**Gelman and Loken.** Even if the agent had run one configuration, its choice of datasets, metric and cutoff followed from interim results. Had the first results come out differently, it would have made different choices, so the reported comparison does not carry the error rate a single planned test would.

</details>

<details class="worked-example" id="eighteen-genes">
<summary>History of science: eighteen genes for depression</summary>

When many studies report similar results, their agreement looks like strong evidence. From the 1990s, researchers looked for genes linked to depression by choosing a gene that seemed likely and testing it. Many studies reported a link. One of them, published in 2003, found that stressful events led to depression more often in people with one version of a gene, and it was cited more than 8,000 times. In 2019 the behavioral geneticist Richard Border and colleagues took the 18 genes studied most often and tested them in groups of 62,138 to 443,264 people.

> As a set, depression candidate genes were no more associated with depression phenotypes than noncandidate genes
>
> — [Border et al. (2019), "No Support for Historical Candidate Gene or Candidate Gene-by-Interaction Hypotheses for Major Depression across Multiple Large Samples," *American Journal of Psychiatry*](https://pmc.ncbi.nlm.nih.gov/articles/PMC6548317/)

**Rosenthal.** An earlier review had looked at ten years of studies in psychiatry on genes combined with life events. Of the first reports of a new link, 96% were positive. Of the attempts to repeat one, 27% were ([Duncan and Keller, 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3222234/)). The difference suggests that many first attempts that found nothing were never published.

**Simmons, Nelson and Simonsohn.** A study of this kind involves many choices: which gene, which version of it, how to define depression, and which life events to count. The studies in the same review were also small, with half of them including 345 people or fewer.

**Gelman and Loken.** The problem does not require a deliberate search for a positive result. A researcher who tested one gene and one kind of stress could have made both choices after seeing the data, and would have reported a single analysis. Border's team registered its main plan before running the analyses, tried several definitions of depression and of stress, and reported all of them. One gene showed a link in one of the two large groups and not in the other, and a reader can see how many tests stand behind that one result.

For about twenty-five years, researchers published positive results that a much larger test did not support. The published studies did not show how many analyses had been run, or how many studies had found nothing.

</details>

<details class="worked-example" id="dead-salmon">
<summary>Humorous history of science: a dead salmon in a brain scanner</summary>

The 2012 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2012) in Neuroscience (a parody of the Nobel Prize, given for real research that makes people laugh and then think) went to four researchers who scanned a dead salmon. In 2005 they put it in a brain scanner, showed it photographs of people and asked it what the people were feeling. The usual analysis seemed to find activity in the salmon's brain. A scan like this one makes a separate test at each of thousands of points, and some of those tests come out positive by chance. When the analysis was corrected for the number of tests, no activity was left.

The scan began as a way to have some fun with a routine job. Craig Bennett, then a graduate student, and his colleagues had to test new settings on the scanner, and they looked for the strangest things they could buy at a grocery store. They scanned a pumpkin, then a Cornish game hen, then the salmon, which [the published paper](https://teenspecies.github.io/pdfs/NeuralCorrelates.pdf) notes "was not alive at the time of scanning." Three years later Bennett ran the old data through the usual analysis and saw a cluster of active points in the middle of the brain:

> If they would have been anywhere else the salmon would have been just a curious anecdote, but now we had a story
>
> — [Craig Bennett (2009), "The Story Behind the Atlantic Salmon"](https://prefrontal.org/blog/2009/09/the-story-behind-the-atlantic-salmon/)

**Rosenthal.** A picture of a brain scan shows the points that passed the test. The thousands that did not pass are left dark, and nothing in the picture says how many there were. In this case the whole file drawer was inside one study.

**Simmons, Nelson and Simonsohn.** Leaving out the correction was a choice that many researchers made. Among studies published in five journals in 2008, between a quarter and 40% did not report one.

**Gelman and Loken.** No one had tried one analysis after another. Even a plan fixed in advance would have tested thousands of points. A choice did enter afterwards, because the active points mattered only for where they were. Anywhere else, Bennett says, there would have been no story, so what was reported depended on how the data came out.

Reviewers for the conference where it was first presented took it for a prank. Asked whether it was a joke, Bennett [replied](https://languagelog.ldc.upenn.edu/nll/?p=1746): "The scanning was a bit of a joke, but the subsequent discussion is quite serious." A method that finds thought in a dead fish needs a correction before anyone relies on what it finds in a living person. The same check can be made on a language model that has learned nothing, as in [a high score for explanations of a random model](/measurement/validity/#random-model).

</details>

<details class="worked-example" id="coin-universe">
<summary>Humorous pop culture: let's just say it's heads</summary>

In an episode of [*Futurama*](https://www.imdb.com/title/tt0757485/), Professor Farnsworth makes a box that contains another universe. It has the same people in it, with one difference: every coin toss came out the other way. In one universe Leela once tossed a coin to decide whether to go out with Fry, and it came up tails. In the other it came up heads, and they are married.

When Gelman and Loken ask how many analyses stand behind a result, they are asking about the other universe. A researcher runs one analysis and reports it. If the data had come out differently, the same researcher might have run another one, for reasons that would have seemed just as good. Only one of the two is ever seen, as each Leela knew only one coin.

At the end of the episode Leela decides whether to give Fry another chance. She tosses the coin and looks at it, and Fry asks what it is. "Y'know," she says, "let's just say it's heads."

It is a sweet ending, and as a report of an experiment it is a disaster. She had a rule, she saw the result, and she announced the one she wanted. An evaluator who fixes a rule for choosing the best prompt, and then keeps the one they liked anyway, has done the same. The report says "heads," and no one can tell from it what the coin said.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Analyses fixed before the data | [Preregistration](https://www.pnas.org/doi/10.1073/pnas.1708274114) of hypotheses and analysis plans | Choices nobody thought to register |
| Results depend on run-to-run choices | Benchmarking that varies data splits, initialization and hyperparameters and reports the spread, as in [Bouthillier et al.](https://arxiv.org/abs/2103.03098) | Choices of dataset and metric |
| Adaptive analyses use up a test set | Controlled reuse of a holdout set, as in [reusable-holdout methods](https://arxiv.org/abs/1506.02629) | Analyses run outside the controlled holdout |
| Many tests run on one dataset | Dividing the significance level by the number of tests run, the Bonferroni correction (Dunn, 1961) | Analyses that would have been run had the data come out differently, which leave no count to divide by |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Best of many configurations reported, number not stated | Selection unknown | "The reported configuration is the best of an unstated number." |
| Number of configurations and selection rule reported | Selection disclosed | "We tried N configurations and report the best by validation score." |
| Number of tests stated and threshold corrected | False positives controlled across the tests run | "We ran N tests and judged each at α/N (Bonferroni)." |
| Analysis choices fixed in a registered plan | Choices independent of the results | "Analyses followed the plan registered at R before the data were seen." |
| Result reported across seeds, splits and reasonable alternatives | Robustness to forking choices | "Across K alternatives the effect ranged from A to B." |

## Limitations

These accounts come from psychology and the life sciences, where a study is costly and the analyses behind it number in the tens. An AI system can run millions, which makes the file drawer larger and the record of what was tried easier to keep, since every run can be logged. The accounts are also framed in terms of significance tests, and the corrections they suggest do not carry over directly to comparisons of benchmark scores.

## Open question

**Should analyses that were never run count against the analysis reported?** Gelman and Loken argue that they should, since the error rate depends on what the researcher would have done with other data. For a human researcher, that can only be imagined.

*In AI evaluation:* an agent can be run again on altered data to see which analyses it would have chosen. How should the answer change the weight given to its original result?

---

## Textbook chapters

Lakens, *Improving Your Statistical Inferences*, an open textbook written for researchers who design experiments and report hypothesis tests. Free online: [chapter 13](https://lakens.github.io/statistical_inferences/13-prereg.html).

| Chapter | Topics | Principle |
|---|---|---|
| [13.1–13.2](https://lakens.github.io/statistical_inferences/13-prereg.html#preregistration-of-the-statistical-analysis-plan), "Preregistration of the Statistical Analysis Plan" and "The value of preregistration" | Bem's precognition studies; study registries; the drop in significant trial results after primary outcomes had to be registered | **Severity made visible**: preregistration lets a reader judge how severely a hypothesis was tested; it does not by itself make a study better |
| [13.3–13.6](https://lakens.github.io/statistical_inferences/13-prereg.html#how-to-preregister), "How to preregister" through "What Does a Formalized Analytic Strategy Look Like?" | Reporting standards; sample size justification; analysis code run on simulated data; deviations and their effect on severity and validity | **Code before data**: the most transparent preregistration is the analysis code, written before the data exist |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Fidler and Wilcox, "Reproducibility of Scientific Results," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/scientific-reproducibility/) | 2018 | Philosophy of science | **Publication bias and questionable research practices**: the file drawer, p-hacking, HARKing |
| [Gelman and Loken, "The garden of forking paths"](https://sites.stat.columbia.edu/gelman/research/unpublished/p_hacking.pdf) | 2013 | Statistics | **Forking paths**: data-dependent analysis creates a multiple-comparisons problem without fishing |
| [Bouthillier et al., "Accounting for Variance in Machine Learning Benchmarks"](https://arxiv.org/abs/2103.03098) | 2021 | Machine learning | **Benchmark variance**: data sampling, initialization and hyperparameters change conclusions |
| [Nosek et al., "The preregistration revolution," *PNAS*](https://www.pnas.org/doi/10.1073/pnas.1708274114) | 2018 | Metascience | **Preregistration**: fixing hypotheses and analyses before the data are seen |
| [Dwork et al., "Generalization in adaptive data analysis and holdout reuse"](https://arxiv.org/abs/1506.02629) | 2015 | Machine learning | **Reusable holdout**: repeated adaptive use of a holdout set erodes its validity unless access is controlled |
| Simmons, Nelson and Simonsohn, "False-Positive Psychology," *Psychological Science* (DOI [10.1177/0956797611417632](https://journals.sagepub.com/doi/10.1177/0956797611417632)) | 2011 | Psychology | Original simulation of researcher degrees of freedom |
| Rosenthal, "The file drawer problem and tolerance for null results," *Psychological Bulletin* (DOI [10.1037/0033-2909.86.3.638](https://doi.apa.org/doi/10.1037/0033-2909.86.3.638)) | 1979 | Psychology | Original statement of the file-drawer problem |
| Kerr, "HARKing: Hypothesizing After the Results are Known," *Personality and Social Psychology Review* (DOI [10.1207/s15327957pspr0203_4](https://journals.sagepub.com/doi/10.1207/s15327957pspr0203_4)) | 1998 | Psychology | Original account of HARKing |
| [Hardwig, "Epistemic Dependence," *Journal of Philosophy* 82(7)](https://www.jstor.org/stable/2026523) | 1985 | Philosophy | **Epistemic dependence**: authors rely on results none of them can check alone |
| Dunn, "Multiple Comparisons among Means," *Journal of the American Statistical Association* 56(293), pp. 52–64 | 1961 | Statistics | **Bonferroni correction**: each of N tests judged at the significance level divided by N |
| [Bennett, Baird, Miller and Wolford, "Neural Correlates of Interspecies Perspective Taking in the Post-Mortem Atlantic Salmon: An Argument for Proper Multiple Comparisons Correction," *Journal of Serendipitous and Unexpected Results* 1(1)](https://teenspecies.github.io/pdfs/NeuralCorrelates.pdf) | 2010 | Neuroscience | **Many tests in one study**: activity in a dead fish that a correction removes |
| [Border et al., "No Support for Historical Candidate Gene or Candidate Gene-by-Interaction Hypotheses for Major Depression across Multiple Large Samples," *American Journal of Psychiatry* 176(5)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6548317/) | 2019 | Psychiatric genetics | **A registered test of a published record**: 18 genes, large samples, all outcomes reported |
| [Duncan and Keller, "A Critical Review of the First 10 Years of Candidate Gene-by-Environment Interaction Research in Psychiatry," *American Journal of Psychiatry* 168(10)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3222234/) | 2011 | Psychiatric genetics | **Publication bias**: first reports are positive far more often than attempts to repeat them |
