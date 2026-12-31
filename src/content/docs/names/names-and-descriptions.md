---
title: "Names and Descriptions"
description: "When do two results that share a name support each other? Frege on two descriptions of one thing, Russell on what 'the' claims, and what a denial denies, for AI research that names behaviors, causes and circuits."
---

This page asks one question: **when do two results that share a name support each other?**

Research on AI is full of names: the circuit for addition, the deception feature, the reason the agent failed. Once a result has a name, other results are added to it. A second study that uses the name looks like more evidence for the first, and a review counts both. That is right only if the two studies found one thing. This page covers three ideas from the philosophy of language about what a name takes for granted:

1. **Sense and reference: two descriptions can pick out one thing, and finding that out is a discovery.** The morning star and the evening star are both the planet Venus, and it took astronomy to show it (Frege, 1892).
2. **Uniqueness: "the" claims that there is exactly one.** "We found a cause" needs one cause; "we found the cause" also says that there is no other (Russell, 1905).
3. **Denial: "it did not happen" can be true because there is no such thing.** "The King of France is not bald" is true in one sense because France has no king (Russell, 1905).

**Takeaway.** Two studies that use one name may have found two different things. Before counting them as evidence for one result, check that they found the same thing, and that nobody is relying on there being only one.

In [psychometrics](/fields/psychometrics/), this is a question of *convergent and discriminant validity*: whether two measures that share a name measure one thing.

Whether a name covers one kind of thing or several is the question of [Fuzzy Categories and Splitting](/categories/fuzzy-categories-and-splitting/). How to choose the parts that get named is the question of [Individuation](/mechanism/individuation/). What changes when the rule for counting two cases as the same changes is the question of [Identity Criteria](/identity/identity-criteria/).

## From sense to denial

**Frege (1892): sense and reference.** The mathematician and philosopher Gottlob Frege asked how a statement that two things are the same can be news. "The morning star is the morning star" tells nobody anything. "The morning star is the evening star" took astronomy to find out: both are the planet Venus. Frege's answer was to separate the thing a name stands for, its reference, from the way the name presents that thing, its sense. The two names have one reference and different senses. He compared the difference to looking at the Moon through a telescope. The Moon is the reference, and the image in the telescope is the sense:

