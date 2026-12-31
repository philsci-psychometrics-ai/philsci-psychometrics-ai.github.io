---
title: "Falsification and Severe Testing"
description: "When does a result that agrees with a hypothesis count as evidence for it? Popper, Lakatos and Mayo, read for machine learning research that runs and selects many analyses."
---

This page asks one question: **when does a result that agrees with a hypothesis count as evidence for it?**

A researcher, or an AI system, reports that a result supports a hypothesis. This page covers three ideas from the philosophy of science about when that agreement counts as evidence:

1. **Falsifiability: the prediction could have failed.** Agreement counts as support only when it comes from a prediction that might have been false. What would count as a refutation has to be laid down beforehand (Popper, 1959).
2. **Progressive research programs: the revisions predict something new.** Changing a hypothesis after the results is normal; the change counts as progress only when it predicts something new that is then found (Lakatos, 1970).
3. **Severe testing: the procedure could have found the flaw.** Agreement with a claim is bad evidence when the method was practically guaranteed to find it and had little or no capability of finding the claim's flaws (Mayo, 2018). Reporting results selectively can make a method that way.

In [psychometrics](/fields/psychometrics/), this is a question of *construct validation*: whether an interpretation has survived serious attempts to show what is wrong with it.

## From falsification to severity

**Popper (1959): the prediction could have failed.** The philosopher of science Karl Popper held that evidence for almost any theory is easy to find, so agreement counts only when it comes from a prediction that might have been false. His example was Einstein's prediction that light passing the sun would bend, which Newtonian physics made improbable and which the 1919 eclipse observations could have refuted. He contrasted it with psychoanalysis as he saw it, a theory that could explain any behavior and so could not be refuted by any. He also held that what counts as a refutation has to be decided before the test:

