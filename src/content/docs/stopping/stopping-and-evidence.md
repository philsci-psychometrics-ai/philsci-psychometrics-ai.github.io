---
title: "Stopping and Evidence"
description: "Does the evidence depend on when an experiment stops? Error statistics, the likelihood principle and anytime-valid inference, read for AI systems that check their results continuously."
---

This page asks one question: **does the evidence depend on when an experiment stops?**

An AI system can check its result after every batch of data, every training step or every evaluation item, and stop as soon as the result looks good. Whether that matters is disputed. On one view, two researchers with identical data can hold different evidence because they planned to stop differently. On another, the data are all that count. This page covers three positions from statistics:

1. **Optional stopping: the stopping rule changes the evidence.** A result reached by stopping when it looked good is weaker than the same result from a fixed plan (Mayo, 2018).
2. **The likelihood principle: only the data observed count.** Two researchers with the same data have the same evidence, whatever each one planned (Birnbaum, 1962).
3. **Anytime-valid inference: evidence can be made valid at any stopping time.** Some measures of evidence stay valid however often the data are checked (Ramdas et al., 2023).

In [psychometrics](/fields/psychometrics/) and psychology, this is a question of *statistical conclusion validity*: whether the stated error rate holds when the data were checked along the way.

## From the stopping rule to anytime validity

**Mayo (2018): the stopping rule changes the evidence.** On the error-statistical view of the philosopher Deborah Mayo, a result is evidence only if the procedure that produced it would rarely have produced it in error. A researcher who keeps testing until the result is significant has a procedure that almost always gets there:

