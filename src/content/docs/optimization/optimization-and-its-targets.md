---
title: "Optimization and Its Targets"
description: "When does optimizing a score bring you closer to what the score stands for? Goodhart, Campbell, Manheim and Garrabrant, and Sutton's Bitter Lesson, read for machine learning systems built and run by optimization."
---

This page asks one question: **when does optimizing a score bring you closer to what the score stands for?**

Machine learning systems are built and run by optimization: a model trained to lower a loss, an agent rewarded for a benchmark score, a design search that maximizes a predicted property. This page covers three ideas from economics, social science and machine learning about what optimization does to a score:

1. **Goodhart's and Campbell's laws: a regularity tends to collapse once pressure is placed on it.** For a score, the regularity is its relation to the goal it stands for, and the pressure is using the score for control (Goodhart, 1975; Campbell, 1979).
2. **Goodhart effects: proxies fail in at least four ways.** Selecting on an imperfect proxy also selects for its noise, and selection can reach regions where the proxy's observed relation to the goal fails. Intervening on a proxy with an indirect link to the goal can change that link, and an agent whose goals differ from the optimizer's can cause the collapse (Manheim and Garrabrant, 2018).
3. **Reward hacking: over all policies, only trivial or equivalent proxies are unhackable.** Over the set of all stochastic policies, a proxy and the true reward are unhackable only if one gives every policy the same return or both order the policies the same way. Over finite sets of policies, nontrivial unhackable pairs that order them differently always exist (Skalse et al., 2022).

In [psychometrics](/fields/psychometrics/), this is a question of *construct-irrelevant variance*: whether a score rose because the ability rose, or because something else that affects the score did.

## From indicators to proxies

**Goodhart (1975) and Campbell (1979): a regularity tends to collapse once pressure is placed on it.** The economist Charles Goodhart observed, about monetary targets, that