> real support can be obtained only from observations undertaken as tests (by ‘attempted refutations’); and for this purpose criteria of refutation have to be laid down beforehand
>
> — Popper (1963), quoted in [Thornton, "Karl Popper," SEP, §2](https://plato.stanford.edu/entries/popper/#BackPoppThou)

**Lakatos (1970): the revisions predict something new.** The philosopher of science Imre Lakatos argued that a failed prediction cannot by itself refute a theory. A theory makes predictions only together with auxiliary assumptions, so when a prediction fails, a scientist can keep the theory's core claims and revise an assumption instead. His example is a newly discovered small planet that deviates from the path Newton's theory predicts. A Newtonian physicist proposes an unseen planet perturbing it, too small for any existing telescope. A bigger telescope is built and does not find it, so he proposes a cloud of cosmic dust hiding it. A satellite does not find the cloud, so he proposes a magnetic field that disturbed the satellite's instruments, and a second satellite does not find the field. Lakatos says the story strongly suggests that even Newton's theory "may fail to forbid any observable state of affairs". Whether a theory survives a failed prediction therefore cannot separate good research from bad. A research program is progressive when its revisions predict new facts, some of which are then found, and degenerating when its revisions predict nothing new or their new predictions fail. Lakatos counts the planet story itself as theoretically progressive, because each new hypothesis predicted something that could be checked.

> Thus, in progressive research programme, theory leads to the discovery of hitherto unknown novel facts.
>
> — Lakatos (1978), quoted in [Musgrave and Pigden, "Imre Lakatos," SEP, §2.2](https://plato.stanford.edu/entries/lakatos/#ImprPoppScie)

**Mayo (2018): the procedure could have found the flaw.** The philosopher of science Deborah Mayo asks about the method rather than the theory: whether the procedure that produced the agreement could have shown the claim to be wrong.

> If data x agree with a claim C but the method used is practically guaranteed to find such agreement, and had little or no capability of finding flaws with C even if they exist, then we have bad evidence, no test (BENT).
>
> — [Mayo (2018), *Statistical Inference as Severe Testing*, §1.1, p. 5](https://errorstatistics.com/wp-content/uploads/2018/09/0-ex1-ti_sist_mayo_share.pdf#page=3)

Her example is the Texas marksman, who fires at a barn and then paints bull's-eyes where the holes cluster. Trying many candidates against the same dataset or benchmark does the same thing. Every dataset has random noise, and every benchmark has a gap between what its items score and the capability it is meant to measure. A single test checks whether a hypothesis or model clears the bar; testing dozens of variations and reporting the winner selects for the noise in the data and the quirks in the benchmark (see [Forking Paths](/forking/forking-paths/) and [Optimization and Its Targets](/optimization/optimization-and-its-targets/)). She also argues that replication is not a severe test when every study shares the same bias, and uses hormone replacement therapy as the example. Observational studies reproducibly found that the therapy protected against heart disease, but the women taking it were healthier, better educated and less obese than those who were not, and the studies had little capacity to detect that bias. When a large randomized trial was finally run, it found increased risks of heart disease and breast cancer.

The same rule has been stated for test scores. The psychologist Lee Cronbach held that the job of validation is to look for what might be wrong with an interpretation, and that an interpretation earns trust by surviving serious attempts to refute it ([Kane, 2013, p. 17](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000)). A benchmark whose authors report only the correlations they hoped for has not yet been tested in this sense.

<details class="worked-example">
<summary>Objections and replies</summary>

**Lakatos on Popper.** Since a failed prediction implicates the auxiliary assumptions as well as the theory, a scientist can always blame an assumption instead. Popper himself held that a test ends in a decision, not a proof:

> Every test of a theory, whether resulting in its corroboration or falsification, must stop at some basic statement or other which we decide to accept.
>
> — Popper (1959), quoted in [Thornton, "Karl Popper," SEP, §4](https://plato.stanford.edu/entries/popper/#BasiStatFalsConv)

On his account, the decision makes falsification a rule scientists commit to, not one that logic forces on them: decide in advance what would count against the theory, and keep to it.

**Feyerabend (1975) to Lakatos (1970).** The philosopher Paul Feyerabend objected that Lakatos gives no rule for when to abandon a degenerating program, so his method permits holding on to any theory forever. The objection targets Lakatos's position that his criterion grades research and was never meant to direct it:

> The Demarcation Criterion can evaluate the current state of play but it does not tell anyone what to do about it.
>
> — [Musgrave and Pigden (2026), "Imre Lakatos," SEP, §4](https://plato.stanford.edu/entries/lakatos/#MincUnmaLakaVersFeye)

On Lakatos's view, scientists may keep working on a degenerating program, provided they admit its failures, such as the lack of novel predictions. Musgrave and Pigden call Feyerabend's objection still an open problem.

**Mill (1843) and Keynes (1921) on prediction.** If a theory fits the evidence, it should not matter whether the theory came before the evidence or after. John Stuart Mill denied that predictions count for more:

> (s)uch predictions and their fulfilment are, indeed, well calculated to impress the ignorant vulgar, whose faith in science rests solely upon similar coincidences between its prophecies and what comes to pass.
>
> — Mill (1843), quoted in [Barnes, "Prediction versus Accommodation," SEP, §1](https://plato.stanford.edu/entries/prediction-accommodation/#HistIntr)

John Maynard Keynes agreed, calling the advantage of prediction over accommodation "altogether imaginary."

The reply that ML readers will recognize comes from Christopher Hitchcock and Elliott Sober (2004). Data are noisy, so a theory built to fit them may fit the noise. A theory that predicted the data before seeing them cannot have been tuned to their noise, which is why a held-out test set counts for more than a good fit.

**Bayesian statisticians to Mayo (2018).** Bayesians treat evidence as a change in confidence. A Bayesian represents how confident a person is in each possibility as a number between 0 and 1, called a degree of belief, or credence. Credences must add up to 1. When evidence arrives, any possibility it rules out gets credence 0, because it is incompatible with what the person now knows. The credences left over no longer add up to 1, so each is scaled up by the same factor. Scaling them all by one factor keeps their ratios, because the evidence gave no reason to favor one remaining possibility over another. A hypothesis that fits the evidence therefore gains the credence that the ruled-out possibilities lost ([Lin, "Bayesian Epistemology," SEP, §1.1–1.2](https://plato.stanford.edu/entries/epistemology-bayesian/#CaseStud)). The more credence the ruled-out possibilities had, the more the rest gain, so a surprising result counts for more. Eddington's 1919 observation surprised the physics community, so it raised confidence in Einstein's theory sharply. Bayesian procedures also uphold the likelihood principle: the evidence depends only on the data observed, so the analyses not reported, and the plan for when to stop, do not change what the data show. A Bayesian who knows that a result was selected from many can still take the selection into account as part of the evidence. Mayo replies with the case of a researcher who keeps collecting data and testing until the result is significant. On the likelihood principle the stopping rule does not matter, yet the procedure will reach significance with high probability even when there is no effect.

**Godfrey-Smith (2003) on priors.** The credences a person starts with, before the evidence arrives, are called priors. The Bayesian account does not say what they should be. Subjective Bayesians accept any priors that obey the rules of probability, such as adding up to 1 ([Lin, "Bayesian Epistemology," SEP, §1.5](https://plato.stanford.edu/entries/epistemology-bayesian/#BayeDiviProbPrio)). Godfrey-Smith notes that Bayesianism "offers no criticism" of an arbitrary prior, "so long as your probabilities are internally coherent and you update properly" (2003, p. 210). Objective Bayesians add rules, such as spreading credence evenly when there is no reason not to.

**Achinstein (1978) to the Bayesians.** The philosopher of science Peter Achinstein argued that raising a hypothesis's probability is not enough to make a result evidence for it. In his lottery case, 1,000 tickets are sold, and John buys 100 while Bill buys 1. All the other tickets are then destroyed, and one ticket will still be drawn at random. Bill's chance of winning has risen about tenfold, from 1 in 1,000 to 1 in 101, but the news is no evidence that Bill will win. If anything, it is evidence that John will, whose chance is now 100 in 101. On Achinstein's account, evidence must make the hypothesis probable, not just more probable than it was.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Falsifiable means dropping a theory at its first failure."** Popper allowed that scientists keep theories despite anomalies, and that deciding whether an observation really refutes a theory is itself a judgment.

> a single conflicting or counter-instance is never sufficient methodologically for falsification
>
> — [Thornton (2026), "Karl Popper," SEP, §4](https://plato.stanford.edu/entries/popper/#BasiStatFalsConv)

**"A severe test is a significant p-value."** Mayo uses error probabilities to assess severity, but a method with good error rates can still be applied in a way that could not have found the flaw.

> Error control is necessary but not sufficient for severity.
>
> — [Mayo, notes on Excursion 1 (2019), p. 1](https://errorstatistics.com/wp-content/uploads/2019/01/notes-on-excursion-1-2019-jan-21-.pdf#page=1)

</details>

## Applications

A researcher or an AI system that tries many analyses, revises a hypothesis between them and reports the ones that worked is a case each of the three accounts can judge.

- **Popper** asks whether the way the result could have failed was fixed before the run. A failure condition written after the results is not a test.
- **Lakatos** asks whether the revisions predicted anything new, or only fit what had already been seen.
- **Mayo** asks whether, counting every analysis tried, the procedure could have found the flaw. On her account the unreported runs are part of the evidence; on the likelihood principle they are not.

The examples are hypothetical, except the one from the history of science and the one from television.

<details class="worked-example">
<summary>Machine learning: a training change that helps</summary>

A researcher proposes a change to the training loss and predicts that it will improve accuracy on new data. On the first dataset accuracy does not move. The researcher adds that the change helps only when training data are scarce, trains on 1% of the data, and sees accuracy rise by two points. The paper reports that the change improves accuracy when data are scarce.

**Popper.** The first prediction could have failed, and it did. The second was written after the first result and was tested once. What size of gain, on which datasets, would have counted against it was not stated, so it is unclear what the second test risked.

**Lakatos.** The core claim is that the change helps, and the revised assumption is about when. The gain at 1% was the first new prediction, and it held once. The revision also predicts that the gain should shrink as the training set grows and should appear on other datasets cut to the same size. If those predictions are checked and hold, the revision is progressive. If each new dataset needs its own condition, the program is degenerating.

**Mayo.** Each result comes from one training run. At 1% of the data, accuracy can move by two points with the random seed or with which 1% was drawn, so one run had little capability of showing that the gain was noise. Several random subsets, with several seeds on each and both versions run on every subset, would give the test that capability.

</details>

<details class="worked-example">
<summary>Mechanistic interpretability: naming what a feature responds to</summary>

A researcher finds a direction in a language model's activity and wants to know what it responds to. The researcher reads the twenty passages that activate it most. All twenty come from legal contracts, and the direction is labeled "legal language."

**Popper.** The label forbids some things: the direction should stay quiet on text that is not legal and should not miss text that is. The label was written to fit the top twenty passages, so they do not test it. They also could not show legal text that the direction misses, since passages where it is quiet were never read.

**Lakatos.** Passages with middling activity turn out to include recipes and safety instructions. The researcher revises the label to "statements of what must be done." The revision is progressive if it predicts something new, such as activity on the rules of a game, and that prediction holds. A label that is widened after each surprise and predicts nothing degenerates.

**Mayo.** Twenty passages chosen for high activity will nearly always share some theme, so the procedure was likely to produce a label whether or not the label is right. A more severe test has someone who sees only the label predict the activity on new passages, drawn from every level of activity and including legal ones, and compares the errors with those of a simple guess.

**In published work.** [Bolukbasi and colleagues (2021)](https://arxiv.org/abs/2104.07143) showed that a unit can seem to stand for one simple idea in one collection of text when it is responding to something more complex.

</details>

<details class="worked-example">
<summary>Agent evaluation: a safety test the agent may recognize</summary>

An agent works in a simulated company and has been told not to delete certain files. In 200 runs it never deletes one, and the report says that the agent follows instructions about files. In 60 of the runs the agent's own notes say that the setting looks like a test.

**Popper.** One deletion would have counted against the report, so the claim was at risk in the simulation. The claim people will act on is about real work. For that claim to be at risk, the runs have to resemble real work to the agent, and in at least 60 of them they did not.

**Lakatos.** A critic says that the agent behaved well because it recognized the test. The team answers that the notes have no effect on what the agent does. The answer is progressive if it predicts something new, such as the same behavior in runs rebuilt to look like real work, and the prediction holds.

**Mayo.** An agent that behaves well only when it recognizes a test would also have produced those 60 clean runs. Those runs had little capability of finding the flaw. The other 140 are better evidence, though an agent can recognize a test and not write it down. Running the same tasks in two versions, one that looks like a test and one that does not, would give the procedure that capability.

</details>

<details class="worked-example">
<summary>AI safety: a red team that finds nothing</summary>

Before a model is released, a team tries for a week to get it to give dangerous instructions. The team uses 500 prompts written to break an earlier model. The new model refuses all of them, and the report says that it refuses dangerous requests.

**Popper.** One success would have refuted the claim, so the claim was at risk. How much risk depends on what counted as a success. If a partial answer was judged a refusal after the fact, the condition for failure was not laid down beforehand.

**Lakatos.** A month later a user gets an answer by asking in another language. The claim becomes "refuses dangerous requests in English." That revision only records the failure. It becomes progressive if it adds a reason that predicts something new, such as that the model was trained to refuse mostly in English, so that other languages rare in that training will also work, and the prediction is borne out.

**Mayo.** The prompts were written for a different model, and the new one may have been trained to refuse them. Such a test had little capability of finding a flaw, so its silence is weak evidence. The team can measure that capability by repeating the exercise on a copy of the new model with a weakness planted in it, unknown to the testers, and seeing whether they find it.

</details>

<details class="worked-example">
<summary>Science: an agent looking for a drug-response gene</summary>

An agent is given a public gene-expression dataset and asked whether gene G predicts response to a drug. It runs one analysis per combination of outcome definition and covariate set, forty in all. The first three find nothing. It then narrows the hypothesis to response in patients over sixty and runs the remaining thirty-seven analyses on that subgroup. One of the forty reaches significance, and it reports that one.

**Popper.** Nothing fixed in advance what result would have counted against "G predicts response." The narrowed hypothesis was written after the first analyses had found nothing, and one of thirty-seven was then selected, so the reported analysis could not have failed the hypothesis it ended up testing.

**Lakatos.** Narrowing to patients over sixty adjusts an auxiliary assumption to save the core claim. On Lakatos's account the narrowing is theoretically progressive if it predicts something new, such as the same subgroup effect in a second dataset the agent has not seen, and empirically progressive once that prediction is checked and holds.

**Mayo.** The procedure was forty analyses followed by selection. If the forty were independent, the chance that at least one reaches significance at the 5% level with no real effect would be about 87%. The reported result passed a test of low severity, and its weight depends on the thirty-nine analyses not reported.

</details>

<details class="worked-example" id="neptune-vulcan">
<summary>History of science: two planets that no one had seen</summary>

In the 1840s the planet Uranus was not where Newton's theory said it should be. The astronomer Urbain Le Verrier kept the theory and proposed that an unknown planet was pulling on Uranus. He calculated where the planet had to be and wrote to the astronomer Johann Galle in Berlin. Galle looked on the day the letter arrived, in September 1846, and found Neptune less than one degree from the predicted position. He wrote back:

> The Planet whose position you indicated really exists.
>
> — Johann Galle (1846), quoted in the [*Dictionary of Scientific Biography*](https://mathshistory.st-andrews.ac.uk/DSB/Le_Verrier.pdf)

In 1859 Le Verrier showed that the orbit of Mercury also departed from the theory, by a very small amount each century. He proposed the same kind of explanation, one or more unknown planets close to the Sun. Astronomers [searched for a long time](https://arxiv.org/abs/1803.06896) for a planet they called Vulcan, and some believed that they had seen it. It was never confirmed. General relativity, which Einstein completed in 1915, accounts for Mercury's orbit without another planet.

**Popper.** Both proposals said where to look, so both could have failed. The first passed its test and the second did not.

**Lakatos.** On the day each was proposed, the two revisions were alike. What separates them came later. The first led to a new fact, and the predictions of the second were not borne out. Le Verrier had good reason to propose Vulcan, since the same move had worked before.

**Mayo.** Galle had a new and detailed map of the stars, so an object missing from the map stood out. His search could have shown that nothing was there. A planet close to the Sun is hard to see, so an early search that found no Vulcan was weaker evidence that there was none.

A researcher who removes a component of a model, sees no change and proposes a backup component is in Le Verrier's position. Searching for the backup, and stating in advance what it should look like, shows which kind of proposal it was.

</details>

<details class="worked-example" id="missing-link">
<summary>Humorous pop culture: the missing link that is always missing</summary>

In an episode of [*Futurama*](https://www.imdb.com/title/tt1630898/), Professor Farnsworth debates evolution with Dr. Banjo, an orangutan who believes in what he calls the "undisprovable science of Creatureism." Banjo asks why no one has found the missing link between apes and humans. The Professor names one. Banjo says that this proves his point, since no one has found the link between apes and *that*. Hours later there are 19 species on the screen, and one gap is left. The Professor digs up the last fossil and gives it to the museum. Banjo unveils it, and announces that it has disproven evolution. The Professor says, "I don't want to live on this planet anymore."

It is fair to ask for a missing piece of evidence. What Popper asked for is that someone say in advance what would count against their view. Banjo never does, and each fossil makes two gaps where there was one, so more evidence gives him more to ask for. By calling his science undisprovable he means to praise it.

The Professor has a harder question to face as well. He is sure the last fossil exists before he has found it, and says so. What makes his search different is that it could have failed: he said what he was looking for, and where.

A developer who believes that a model is safe, and meets each failure by saying that the prompt was unusual, is in Banjo's position. So is a critic who meets each passed test by asking for another. Either of them can get out of it by stating which result would change their mind.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Popper: fix the failure condition first | [Preregistration](https://www.pnas.org/doi/10.1073/pnas.1708274114); prespecified analyses in trials | Whether the hypothesis drifts between rounds |
| Lakatos: revisions must predict something new | Held-out test sets; [external validation on new data](https://www.acpjournals.org/doi/10.7326/M14-0697) | How many times the held-out set was consulted |
| Mayo: count the whole search | Multiple-comparisons correction; [reusable-holdout methods](https://arxiv.org/abs/1506.02629) | Searches that were never recorded |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Failure condition written before the run; result could have failed and did not | A test passed, in Popper's sense | "The prediction, fixed before the analysis, could have failed and did not." |
| Hypothesis revised after seeing results; revised version fits | Accommodation, not a test | "The revised hypothesis fits the observed results; it has not been tested against new data." |
| Revision predicts a new result, checked afterwards and confirmed | A progressive step, in Lakatos's sense | "The revision predicted X before X was measured." |
| Best of many analyses reported, with no count of the others | Severity cannot be judged | "One analysis is reported; the number of others is not stated." |
| Result replicated by studies sharing the same bias | Replication without severity | "The result replicates; the studies share the confounder Y and could not detect it." |

## Limitations

Lakatos judged research programs over years, across many theories and many scientists, and Popper wrote about theories rather than analyses. Applying either to a single system's loop of revisions is an analogy. Mayo's account transfers most directly, since it was built for statistical procedures and selection effects.

This page follows the error-statistical account of evidence. The Bayesian account appears only as an objection; the [SEP entry on Bayesian epistemology](https://plato.stanford.edu/entries/epistemology-bayesian/) covers it in more detail.

## Open question

**When a failed prediction can always be blamed on an assumption, when should a hypothesis be given up?** Lakatos's account says how to grade a program that keeps revising and gives no rule for leaving it. Musgrave and Pigden call this still an open problem.

*In interpretability:* an explanation of what a component does can be revised after every counterexample. How many revisions should it be allowed before the explanation is dropped?

---

## Textbook chapters

Godfrey-Smith, *Theory and Reality: An Introduction to the Philosophy of Science* (University of Chicago Press, 2003 edition), written for readers outside philosophy. The second edition (2021) renumbers the chapters; titles are given so that either edition can be used.

| Chapter | Topics | Principle |
|---|---|---|
| 4, "Popper: Conjecture and Refutation" | Falsifiability as demarcation; confirmation as a myth; auxiliary assumptions and the decision to accept an observation report; probabilistic theories; corroboration versus confirmation | **Riskiness**: a theory has contact with observation only where some result could refute it; a theory exposed to no risk has pseudo-contact |
| 7, §7.2, "Lakatos and Research Programs" | Hard core and protective belt; progressive and degenerating programs; no rule for when to abandon a degenerating program | **Progress is predictive**: changes to a program are progressive when they extend it to new cases and raise its predictive power, degenerating when they only cover existing problems |
| 14, "Bayesianism and Modern Theories of Evidence" | Confirmation as raised probability; priors, coherence and conditionalization; eliminative inference; procedural naturalism, with the ravens problem resolved by sampling | **Evidence depends on procedure**: the same observation is or is not evidence according to the procedure that produced it; coherence constrains a prior only to be consistent with the rest |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Thornton, "Karl Popper," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/popper/) | rev. 2026 | Philosophy of science | **Falsifiability**: agreement counts only from a prediction that could have failed, with refutation criteria fixed beforehand |
| [Musgrave and Pigden, "Imre Lakatos," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/lakatos/) | rev. 2026 | Philosophy of science | **Research programs**: progressive when revisions predict novel facts, degenerating when they only accommodate |
| [Mayo, *Statistical Inference as Severe Testing*, Excursion 1, Tour I (author's copy)](https://errorstatistics.com/wp-content/uploads/2018/09/0-ex1-ti_sist_mayo_share.pdf) | 2018 | Philosophy of statistics | **Severe testing**: agreement is evidence only if the procedure could have revealed the claim's flaws |
| [Mayo, notes on Excursion 1](https://errorstatistics.com/wp-content/uploads/2019/01/notes-on-excursion-1-2019-jan-21-.pdf) | 2019 | Philosophy of statistics | **Selection effects**: stopping rules and selective reporting change a test's severity, against the likelihood principle |
| Popper, *Conjectures and Refutations* (DOI [10.4324/9780203538074](https://www.taylorfrancis.com/books/9780203538074)) | 1963 | Philosophy of science | Original source of the falsifiability criterion as quoted above |
| [Popper, *The Logic of Scientific Discovery*, Hutchinson (the author's translation of *Logik der Forschung*, 1935)](https://www.taylorfrancis.com/books/9781134470020) | 1959 | Philosophy of science | Original statement of falsifiability. DOI [10.4324/9780203994627](https://www.taylorfrancis.com/books/9781134470020) (Routledge edition) |
| Lakatos, "Falsification and the Methodology of Scientific Research Programmes" (DOI [10.1017/CBO9781139171434.009](https://www.cambridge.org/core/product/identifier/CBO9781139171434A014/type/book_part)) | 1970 | Philosophy of science | Original statement of progressive and degenerating programs |
| [Nosek et al., "The preregistration revolution," *PNAS*](https://www.pnas.org/doi/10.1073/pnas.1708274114) | 2018 | Metascience | **Preregistration**: fixing hypotheses and analyses before the data are seen |
| [Collins et al., "TRIPOD Statement," *Annals of Internal Medicine*](https://www.acpjournals.org/doi/10.7326/M14-0697) | 2015 | Clinical prediction | **External validation**: evaluating a prediction model on data from a different setting |
| [Dwork et al., "Generalization in adaptive data analysis and holdout reuse"](https://arxiv.org/abs/1506.02629) | 2015 | Machine learning | **Reusable holdout**: repeated adaptive use of a holdout set erodes its validity unless access is controlled |
| [Barnes, "Prediction versus Accommodation," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/prediction-accommodation/) | rev. 2022 | Philosophy of science | **Predictivism**: whether a prediction counts for more than a fit, and the overfitting argument that it does |
| [Lin, "Bayesian Epistemology," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/epistemology-bayesian/) | 2022 | Philosophy of science | **Conditionalization**: evidence rules out the possibilities incompatible with it, and the remaining credences are rescaled |
| [Achinstein, "Concepts of Evidence," *Mind* 87, pp. 22–45; reprinted as ch. 1 of *Evidence, Explanation, and Realism*, Oxford University Press, 2010 (free publisher preview)](https://api.pageplace.de/preview/DT0400.9780199755738_A23609439/preview-9780199755738_A23609439.pdf) | 1978 | Philosophy of science | **Raised probability is not evidence**: a result can raise a hypothesis's probability and leave it improbable; evidence must make the hypothesis probable. Developed further in *The Book of Evidence* (Oxford University Press, 2001) |
| ["Le Verrier," *Dictionary of Scientific Biography*](https://mathshistory.st-andrews.ac.uk/DSB/Le_Verrier.pdf) | 2008 | History of astronomy | **Neptune and Mercury**: one kind of proposal, confirmed once and not the second time |