> If a tester tries and tries again until significance is reached–optional stopping–significance will be attained erroneously with high probability.
>
> — [Mayo, notes on Excursion 1 (2019), p. 1](https://errorstatistics.com/wp-content/uploads/2019/01/notes-on-excursion-1-2019-jan-21-.pdf#page=1)

Statisticians have warned about this since the 1940s, when it was noticed in studies of extrasensory perception, and it remains common. In a survey of over 2,000 psychologists by Leslie John and colleagues (2012), 56 percent admitted deciding whether to collect more data after checking whether the results were significant.

**The likelihood principle (Birnbaum, 1962): only the data observed count.** Bayesian and likelihood statisticians hold the opposite view. The statistician Allan Birnbaum argued in 1962 that it follows from two principles many statisticians are inclined to accept:

> This principle has it that the likelihoods of hypotheses for the observed data completely fix the evidential impact of those data on the hypotheses.
>
> — [Romeijn, "Philosophy of Statistics," SEP, §3.2.2](https://plato.stanford.edu/entries/statistics/#NatEvi)

The entry's example is a student who claims to taste whether milk or tea went into the cup first. One researcher plans six cups. Another plans to stop at the first wrong answer. The student gets five right and then one wrong, so both researchers have the same six results. The first cannot reject the hypothesis that the student is guessing, and the second can, because the two plans make different results possible. A third researcher who would have stopped if she got hungry, and did not, can reject the hypothesis too. To a Bayesian, evidence that depends on what was in the researcher's head is not evidence about the student. The statistician Harold Jeffreys called the classical procedure "remarkable."

**Ramdas, Grünwald, Vovk and Shafer (2023): evidence valid at any stopping time.** A newer line of work in statistics, summarized by the statisticians Aaditya Ramdas, Peter Grünwald, Vladimir Vovk and Glenn Shafer, stops disapproving of peeking and builds tools that allow it. Its measures of evidence, called e-values, come from a betting game: evidence against a hypothesis is the money a gambler makes betting against it, starting from one dollar. Money made by betting fairly cannot be inflated by choosing when to stop counting, so

> we can repeatedly decide whether to collect more data based on the current e-value without invalidating later assessments, stopping whenever and for any reason whatsoever
>
> — [Ramdas, Grünwald, Vovk and Shafer (2023), "Game-Theoretic Statistics and Safe Anytime-Valid Inference," p. 2](https://arxiv.org/abs/2210.01948)

The approach gives error control without depending on the stopping rule, which goes some way toward dissolving the first two positions' quarrel. The authors note that the safety may cost power: a test valid at every stopping time can need more data than one built for a single fixed sample.

<details class="worked-example">
<summary>Objections and replies</summary>

**Bayesian statisticians to Mayo (2018).** The foregone conclusion is a property of p-values. Kadane and colleagues (1996) showed that, under standard assumptions, persistent sampling is not guaranteed to reach a chosen result when the evidence is computed the Bayesian or likelihood way. Defenders of classical statistics, Mayo among them, hold that treating the stopping rule as irrelevant opens the way to opportunistic choices in data collection.

**Ramdas and colleagues (2023) to the Bayesians.** Bayesian inference with a prior that states the statistician's beliefs before any data are seen is indeed unaffected by planned peeking. The trouble, they write, comes when default or pragmatic priors are used to test composite null hypotheses, especially priors that depend on the sample size or other features of the data. Those priors lose the protection the principle promised.

**The stopping rule as information.** Romeijn's entry notes a case where even Bayesians agree the stopping rule matters: when the reason for stopping depends on the thing being studied. A researcher who stops because the student's guesses are boring her has learned something about the student. The entry concludes that the controversy continues.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Bayesian methods are immune to peeking."** Only with a prior that states beliefs held before the data. With default or pragmatic priors, as are common for composite null hypotheses, and especially priors that depend on the data, peeking can mislead a Bayesian analysis too.

**"Anytime-valid methods let you stop whenever you like at no cost."** The cost is power. The error rate holds at every stopping time, but reaching a given level of evidence can take more data.

**"Correcting for multiple looks is the same as correcting for multiple analyses."** [Forking Paths](/forking/forking-paths/) is about how many analyses stand behind a result. This page is about how many looks at the same analysis do. An agent can do both at once.

</details>

## Applications

- **Error statistics** asks how often the system looked before it stopped. A comparison checked after every batch and stopped when significant has a false positive rate far above the one it reports. [Preregistering](/testing/falsification-and-severe-testing/#in-current-practice) the stopping rule is what lets a reader check which plan the system followed.
- **The likelihood principle** asks whether the analysis is one whose evidence really does not depend on the stopping rule, which means a prior that states beliefs held before the data.
- **Anytime-valid inference** asks whether the measure of evidence was built for continuous monitoring. Systems that check results as they arrive, as agents and online experiments do, need measures that stay valid when checked.

The examples are hypothetical.

<details class="worked-example">
<summary>Mechanistic interpretability: adding prompts until the effect is significant</summary>

A researcher switches off one component of a language model and compares accuracy with and without it. On the first 100 prompts accuracy is lower without the component, with p = 0.11. The researcher writes 100 more prompts and gets p = 0.07 for all 200. After another 100, p = 0.04 for all 300, and the researcher stops. The report says that the component has a significant effect.

**Error statistics.** Someone who tests at 100, 200 and 300 prompts, and stops at the first p below 0.05, will report an effect about 11% of the time when there is none. The report gives the last p-value and does not mention the first two tests, so a reader will take the error rate to be 5%.

**The likelihood principle.** The 300 results are the same whether the researcher planned 300 from the start or not. On this view they carry the same evidence, and the report should say how strongly they favor an effect of a stated size over none.

**Anytime-valid inference.** The researcher could use a measure of evidence that allows a check after every batch. It would ask for stronger results before reporting an effect, and the researcher could stop at any point.

New prompts cost almost nothing in this kind of study. Fixing the number at 2,000 before starting would avoid the problem and would also measure the size of the effect much better.

</details>

<details class="worked-example">
<summary>AI safety: testing until the failure rate looks low</summary>

A team may release a model if it gives harmful answers to fewer than 1% of test prompts. The team tests in batches of 100 and checks the rate after each batch. After the first batch the rate is 2%. After the fourth it is 3 in 400, or 0.75%. The team stops and reports a rate below 1%.

**Error statistics.** The team could stop at any batch where the rate looked good. A model that fails exactly 1% of the time has about a 37% chance of no failures in its first 100 prompts, and each further batch gives it another chance to pass. The procedure would often approve a model that should not pass. Even with the number fixed in advance, 3 failures in 400 would leave a true rate of about 2% possible.

**The likelihood principle.** Three failures in 400 prompts are the same evidence about the failure rate whether the team planned 400 prompts or stopped there because the rate looked good. A Bayesian with a prior fixed before testing reaches the same conclusion in both cases. That conclusion may still be that a rate above 1% is quite possible.

**Anytime-valid inference.** The team can compute a range for the failure rate that remains valid however often it is checked. It can look after every batch and stop once the whole range is below 1%. That will usually take far more than 400 prompts.

</details>

<details class="worked-example">
<summary>Agent evaluation: when the time ran out</summary>

An evaluator starts an agent on 500 tasks at once and lets them all run for six hours. When the time is up, 300 tasks have finished, and 240 of those succeeded. No one looked at the results before the end. The report gives a success rate of 80% and says that the stopping rule does no harm, because it was fixed in advance and had nothing to do with the results.

**Error statistics.** The usual complaint does not apply, since there was one look and no one was waiting for a good number. The procedure can still err in one direction. Quick tasks finish first, and quick tasks may be easier. If 40% of the other 200 would have succeeded, the rate over all 500 is 64%.

**The likelihood principle.** The principle says that the plan is irrelevant and that all the observed data count. "Still running after six hours" was observed for 200 tasks, and the report leaves it out. Leaving out data is not something the principle permits.

**Anytime-valid inference.** These methods allow stopping for any reason. They also assume something about how results arrive, for instance that each new task is a fair draw from the tasks of interest. Here the results arrived in order of speed. A range computed from the first 300 would describe tasks that finish early, however carefully it allowed for the stopping time.

The stop was fixed in advance and no one looked early, and the number can still be wrong. The report could say that 240 of the 500 tasks, or 48%, succeeded within six hours. A success rate without a time limit needs the other 200 to finish.

</details>

<details class="worked-example">
<summary>LLM evaluation: the day a model took the lead</summary>

A public website shows people two anonymous answers and asks which is better. After 10,000 votes between models A and B, model A has 5,100. The website had planned to count once, at 10,000 votes, and it reports that model A is significantly better, with p = 0.046. The company that makes model A had checked the count after every 100 votes, ready to announce a win on the first day that its model was significantly ahead. That day is today, and it announces the same result.

**Error statistics.** The website's error rate is the one it states. The company's is not. If the two models were equal, a single count would show model A significantly ahead 2.5% of the time, and checking after every 100 votes would show it at some point about 20% of the time. The votes are the same, and the evidence differs.

**The likelihood principle.** The plans are irrelevant, so the website and the company have the same evidence. That does not make the evidence strong, and how strong it is depends on the prior. Compare an exact tie with a view on which every possible share of the votes was equally likely beforehand. These votes are about 11 times more probable if the models are tied, although p is below 0.05. Compare a tie with a view that expected a close race, and the votes favor neither.

**Anytime-valid inference.** The website could publish a range for model A's share that remains valid at every moment. It would then not matter who was watching the count, or why they chose today.

Ignoring the company's repeated checks may sound lenient. With either of these priors, the position that ignores them finds the votes weaker than the p-value suggests. Collecting 10,000 new votes, with one count fixed in advance, would test the lead again.

</details>

<details class="worked-example">
<summary>Science: an agent comparing two prompting strategies</summary>

An agent compares two prompting strategies for a protein-function prediction task. It scores both on batches of 50 test items, runs a significance test after each batch, and stops after the seventh batch, when the new strategy first beats the old one at p below 0.05. It reports the new strategy as significantly better.

**Error statistics.** The agent tested seven times and stopped on the first success. The chance of at least one false positive across seven looks is far above 5 percent, so the reported p-value overstates the evidence.

**The likelihood principle.** A Bayesian comparison of the 350 items would give the same answer however the agent decided to stop, provided its prior stated beliefs held before the first batch. The agent's significance test has no such property.

**Anytime-valid inference.** An e-value computed after each batch could have been checked seven times, or seven hundred, and the agent could have stopped whenever the evidence was strong, with the error rate it reports still holding.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| The stopping rule changes the evidence | [Preregistered](/testing/falsification-and-severe-testing/) sample sizes and stopping rules; clinical trials with interim analyses planned in advance and the error rate spent across them | Stopping that was not planned |
| Only the data observed count | Bayesian analyses with priors that state beliefs held before the data | Default priors for composite nulls, and priors chosen in light of the data |
| Evidence valid at any stopping time | Online experimentation platforms that report always-valid p-values for continuously monitored tests | Power: the tests can need larger samples |
| Stopping when a score is precise enough | Adaptive tests, which choose each question from the answers so far and stop once the standard error of the ability estimate falls below a limit fixed in advance ([*AI Measurement Science*, §6.2](https://aimslab.stanford.edu/textbook/)) | Whether the score measures the right thing |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Fixed sample size, one test at the end | The reported error rate holds | "One test, at the planned sample size n." |
| Repeated tests, stopped at the first significant one | Less than the p-value says | "Tested after each of k batches and stopped at the first p below 0.05; the error rate is not 5 percent." |
| Bayesian analysis with a prior that states beliefs held before the data | Evidence unaffected by when the analysis stopped | "The prior states beliefs held before data collection and was registered then." |
| E-value or confidence sequence monitored throughout | Error control at any stopping time | "Monitored continuously with an anytime-valid test; stopped at e above 20." |

## Limitations

The three positions are live in statistics, and the page does not settle between them. Anytime-valid methods are recent, and their tools for complex models are still being built. How often AI systems in practice stop on a favorable look has not been measured.

## Open question

**Can two people with the same data have different evidence because they planned to stop at different times?** Error statisticians say yes, and Bayesians generally say no. Anytime-valid methods reduce what depends on the answer in practice, and the question remains.

*In agent evaluation:* an agent may stop testing without ever having stated a plan. If the stopping rule matters, what was the rule in that case?

---

## Textbook chapters

Godfrey-Smith, *Theory and Reality: An Introduction to the Philosophy of Science* (University of Chicago Press, 2003 edition).

| Chapter | Topics | Principle |
|---|---|---|
| 14, "Bayesianism and Modern Theories of Evidence" | Confirmation as raised probability; priors, coherence and conditionalization; procedural naturalism | **Evidence depends on procedure**: the same observation is or is not evidence according to the procedure that produced it |

Shafer and Vovk, *Game-Theoretic Foundations for Probability and Finance* (Wiley, 2019).

| Chapter | Topics | Principle |
|---|---|---|
| 1, "Borel's Law of Large Numbers" | Forecaster and Skeptic; testing a forecaster by betting against it | **Probability as a betting game**: a forecast is discredited when a bettor multiplies the capital it risks by a large factor |
| 10, "Using Testing Protocols in Science and Technology" | Cournot's principle; testing scientific models by betting; Jeffreys's law | **Reliability is empirical**: a model is valid to the extent that no betting strategy keeps profiting against it |
| 11, "Calibrating Lookbacks and p-Values" | Keeping part of the evidence when you look back at its peak; converting p-values to betting scores | **Looking back costs something, but not everything**: evidence measured at its best moment can be discounted to stay valid |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Romeijn, "Philosophy of Statistics," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/statistics/) | rev. 2025 | Philosophy of statistics | **The likelihood principle and optional stopping** |
| [Mayo, notes on Excursion 1](https://errorstatistics.com/wp-content/uploads/2019/01/notes-on-excursion-1-2019-jan-21-.pdf) | 2019 | Philosophy of statistics | **Optional stopping**: trying and trying again reaches significance in error |
| Mayo, *Statistical Inference as Severe Testing*, Cambridge University Press | 2018 | Philosophy of statistics | Error statistics and the stopping rule |
| [Ramdas, Grünwald, Vovk and Shafer, "Game-Theoretic Statistics and Safe Anytime-Valid Inference," *Statistical Science*](https://arxiv.org/abs/2210.01948) | 2023 | Statistics | **Anytime-valid inference**: evidence valid at every stopping time |
| Birnbaum, "On the Foundations of Statistical Inference," *Journal of the American Statistical Association* 57 | 1962 | Statistics | Derivation of the likelihood principle |
| Kadane, Schervish and Seidenfeld, "Reasoning to a Foregone Conclusion," *Journal of the American Statistical Association* 91 | 1996 | Statistics | Persistent sampling cannot force a Bayesian conclusion |
| Shafer and Vovk, *Game-Theoretic Foundations for Probability and Finance*, Wiley | 2019 | Probability | The betting foundations |
| John, Loewenstein and Prelec, "Measuring the Prevalence of Questionable Research Practices with Incentives for Truth Telling," *Psychological Science* 23(5) | 2012 | Psychology | The survey of questionable research practices, as reported by Ramdas and colleagues |
