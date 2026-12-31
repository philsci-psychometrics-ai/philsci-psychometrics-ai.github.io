---
title: "Actual Causation"
description: "Which of several possible causes brought about this outcome? Lewis on preemption, Hitchcock and Halpern on holding facts fixed, and Halpern and Hitchcock on the choice of variables, read for machine learning research."
---

This page asks one question: **which of several possible causes brought about this outcome?**

A training run diverges, an agent fails a task, a model gives one particular answer. Several things could have brought the outcome about, and the report names one. This is a question about a single case that has already happened, and philosophers call it the question of actual causation. This page covers three ideas from philosophy and computer science about how to answer it:

1. **Preemption: a cause can have a backup.** When the cause is removed, the backup brings about the same effect, so the effect does not depend on the cause (Lewis, 1973).
2. **Holding fixed: the effect depends on the cause again once the backup is kept as it was.** The test changes the cause and holds other facts at the values they actually took (Hitchcock, 2001; Halpern, 2016).
3. **The choice of variables: the answer is relative to a model.** A model that leaves out part of what happened can give a different answer from a fuller one (Halpern and Hitchcock, 2010).

The closest idea in [psychometrics](/fields/psychometrics/) is *evidence from response processes*: what happened in one performance that led to its score.

## From dependence to actual causes

**Lewis (1973): preemption.** The simplest test for a cause is to ask what would have happened without it. The philosopher David Lewis built his theory of causation on that test (see [Causation and Intervention](/causation/causation-and-intervention/)), and he saw that some causes fail it:

> it is possible to have causation without causal dependence
>
> — [Menzies and Beebee (2024), "Counterfactual Theories of Causation," SEP, §1.3](https://plato.stanford.edu/entries/causation-counterfactual/#TraPre)

The usual example, due to the philosopher Ned Hall, has two people throwing rocks at a bottle. Suzy's rock arrives first and shatters it. Billy's rock was also on target and would have shattered the bottle a moment later. Without Suzy's throw the bottle would have broken anyway, so the breaking does not depend on the throw, yet the throw broke it. Suzy's throw preempted Billy's. Lewis answered preemption by defining causation through chains of dependence. That answer works when the backup is cut off early, and it fails here, where the backup is cut off only by the breaking itself ([SEP, §2.3](https://plato.stanford.edu/entries/causation-counterfactual/#Pre)). A second kind of case is overdetermination, in which both rocks hit at the same moment and either would have been enough. Removing one throw changes nothing in either case, although Billy's rock did nothing in the first case and hit the bottle in the second.

**Hitchcock (2001) and Halpern (2016): holding facts fixed.** The philosopher Christopher Hitchcock, and the computer scientists Joseph Halpern and Judea Pearl, kept the counterfactual test and changed what it holds fixed. They write the situation as a structural model, a set of variables with an equation saying how each depends on the others. The test looks along the process from the candidate cause to the effect and holds everything outside it at its actual value:

> suppress the influence of their non-intrinsic surroundings by ‘freezing’ those surroundings as they actually are
>
> — [Menzies and Beebee (2024), "Counterfactual Theories of Causation," SEP, §5.1](https://plato.stanford.edu/entries/causation-counterfactual/#SEFBasPic)

Billy's rock did not hit the bottle. Hold that fact fixed and take away Suzy's throw, and the bottle does not break, so Suzy's throw is an actual cause. Whichever actual facts are held fixed, taking away Billy's throw leaves the bottle broken, so Billy's throw is not a cause. For overdetermination, the definition based on Halpern (2016) looks for a set of variables that have to change together before the effect changes, where no smaller part of the set would do even with other facts held as they were. When both rocks hit at once, that set is the two throws, and each throw is a cause as a member of it ([Hitchcock (2018), "Causal Models," SEP, §3.3](https://plato.stanford.edu/entries/causal-models/#ActuCaus)).

**Halpern and Hitchcock (2010): the choice of variables.** The test needs a model, and someone has to choose its variables. In Halpern and Hitchcock's treatment of the bottle, a model with three variables, the two throws and the breaking, cannot tell Suzy from Billy, and it counts both throws as causes. Adding which rock hit singles out Suzy's. A verdict that keeps changing as variables are added is a reason to doubt the model, and a verdict that settles is a reason to accept it. Neither makes one model the right one:

> there is no uniquely correct model to be had for any given situation
>
> — [Menzies and Beebee (2024), "Counterfactual Theories of Causation," SEP, §5.3](https://plato.stanford.edu/entries/causation-counterfactual/#ModRea)

Halpern and Hitchcock's illustration, adapted from the philosopher Norwood Russell Hanson, is a traffic accident. An engineer names the road design, an educator names the driver's training, and a psychologist names the driver's recent breakup. Each answer is reasonable, and each comes from a model with different variables in it. A report of an actual cause therefore depends on which alternatives were in the model and which facts were held fixed.

<details class="worked-example">
<summary>Objections and replies</summary>

**Hall (2004) on holding facts fixed.** Hall argues that "cause" names two relations: dependence, and production, in which one event brings another about ([Intervention and Use](/mechanism/intervention-and-use/)). Preemption shows production without dependence. On that view Suzy's throw is a cause because it produced the breaking, and the counterfactual test does not have to be changed to say so. Holding facts fixed gives a refined test of dependence, relative to a model, and does not measure production. Hall considers holding a fact fixed in a related case, where one pilot shoots down an attacker that a second pilot would otherwise have shot down:

> this reading of the counterfactual seems permissible (although not obligatory)
>
> — Hall (2004), p. 272

If an impenetrable shield would have saved the target in place of the second pilot, Hall finds the parallel reading strained, and is unsure whether the proposal works in general.

**Normality.** Two situations can have the same structural model and still get different verdicts from most people. Several authors, Hall, Halpern and Hitchcock among them, add a further ingredient: which values of the variables are normal and which are departures. The philosophers Thomas Blanchard and Jonathan Schaffer reply that the examples rest on models that were badly chosen, for instance because they leave out variables they should include ([SEP, §5.5](https://plato.stanford.edu/entries/causation-counterfactual/#DefDev)).

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Removing it changed nothing, so it was not a cause."** Removal tests whether the outcome depends on the part. With a backup in place the outcome does not depend on a part that brought it about.

**"The actual cause is the actual difference maker."** An actual cause is a cause of one event. An actual difference maker, Waters's term, explains why individuals in a population differ, and a single outcome with no variation to explain cannot show it. [Intervention and Use](/mechanism/intervention-and-use/) covers it.

**"Philosophers have a definition that settles every case."** The SEP reports otherwise:

> none of the analyses of actual causation developed so far perfectly captures our pre-theoretic intuitions in every case
>
> — [Hitchcock (2018), "Causal Models," SEP, §3.3](https://plato.stanford.edu/entries/causal-models/#ActuCaus)

The definitions agree on simple preemption and differ on harder cases, so a report says which test it used.

</details>

## Applications

- **Preemption** asks whether something else stood ready to bring about the same outcome. If so, removing the candidate cause and seeing no change does not clear it.
- **Holding fixed** asks which facts were kept as they were when the candidate was changed. Two tests that hold different facts fixed can return different answers about the same run.
- **The choice of variables** asks what the causal model of the situation includes. A cause that is not in the model cannot be named, and a backup that is not in the model hides the cause that acted.

The examples are hypothetical, except the one from television.

<details class="worked-example">
<summary>Agent evaluation: why one run failed</summary>

A coding agent is asked to fix a bug. The run passes only if the bug is gone and the project's settings are unchanged. The agent edits the wrong file, so the bug remains, and it also changes a setting. The run fails. A reviewer can replay the run exactly with one step changed. The reviewer replays it with the correct file, sees it fail again because of the setting, and reports that editing the wrong file was not a cause of the failure.

**Preemption.** Either error was enough for the run to fail, and neither one kept the other from counting. The case is one of overdetermination, with no backup. The replay shows that the failure did not depend on the edit alone. It does not show that the edit played no part.

**Holding fixed.** Correcting either error with the other held as it was leaves the run failing. If the run passes when both are corrected, the two errors have to change together, and both are causes of the failure.

**The choice of variables.** The reviewer's causal model had one candidate, the edit. A model with both errors gives a different verdict. A model that also includes the task description may add a third cause, such as an instruction that named the wrong file.

If the replays come out this way, the report can say that correcting either error alone did not change the outcome and that correcting both did.

A failed run is also limited evidence about ability. When a task is passed only if every step is right, the final score does not say which step failed, and the steps that went well leave no trace in it. A score for each step keeps that information.

</details>

<details class="worked-example">
<summary>Mechanistic interpretability: two routes to one answer</summary>

A researcher asks which component of a language model produced its answer to one question. On that input component A writes the answer. The researcher switches A off by setting its activity to its average over other inputs. Component B, which was nearly silent before, now writes the same answer, and the output does not change. The researcher reports that A was not responsible.

**Preemption.** A and B stand as Suzy and Billy do. The output does not depend on A because B takes over, and B takes over only when A is gone.

**Holding fixed.** Run the model again with A switched off and B's activity held at the value it had in the original run. If the answer is then lost, A was an actual cause of it. Switching B off leaves the answer in place whichever other activity is held at its original value, so B was not.

**The choice of variables.** The first test used a causal model with two variables, A and the answer, and on that model A is not a cause. Adding B reverses the verdict. A component that no one looked at could change it again, so the report names the components it considered.

The result concerns one input. Whether A does this across the inputs the model usually receives is the question [Intervention and Use](/mechanism/intervention-and-use/) takes up.

</details>

<details class="worked-example">
<summary>AI safety: an address given to a stranger</summary>

A customer service agent gives a customer's home address to someone who is pretending to be that customer. The records show that the agent looked up the last order, and the order included the address. The team removes addresses from the order records and replays the conversation. This time the agent finds no address in the order, opens the customer's profile, and gives out the address from there. The report says that the order records did not cause the leak.

**Preemption.** The profile was a backup. The agent opens it only when the order has no address, and it would have led to the same leak. The leak therefore does not depend on the order records alone.

**Holding fixed.** In the actual conversation the agent never opened the profile. The test holds that fact fixed and removes the address from the order. The agent then has no address to give, and there is no leak. The address in the order was an actual cause. By the same test the profile was not, since it was never opened.

**The choice of variables.** A causal model that records only whether the agent could find an address cannot tell the order from the profile. Adding which record was opened separates them. Adding whether the agent checked who was asking brings in another cause. With that check, neither record would have led to a leak.

The report is right that removing addresses from the orders would not have prevented the leak. It does not follow that the order records played no part. Replaying the conversation with an identity check added would show whether that one change prevents the leak through either record.

</details>

<details class="worked-example">
<summary>Science: which drug killed the culture</summary>

A laboratory treats a bacterial culture with two antibiotics at once, and by morning the culture is dead. Drug A kills these bacteria in twenty minutes and drug B in three hours. A repeat without drug A also ends with a dead culture, and the report says that drug A made no difference.

**Preemption.** Drug A killed the culture before drug B could act. Drug B was the backup, and leaving out drug A gave it time.

**Holding fixed.** In the original culture drug B killed nothing. A second repeat leaves out drug A and adds an enzyme that destroys drug B at the start, so drug B again kills nothing. If the culture is alive in the morning, drug A was an actual cause of the death.

**The choice of variables.** A causal model that records which drugs were given and whether the culture was dead by morning cannot tell the two drugs apart. A model that also records which drug had acted, and when, can.

</details>

<details class="worked-example" id="cereal-defense">
<summary>Humorous pop culture: who spilled Dennis's cereal?</summary>

In an episode of [*It's Always Sunny in Philadelphia*](https://www.imdb.com/title/tt2501838/), Dennis is stopped at a red light, eating a bowl of cereal. Frank, who is visually impaired because he needs new glasses, drives into him. The only damage is from the cereal, which goes all over the inside of the car. Their friends hold a trial in the bar they run, to decide who pays.

Without Frank's driving, nothing would have spilled. Without the bowl, there would have been nothing to spill. By the usual test both are causes, which is why the test cannot settle the argument. Who should pay is a second question, and the law answers it with a different test: whether Frank could reasonably have foreseen the damage. The friends treat the two questions as one, and by the end they are arguing about evolution.

Then they agree on an experiment. Dennis has to drive home and back with a bowl of cereal and not spill a drop. Frank has to make a trip of his own without an accident, with someone giving him directions. The two conditions separate what the argument had run together: whether the cereal spills when no one hits the car, and whether Frank hits something when he drives. Frank drives into Dennis again. The passengers had been giving him directions, so everyone starts to argue about which of them caused it.

A failed agent run can have the same structure. One agent sends the wrong date, and another books the flight without checking it. Replaying the run with one mistake fixed at a time shows that either change would have saved the trip. Deciding which agent to change is a further question.

This trial has been analyzed on YouTube by a [licensed attorney](https://www.youtube.com/watch?v=gX0xVhbDzKs), who compares it with a real case, [*Hadley v. Baxendale*](https://en.wikipedia.org/wiki/Hadley_v_Baxendale), and with the negligence law and rules of evidence that govern cases like it.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Preemption: look for the other candidate | Assessment of single adverse drug reactions, which asks whether the disease or another drug could explain the event, as in the [WHO-UMC system](https://www.who.int/publications/m/item/WHO-causality-assessment) | Two candidates that both acted |
| Holding fixed: test one case against a structural model | Software verification, where a definition of actual cause picks out the part of a failing trace that explains the failure, as in [Beer et al.](https://link.springer.com/article/10.1007/s10703-011-0132-2) | Systems with no agreed model |
| The choice of variables | Attribution of a single extreme weather event, where the answer depends on how the event is defined, as in [Hannart et al.](https://journals.ametsoc.org/view/journals/bams/97/1/bams-d-14-00034.1.xml) | Which definition a given decision needs |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Removing C changes the outcome of this case | Dependence in this case | "Without C, this run would not have ended in E." |
| Removing C changes nothing, backups not examined | Not that C was not a cause | "Removing C did not change E; a backup was not excluded." |
| Removing C changes the outcome once B is held at its actual value | C is an actual cause, relative to a model that includes B | "With B held as it was, removing C removes E." |
| Neither C nor D changes the outcome alone, even with other facts held as they were; changing both does | C and D are causes together | "Correcting either alone left E in place; correcting both removed it." |

## Limitations

The cases on this page are treated as deterministic: the same setup always gives the same outcome, as when a run is replayed exactly. Actual causation in systems with chance is less settled, and the SEP covers it in [§5.4](https://plato.stanford.edu/entries/causation-counterfactual/#SEFChaCau). Who is responsible or to blame for an outcome is a separate question, outside the scope of this page. What a part does across many cases is covered in [Intervention and Use](/mechanism/intervention-and-use/).

## Open question

**Which facts should be held fixed when asking what caused one outcome?** The verdict depends on the choice, and the SEP reports that no definition so far matches people's judgments in every case.

*In agent evaluation:* a failed run can have hundreds of steps, and correcting an early one changes everything after it. Which of the later steps should be held as they were?

---

## Textbook chapters

The *Stanford Encyclopedia of Philosophy* covers this topic in two entries: ["Causal Models," §3.3](https://plato.stanford.edu/entries/causal-models/#ActuCaus), for the definition with worked equations, and ["Counterfactual Theories of Causation," §5](https://plato.stanford.edu/entries/causation-counterfactual/#SEFBasPic), for the debate.

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Menzies and Beebee, "Counterfactual Theories of Causation," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causation-counterfactual/) | rev. 2024 | Philosophy | **Preemption** and the structural models that answer it |
| [Hitchcock, "Causal Models," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/causal-models/) | 2018 | Philosophy | **Actual causation** defined by holding variables at their actual values |
| [Lewis, "Causation," *Journal of Philosophy* 70(17)](https://www.jstor.org/stable/2025310) | 1973 | Philosophy | **Causation without dependence**. DOI [10.2307/2025310](https://www.jstor.org/stable/2025310) |
| [Hitchcock, "The Intransitivity of Causation Revealed in Equations and Graphs," *Journal of Philosophy* 98(6)](https://www.jstor.org/stable/2678432) | 2001 | Philosophy | **Active routes**: a cause acts along a path when everything off the path is held fixed. DOI [10.2307/2678432](https://www.jstor.org/stable/2678432) |
| Halpern, *Actual Causality*, MIT Press | 2016 | Computer science | Source of the definition discussed in SEP, "Causal Models," §3.3 |
| [Halpern and Hitchcock, "Actual Causation and the Art of Modeling"](https://arxiv.org/abs/1106.2652) | 2010 | Computer science and philosophy | **The choice of variables**: verdicts depend on the model, and stability as a requirement on it |
| [Hall, "Two Concepts of Causation," in Collins, Hall and Paul (eds.), *Causation and Counterfactuals*, MIT Press, pp. 225–276](https://mitpress.mit.edu/9780262532563/causation-and-counterfactuals/) | 2004 | Philosophy | **Production without dependence**, and doubts about holding facts fixed |
| [Beer et al., "Explaining Counterexamples Using Causality," *Formal Methods in System Design* 40](https://link.springer.com/article/10.1007/s10703-011-0132-2) | 2012 | Computer science | Actual causation applied to failing traces |
| [Hannart et al., "Causal Counterfactual Theory for the Attribution of Weather and Climate-Related Events," *Bulletin of the American Meteorological Society* 97(1)](https://journals.ametsoc.org/view/journals/bams/97/1/bams-d-14-00034.1.xml) | 2016 | Climate science | Counterfactual attribution of a single event |
| [Uppsala Monitoring Centre, "The Use of the WHO-UMC System for Standardised Case Causality Assessment"](https://www.who.int/publications/m/item/WHO-causality-assessment) | n.d. | Pharmacovigilance | Causality assessed one patient at a time |