> The optical image in the telescope is indeed one-sided and dependent upon the standpoint of observation; but it is still objective, inasmuch as it can be used by several observers.
>
> — [Frege (1892), "On Sense and Reference," trans. Black](https://en.wikisource.org/wiki/On_Sense_and_Reference)

Two studies can be compared to two telescopes. Each gives a real but one-sided view, and describes what it finds in its own way: "the part the model needs," "the part the answer can be read from." Whether both are pointed at the same thing is a further question, and it needs its own evidence. If they are, the two results are two pieces of evidence about one thing. If they are not, there is one piece of evidence about each.

Educational psychology has names for the two mistakes that can follow. The jingle fallacy treats two things as one because they share a name, and the jangle fallacy treats one thing as two because it has two names ([Kelley, 1927, pp. 62–65](https://catalog.hathitrust.org/Record/001280879)). Two studies of "the addition circuit" risk the first. One test is to use both methods on both groups of components, and see whether the results follow the group or the method.

**Russell (1905): uniqueness.** The philosopher Bertrand Russell asked what the word "the" adds to a sentence. His example is "the father of Charles II was executed." On his analysis it says three things: someone was the father of Charles II, nobody else was, and that person was executed.

> Now *the*, when it is strictly used, involves uniqueness
>
> — [Russell (1905), "On Denoting," *Mind*](https://en.wikisource.org/wiki/On_Denoting)

"We found *a* cause" claims that there is at least one. "We found *the* cause" adds that there is no other. The evidence for the first is the finding itself. The evidence for the second is a search that would have found another cause if there were one. The difference matters when somebody acts on it. Repairing a cause of a failure is worth doing. Expecting no further failures requires that they cannot come about without it.

**Russell (1905): denial.** Russell had a puzzle about the sentence "The present King of France is bald." France has no king, so he is not on the list of bald things. He is not on the list of things that are not bald either.

> Hegelians, who love a synthesis, will probably conclude that he wears a wig.
>
> — [Russell (1905)](https://en.wikisource.org/wiki/On_Denoting)

Russell's answer was that "The King of France is not bald" can be read in two ways. It can mean that there is a King of France, and he has hair, which is false. It can also mean that it is not the case that there is a bald King of France, which is true, and does not need a king at all. A negative result can be read in the same two ways. "The deception feature did not fire" can mean that a model has one feature for deception, and it was silent. It is also true if nothing fits the name, because the model has no such feature or because it has several. Only the first reading is reassuring.

Together, the three ideas say what to check before one result is used to support another: whether the two descriptions have been shown to pick out one thing, whether anyone looked for a second, and whether a negative result shows that the thing was absent or only that nothing fitting the name was found.

<details class="worked-example">
<summary>Objections and replies</summary>

**"It is just what you name it."** The question can be asked with the name taken away. Call the part one study found A and the part the other found B, and ask whether A is B. The answer is a fact about the model, and no choice of names changes it. It also changes what the evidence is about. Two studies of one part can confirm or contradict each other. Two studies of two parts may both support a larger account of how the model works, but neither has been confirmed by the other.

**"Then the distinction is pedantic."** Sometimes it is. If nobody adds the two results together, and nobody acts on one because of the other, little depends on whether they are about one thing.

**"Nobody means 'the only one' when they say 'the.'"** Often that is right. The philosopher Keith Donnellan observed that a description can be used simply to point: "the addition circuit" can mean "the one described in that paper" ([SEP, "Descriptions," §5.2](https://plato.stanford.edu/entries/descriptions/#DonDisArgMis)). That use claims nothing about other circuits. The difficulty comes when a later sentence depends on there being no others, as "the addition circuit was not active, so the model was not adding" does.

**Frege on names that refer to nothing.** Frege and Russell disagreed about them. On Frege's account, someone who says that the King of France is bald takes for granted that there is such a king, and so does someone who says that he is not:

> If anything is asserted there is always an obvious presupposition that the simple or compound proper names used have reference.
>
> — [Frege (1892)](https://en.wikisource.org/wiki/On_Sense_and_Reference)

If the presupposition fails, the sentence is neither true nor false. For Russell the existence of a king is part of what the sentence says, so without one "The King of France is bald" is simply false. The philosopher P. F. Strawson later argued for a view close to Frege's, and philosophers still disagree ([SEP, "Descriptions," §5.1](https://plato.stanford.edu/entries/descriptions/#ChaRusTruCon)). On either account, "the deception feature did not fire" is not evidence that there is such a feature.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"Frege's distinction is about one word with two meanings."** Two situations are easy to confuse. In Frege's, two descriptions pick out one thing, as with the morning star and the evening star. In the other, one label covers two things, as when a single unit responds both to text about surgery and to text about the sea. The first asks whether two findings are about one part. The second asks whether one part does two jobs.

**"It has a name, so there is something it names."** Frege warned against names that only appear to refer to something, and gave "the will of the people" as an example. A label in a paper can be used for years before anyone tests whether one thing fits it.

**"The test found nothing, so there is nothing there."** The result is a fact about one test on one set of cases. It becomes evidence of absence once the test has been shown to detect the thing, in cases of that kind, when the thing is known to be there.

</details>

## Applications

- **Frege** asks whether two results that share a name have been shown to be about the same thing.
- **Russell on "the"** asks whether anyone looked for a second, when a conclusion depends on there being only one.
- **Russell on denial** asks whether a negative result means that the thing was absent, or that nothing fits its name.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: "the addition circuit"</summary>

A language model can add two-digit numbers. One team switches off groups of attention heads, small units inside the model. Without one group of five heads, accuracy falls from 92% to 35%, and the team calls the group "the addition circuit." A second team trains a probe, a small classifier that reads information from the model's activity. From a group of five heads, the probe reads the correct sum 90% of the time, and this team calls its group "the addition circuit" too. A third team uses the same probe on word problems, cannot read the sum, and reports that "the addition circuit was not active." A review says that the addition circuit has been confirmed by two methods and is not used for word problems.

**Frege.** "The heads the model needs" and "the heads the sum can be read from" are two descriptions. If they pick out one group, both results are about one circuit. If they do not, one group has been shown to be needed and the other to contain the sum, and neither has been confirmed twice. Comparing the two lists of heads comes first. If the lists differ, the first group can be switched off to see whether the sum can still be read from the second.

**Russell on "the."** Without the five heads the model is still right 35% of the time, far more often than guessing would be. Something outside the group can do at least part of the work. It could be a second circuit, or a part of the same circuit that the team missed.

**Russell on denial.** The third team's sentence is true if there is one addition circuit and it was silent. It is also true if nothing fits the name, because the model has several such circuits or none. A further possibility concerns the instrument, and is not Russell's: a circuit was active, and the probe did not detect it.

The review can say that one study found heads the model needs for addition, that another found heads from which the sum can be read, and that no one tested whether they are the same heads.

</details>

<details class="worked-example">
<summary>Mechanistic interpretability: "the honesty vector"</summary>

A team averages a model's activity on honest answers, subtracts the average on dishonest answers, and calls the difference "the honesty vector." Adding it to the model's activity makes answers more honest on the team's test. On medical questions it changes nothing, and the team reports that "the honesty vector has no effect there."

**Frege.** "The difference between these honest and dishonest answers" is one description. "What makes the model honest" is another. The honest answers may also have been shorter, or more hesitant, and the vector could stand for any of these.

**Russell on "the."** A different set of questions, or a different layer of the model, would give another vector. How alike the vectors are can be measured. Calling it "the honesty vector" suggests that one direction captures honesty across contexts. The method always returns one direction, so getting one does not support the suggestion.

**Russell on denial.** If "the honesty vector" only points to the vector this team made, the report is a plain statement about that vector, and nothing is wrong with it. The difficulty comes when the report is used to conclude something about honesty on medical questions. The model may have no single direction for honesty across topics, and then the result says little about how honest its medical answers are, or whether another method could change them.

"A direction that raises honesty scores on test T" claims less, and each part of it was tested.

</details>

<details class="worked-example">
<summary>AI safety: "the backdoor was removed"</summary>

A model is suspected of having a backdoor, a hidden behavior that a secret phrase sets off. One team finds a phrase after which the model writes insecure code. A second team finds a pattern of internal activity that appears when the model writes insecure code. Both reports say that they have found "the backdoor." The model is trained until the phrase no longer works, and the release note says that the backdoor was removed.

**Frege.** "What the phrase sets off" and "the pattern that appears with insecure code" are two descriptions. If the pattern follows the phrase, and suppressing the pattern stops the phrase from working, there is good reason to think that both teams found one thing. If the pattern also appears when the phrase is absent, something else may be setting it off, and the first team has not found it.

**Russell on "the."** Whoever hid one phrase could have hidden two. Training against the phrase that was found is evidence about that phrase. The release note depends on there being no other.

**Russell on denial.** A later test reports that "the backdoor did not activate." The sentence is true if there was one backdoor and it is gone. It is also true if there are several, and the test tried only the phrase that was already known.

The evidence supports a narrower note: "The phrase found in testing no longer sets off insecure code. A search for other phrases, by a method that found X of Y planted ones, did not detect any."

</details>

<details class="worked-example">
<summary>Agent evaluation: "the reason the agent failed"</summary>

An agent asked to book travel fails 40 of 100 tasks. One evaluator reads the transcripts and reports that the reason is poor planning. Another gives the agent a better search tool, sees 15 more tasks succeed, and reports that the reason is poor search.

**Frege.** "The tasks with poor planning" and "the tasks a better search repairs" are two descriptions, and they may pick out the same failed tasks, since an agent can plan badly when its search returns nothing useful. Checking whether the 15 repaired tasks are among those marked "poor planning" would show how far they overlap.

**Russell on "the."** "The reason" claims that there is one for all 40 failures. Even a single failure can have several causes ([Actual Causation](/causation/actual-causation/)).

**Russell on denial.** Suppose the evaluators later write that "the planning problem did not occur in the new version." Either the agent had one planning problem and it is gone, or there was never one problem that the phrase described.

</details>

<details class="worked-example">
<summary>Science: an agent asked for "the gene for height"</summary>

An agent is asked to find the gene for height. It searches a large genetic dataset and returns the gene with the strongest association.

**Frege.** "The gene with the strongest association" is one description. "The gene that, when changed, changes height the most" is another. The agent used the first to answer a question about the second.

**Russell on "the."** A very large number of genes influence height, most of them with a small effect, so the description does not identify a unique gene. The question asked for one, so the agent returned one.

**Russell on denial.** A second agent reports that "the gene for height was not found in this population." That could mean that the gene the first agent named shows no association here. It could also mean that no single gene accounts for height, which is true in the first population as well.

</details>

<details class="worked-example" id="herring">
<summary>Humorous history of science: a suspected enemy submarine later identified as herring flatulence</summary>

One of the winners of the 2004 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2004) in Biology (a parody of the Nobel Prize, given for real research that makes people laugh and then think) had helped to solve a military mystery. For more than a decade the Swedish navy recorded a sound under water near its bases and took it for Soviet submarines. In 1994 the prime minister wrote to the Russian president to complain. In 1996 the navy let the biologist Magnus Wahlberg hear the recordings. He had expected something like a propeller:

> It really sounded like someone frying bacon
>
> — Magnus Wahlberg, quoted in [*Russia Beyond*](https://www.rbth.com/science-and-tech/326583-stinky-mystery-russia-sweden)

He and a colleague bought a herring and listened to it under water. The sound was gas leaving the fish. The herring were farting.

**Frege.** "The source of this sound" and "the Soviet submarine" are two descriptions. The navy had recordings that fit the first. That the two picked out one thing was a further claim, and the recordings alone could not support it.

**Russell on uniqueness.** To speak of *the* submarine is to say that there was one. A real submarine had run aground in Sweden in 1981, which made the description easy to accept for the sounds that came later.

**Russell on denial.** The Soviet Union denied that its submarine was there. The denial was true, and it could be heard in two ways: that the submarine was somewhere else, or that there was no submarine. Only the second would have sent anyone to look for a fish.

A research team that names a pattern in a model "the deception feature" is in the navy's position. The pattern may be real and recorded many times, and the name may still describe something that is not there.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Two descriptions, one thing | Gene databases that list every name a gene has been given under one identifier | Names for cell types, brain areas and model components, which often have no shared identifier |
| Uniqueness | Searches for a second circuit. [Chen et al.](https://arxiv.org/abs/2605.12671) searched for circuits that differ, and report two for one language task, both with 100% accuracy, that share 4.1% of their connections. They share more of their components: 64.2% | Whether the two circuits compute the answer by the same steps |
| Denial | Chemical tests that report "not detected" with the smallest amount the test can detect | Tests whose detection limit was never measured |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| One method finds one part | A fact about that part, under that method | "Switching off these five heads lowers accuracy from X to Y." |
| Two methods each find a part, and the parts were not compared | One result about each part | "One study found a part that is needed. Another found a part the answer can be read from. Whether they are the same part was not tested." |
| Two methods find parts, and the parts are shown to be the same | Two kinds of evidence about one part | "The heads that are needed are also the heads from which the answer can be read." |
| A part is enough for the behavior, and no other was looked for | At least one such part | "We found *a* circuit for addition." |
| A search shown to detect known alternatives did not detect a second part | Support for uniqueness, within the reach of the search | "This is the only circuit found by search S, which found X of Y known alternatives." |
| Nothing is detected, by a method shown to detect the thing when it is there | Evidence of absence, on the inputs tested | "Probe P did not detect the answer on inputs D. Where the answer is known to be present, it detects it X% of the time." |

## Limitations

Frege and Russell wrote about language and logic. Applying their distinctions to experimental results, and treating the descriptions that two studies give as two senses, is this page's reading. The page covers names for things within one system. It does not cover whether a model's words or internal states have meaning. The rule for counting two cases as the same is covered in [Identity Criteria](/identity/identity-criteria/), names used in a new system in [Identity Across Systems](/identity/identity-across-systems/), and what switching off and decoding each show in [Intervention and Use](/mechanism/intervention-and-use/).

## Open question

**When two methods pick out what seems to be the same thing, what would show that it is?** For the morning star and the evening star, astronomers could show that one orbit accounts for both.

*In interpretability:* a group of heads and a direction in a layer's activity are different kinds of thing. Can they be two descriptions of one mechanism, or only two parts of it?

---

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Frege, "On Sense and Reference," trans. Max Black](https://en.wikisource.org/wiki/On_Sense_and_Reference) | 1892 | Philosophy of language | **Sense and reference**: the way a name presents a thing, and the thing |
| [Russell, "On Denoting," *Mind* 14](https://en.wikisource.org/wiki/On_Denoting) | 1905 | Philosophy of language | **Descriptions**: "the F is G" claims that there is exactly one F; a denial can be read in two ways |
| [Ludlow, "Descriptions," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/descriptions/) | rev. 2022 | Philosophy of language | Strawson's objection to Russell, and Donnellan's two uses of descriptions |
| [Chen et al., "All Circuits Lead to Rome: Rethinking Functional Anisotropy in Circuit and Sheaf Discovery for LLMs"](https://arxiv.org/abs/2605.12671) | 2026 | Machine learning | **Two circuits, one task**: equal accuracy with 4.1% of connections in common |
| ["The Stinky Mystery behind Russia–Sweden Tensions in the 1980s," *Russia Beyond*](https://www.rbth.com/science-and-tech/326583-stinky-mystery-russia-sweden) | 2017 | Journalism | **A description with nothing to fit it**: a submarine that was a shoal of fish |