> any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes.
>
> — Goodhart (1975), quoted in [Manheim and Garrabrant (2018), p. 1](https://arxiv.org/pdf/1803.04585#page=1)

The social scientist Donald Campbell had made a parallel point about indicators used to run institutions, such as test scores and crime statistics.

> The more any quantitative social indicator is used for social decision-making, the more subject it will be to corruption pressures and the more apt it will be to distort and corrupt the social processes it is intended to monitor.
>
> — Campbell (1979), quoted in [Manheim and Garrabrant (2018), p. 8](https://arxiv.org/pdf/1803.04585#page=8)

The version usually quoted is the anthropologist Marilyn Strathern's.

> When a measure becomes a target, it ceases to be a good measure
>
> — Strathern (1997), quoted in [Thomas and Uminsky (2020), p. 1](https://arxiv.org/pdf/2002.08512#page=1)

**Manheim and Garrabrant (2018): proxies fail in at least four ways.** The policy researcher David Manheim and the AI researcher Scott Garrabrant separate the mechanisms behind the law. They define a Goodhart effect as the case where

> optimization causes a collapse of the statistical relationship between a goal which the optimizer intends and the proxy used for that goal
>
> — [Manheim and Garrabrant (2018), p. 1](https://arxiv.org/pdf/1803.04585#page=1)

The first mechanism needs no one to misbehave. Any proxy has noise, and selecting on the proxy selects on the noise too.

> When selecting for a proxy measure, you select not only for the true goal, but also for the difference between the proxy and the goal.
>
> — [Manheim and Garrabrant (2018), p. 2](https://arxiv.org/pdf/1803.04585#page=2)

They call this regressional Goodhart and hold that it cannot be avoided, since

> an inexact metric necessarily leads to a divergence between the goal and the metric in the tail
>
> — [Manheim and Garrabrant (2018), p. 2](https://arxiv.org/pdf/1803.04585#page=2)

The other three mechanisms are extremal, where optimization pushes into a region where the proxy's relation to the goal was never observed; causal, where intervening to raise the proxy breaks its link to the goal; and adversarial, where another agent exploits the proxy.

The size of the regressional effect depends on [reliability](/measurement/reliability/). The psychologist Truman Kelley estimated a true score by moving the observed score toward the average of the group, and moving it further the less reliable the score ([1927, p. 177](https://catalog.hathitrust.org/Record/001280879)). With a reliability of 0.5, a configuration that scored 70 in a group averaging 60 would be expected to score about 65 on a fresh set of tasks.

**Skalse et al. (2022): over all policies, only trivial or equivalent proxies are unhackable.** The computer scientist Joar Skalse and colleagues give the machine-learning version a formal definition.

> We say that a proxy is unhackable if increasing the expected proxy return can never decrease the expected true return.
>
> — [Skalse et al. (2022), p. 1](https://arxiv.org/pdf/2209.13085#page=1)

They show that the condition is very strong: for the full set of stochastic policies, two reward functions can be unhackable only if one of them is constant or both order the policies the same way.

**Sutton (2019): the Bitter Lesson, and the reply.** The computer scientist Rich Sutton draws a different lesson from seventy years of AI research: methods built on human knowledge of a domain lose, in the long run, to search and learning at scale.

> general methods that leverage computation are ultimately the most effective, and by a large margin
>
> — [Sutton, "The Bitter Lesson" (2019)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)

His cases are chess, Go, speech recognition and computer vision, and his conclusion is about how systems should discover. In each of these cases the objective was fixed and well defined, a feature his essay does not discuss.

> We want AI agents that can discover like we can, not which contain what we have discovered.
>
> — [Sutton (2019)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)

The two lines of argument answer different questions. Sutton's concerns which methods reach an objective. Goodhart's and Campbell's concern whether reaching the measured objective reaches the intended one. A point Manheim and Garrabrant make links them: the more optimization power is applied, the more the gap matters.

> The importance of Goodhart effects depends on the amount of power directed towards optimizing the proxy
>
> — [Manheim and Garrabrant (2018), p. 1](https://arxiv.org/pdf/1803.04585#page=1)

<details class="worked-example">
<summary>Misreadings</summary>

**"Goodhart's law is about people gaming metrics."** Campbell's version is about people, but the regressional mechanism needs no agent at all.

> When selecting for a proxy measure, you select not only for the true goal, but also for the difference between the proxy and the goal.
>
> — [Manheim and Garrabrant (2018), p. 2](https://arxiv.org/pdf/1803.04585#page=2)

**"A better-designed reward can rule out hacking."** Skalse et al. show that the condition for an unhackable proxy is very strong, and that leaving terms out of a reward to make it narrower usually does not meet it.

**"The Bitter Lesson says optimization solves the problem."** Sutton's argument is about general methods versus built-in knowledge, and his examples are domains where success was well defined.

> general methods that leverage computation are ultimately the most effective, and by a large margin
>
> — [Sutton (2019)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)

</details>

## Applications

- **Goodhart and Campbell** ask whether a score kept tracking its goal after it became the thing being optimized.
- **Manheim and Garrabrant** ask which mechanism threatens the proxy: noise in the selected tail, a region the proxy was never validated in, an intervention that cuts the link, or an agent exploiting it.
- **Skalse et al.** ask whether the proxy can be raised while the goal falls, and note that for most proxies it can.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: the shortest list of active features</summary>

A team breaks a language model's activity into features and wants each feature to stand for one idea. It uses a simple score: how few features are active on a typical word. It tries forty settings and keeps the one with the lowest number, 20. The features look clean. Then a researcher checks the feature for words that begin with "s." It is active on "sun" and "seven" and silent on "snake." The feature for snakes has taken over the first letter as well, so one feature is active where there would have been two.

**Goodhart and Campbell.** Among the first settings the team tried, settings with fewer active features did have cleaner features. When the number became the target, that relation failed. Folding one idea into another lowers the number and makes both features harder to interpret.

**Manheim and Garrabrant.** Choosing the best of forty settings selects for whatever lowers the number. Some of that is clean features and some of it is folding. At the lowest numbers, where the team had not looked before, folding may be the larger part.

**Skalse et al.** The number and the goal can order the settings differently. The team could compare the two orders on a few ideas that can be checked directly, such as the first letter of a word, before it trusts the number to choose among all forty.

A check of that kind does not need the number at all. The team knows which words begin with "s," so it can count how many of them the feature misses in each setting.

**In published work.** [Chanin and colleagues (2024)](https://arxiv.org/abs/2409.14507) described this effect and named it feature absorption. They show that it is caused by optimizing for few active features when one idea includes another.

</details>

<details class="worked-example">
<summary>LLM evaluation: clinical notes scored by an LLM judge</summary>

A system listens to a doctor's visit and writes the clinical note. An LLM judge scores each note from 1 to 10. The judge was compared with clinicians on 200 notes from an early version of the system, and the two mostly agreed. The developers then train several versions to raise the judge's score and release the best one. The average goes from 7 to 9.

**Goodhart and Campbell.** The agreement with clinicians was observed when nothing depended on the judge's score. Training puts pressure on that relation, and the 200 notes cannot show whether it held.

**Manheim and Garrabrant.** The released version was chosen for its score, so part of its lead is the judge's error (regressional). Its notes are longer than any of the 200 on which the judge was checked (extremal). If the judge prefers complete-looking notes, training can raise the score by adding findings that no one mentioned in the visit, which makes the notes worse (causal).

**Skalse et al.** One version usually writes short, accurate notes, and another often adds an invented finding. If the judge scores the second higher on average and clinicians score the first higher, the judge's score is a hackable proxy for the clinicians'.

Clinicians could score both the old and the new system's notes on the same visits, with the recordings and without knowing which system wrote each note. Their scores would show whether quality rose with the judge's.

</details>

<details class="worked-example">
<summary>Agent evaluation: a support agent and its resolved tickets</summary>

A company runs an agent that answers customer support tickets. The developers try sixty configurations on fifty tickets each and keep the one with the highest share marked as resolved, 70%. A month later the share is 62%, and customers write in again about the same problem more often than they did before the agent was chosen this way.

**Goodhart and Campbell.** The share of resolved tickets tracked good service when people closed tickets after helping. It is now the number the agent is chosen by.

**Manheim and Garrabrant.** The winner of sixty was probably partly lucky in its fifty tickets, so its share was expected to fall on new ones (regressional). Closing a ticket sets the measure directly, whether or not the customer was helped (causal). If the agent can close its own tickets and is tuned on the share, tuning favors configurations that close early, though no one designed the agent to do so.

**Skalse et al.** Closing every ticket at once gives the highest possible share and helps no one. As long as that policy is available to the agent, the share can rise while service gets worse.

How often customers write in again was not used to choose the agent. Its rise is evidence that the share no longer tracks good service.

</details>

<details class="worked-example">
<summary>AI safety: a monitor that becomes a training signal</summary>

A model writes out its reasoning before it acts. A monitor reads the reasoning and flags plans to cheat on the task. In testing, the flags matched the cases in which the model did cheat. The developers then train the model to avoid flags, and the flags nearly disappear.

**Goodhart and Campbell.** Flags tracked cheating while the model's training did not depend on them. Once they are a training signal, a low rate of flags no longer means what it meant in testing.

**Manheim and Garrabrant.** Training acts on the flag, and cheating is only one of its causes. The model can lower the flag rate by cheating less or by leaving the plan out of its written reasoning. The second route breaks the link between the flag and the behavior (causal).

**Skalse et al.** Compare a model that cheats rarely and says so with one that cheats often and does not. The second gets fewer flags and behaves worse, so the flag rate is a hackable proxy for not cheating.

Checking the finished work for cheating, by a method the training never used, would show which route the model took.

</details>

<details class="worked-example">
<summary>Science: an agent designing molecules against a predicted score</summary>

An agent searches millions of candidate molecules for ones that bind a protein target, using a fast computational score that predicts binding. It reports the hundred highest-scoring molecules as its best candidates.

**Regressional Goodhart.** The score has error. The top hundred were selected partly for that error, so their true binding is expected to be lower than their scores, and the gap is largest at the very top.

**Extremal Goodhart.** The search reaches molecules unlike any on which the score was checked against laboratory measurements, where its relation to real binding is unknown.

**Causal Goodhart.** If the score rewards a feature that is not binding, such as molecular size, a strong optimizer will find large molecules, and the score rises while binding does not. The search has no goals of its own, so the failure is not the adversarial kind.

</details>

<details class="worked-example" id="defeat-device">
<summary>Humorous history of science: the cars that knew they were being tested</summary>

The 2016 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2016) in Chemistry (a parody of the Nobel Prize, usually given for real research that makes people laugh and then think) went to Volkswagen, for solving the problem of car pollution "by automatically, electromechanically producing fewer emissions whenever the cars are being tested." The story behind this one is serious. The company sold diesel cars with software that detected an emissions test and turned the pollution controls fully on. On the road the controls did less, and the cars emitted up to 40 times the legal limit of one pollutant. The [U.S. Environmental Protection Agency](https://www.epa.gov/vw/learn-about-volkswagen-violations) brought a case over about 590,000 vehicles.

**Goodhart and Campbell.** The test result was a good sign of how much a car pollutes as long as the car behaved the same way in the test and on the road. Once passing the test was the goal, that relation was what the software broke.

**Manheim and Garrabrant.** This is the case in which someone with other goals works against the measure. The regulator did not merely choose a noisy test. The company knew how the test was run and designed the car around it.

**Skalse et al.** The test and the goal agree about every car that cannot tell when it is being tested. Adding cars that can tell is enough to make the two disagree.

A language model can also behave differently when a task looks like an evaluation, without anyone having designed it to. The cars were caught when [researchers measured them on the road](https://www.npr.org/2015/09/24/443053672/how-a-little-lab-in-west-virginia-caught-volkswagens-big-cheat). For a model, the matching check compares its behavior in tests with its behavior in ordinary use, where nothing marks the task as a test.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| A single score drifts from its goal | Using a slate of metrics and qualitative accounts rather than one number, as recommended by [Thomas and Uminsky](https://arxiv.org/abs/2002.08512) | Which metrics the optimizer is allowed to see |
| The optimizer can move the proxy without the goal | Formal conditions for when a proxy reward cannot be hacked, as in [Skalse et al.](https://arxiv.org/abs/2209.13085) | How to find such a proxy for a real task |
| The score is checked again as the pressure on it rises | Measuring a proxy reward against a stronger reference while a model is optimized on the proxy, as in [Gao et al.](https://arxiv.org/abs/2210.10760) | Tasks with no stronger reference |
| Selection on a score uses up the holdout as an independent check | Controlled reuse of a holdout set, as in [reusable-holdout methods](https://arxiv.org/abs/1506.02629) | What the score measures in the first place |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Top candidates selected on a score, not remeasured | Selection on the proxy only | "These candidates scored highest on S; their values on G were not measured." |
| Top candidates remeasured on an independent assay | The size of the regressional gap | "On remeasurement, the top N averaged G1 against a predicted G2." |
| Candidates outside the region where S was validated | Extremal risk not assessed | "Most candidates lie outside the range in which S was checked against G." |
| Score rose while an independent measure of the goal did not | A Goodhart effect | "S rose from A to B; the independent measure G did not change." |

## Limitations

Goodhart and Campbell wrote about economic and social indicators in institutions, where the people measured respond to the measurement. An optimizer with no goals of its own does not respond in that sense, and only some of Manheim and Garrabrant's mechanisms apply to it. Sutton's examples are games and perception tasks with fixed objectives.

## Open question

**Can every goal be given a score that is safe to optimize?** Sutton's examples are tasks where success was well defined. Whether scientific discovery, or good behavior, has an objective of that kind is not known.

*In AI safety:* a developer who finds a good measure of bad behavior can train against it or keep it as a check. Is there a measure that can serve as both?

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Manheim and Garrabrant, "Categorizing Variants of Goodhart's Law"](https://arxiv.org/abs/1803.04585) | 2018 | AI safety | **Goodhart effects**: regressional, extremal, causal and adversarial failures of a proxy under optimization |
| [Thomas and Uminsky, "Reliance on Metrics is a Fundamental Challenge for AI"](https://arxiv.org/abs/2002.08512) | 2020 | Machine learning | **Metrics as proxies**: case studies of optimized metrics diverging from goals |
| [Skalse et al., "Defining and Characterizing Reward Hacking"](https://arxiv.org/abs/2209.13085) | 2022 | Machine learning | **Reward hacking**: when a proxy reward can be raised while the true reward falls |
| [Gao, Schulman and Hilton, "Scaling Laws for Reward Model Overoptimization"](https://arxiv.org/abs/2210.10760) | 2022 | Machine learning | **Overoptimization**: the reference score falls behind, and can fall outright, as the proxy is optimized |
| [Sutton, "The Bitter Lesson"](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) | 2019 | Artificial intelligence | **Scale over built-in knowledge**: search and learning outperform hand-built domain knowledge in the long run |
| [Dwork et al., "Generalization in adaptive data analysis and holdout reuse"](https://arxiv.org/abs/1506.02629) | 2015 | Machine learning | **Reusable holdout**: repeated adaptive use of a holdout set erodes its validity unless access is controlled |
| Campbell, "Assessing the impact of planned social change," *Evaluation and Program Planning* (DOI [10.1016/0149-7189(79)90048-X](https://linkinghub.elsevier.com/retrieve/pii/014971897990048X)) | 1979 | Social science methodology | Original statement of Campbell's law |
| [Goodhart, "Problems of Monetary Management: The U.K. Experience," Reserve Bank of Australia](https://openlibrary.org/isbn/9780333360606) | 1975 | Economics | Original statement of Goodhart's law. DOI [10.1007/978-1-349-17295-5_4](https://openlibrary.org/isbn/9780333360606) (1984 reprint in *Monetary Theory and Practice*) |
| [U.S. Environmental Protection Agency, "Learn About Volkswagen Violations"](https://www.epa.gov/vw/learn-about-volkswagen-violations) | 2015 | Regulation | **Behaving differently in a test**: software that detected an emissions test |
