---
title: "Individuation"
description: "How do you choose the parts to study? Simon on nearly decomposable systems, the mechanists on parts relative to a phenomenon, and Marr's three levels, read for AI research that studies neurons, heads, features and agents."
---

This page asks one question: **how do you choose the parts to study?**

A neural network can be divided into neurons, layers, attention heads or learned features. A team of agents can be divided into agents, messages or steps. Each division gives a different list of parts, and a study usually takes one of them as given. Deciding what counts as one part is called individuation. This page covers three ideas from philosophy and cognitive science about how to do it:

1. **Near-decomposability: a part is a group whose members interact more with each other than with the rest.** Many complex systems are built from such groups, and they can be studied one group at a time (Simon, 1962).
2. **Parts are relative to a phenomenon.** What counts as a part of a mechanism depends on what the mechanism is being asked to explain, and the system limits which divisions work (Kauffman, 1971; Craver, Tabery and Illari, 2024).
3. **Levels of description: one system can be described by what it computes, how it computes it, and what carries it out.** A division into parts at one level need not match a division at another (Marr, 1982).

Whether a part, once chosen, belongs to a mechanism is the question of [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/). When two cases count as the same kind of thing is the question of [Identity Criteria](/identity/identity-criteria/).

## From wholes to parts

**Simon (1962): near-decomposability.** The social scientist Herbert Simon asked why complex systems can be understood at all. His example is a building divided into rooms, with each room divided into cubicles. The walls between rooms insulate well, and the partitions between cubicles do not. If the cubicles start at different temperatures, those within one room soon even out, while the rooms take days to do the same. Over a few hours, each room can be studied almost as if the others were not there. Over days the rooms do affect each other, but only through their overall temperatures; which cubicle was the warm one no longer matters. Both facts make the room a good unit. Simon called a system like this nearly decomposable:

> the interactions among the subsystems are weak, but not negligible
>
> — [Simon (1962), "The Architecture of Complexity," *Proceedings of the American Philosophical Society*, p. 474](https://homes.cs.washington.edu/~ztatlock/599z-17sp/papers/complexity-simon-62.pdf#page=9)

The room is a better unit than the cubicle for this question because of where the heat flows, whatever the building's plans say. Simon expected many natural systems to be nearly decomposable, and gave the reason in a story about two watchmakers. Hora and Tempus both make watches of about 1,000 parts, and both are often interrupted by the phone. Tempus builds each watch in one go, so an unfinished watch falls to pieces whenever he puts it down. Hora builds stable groups of about ten parts, then groups of those groups, and loses only a little work each time. Hora prospers and Tempus loses his shop. Systems that evolve are interrupted too, so those that survive are likely to be built as Hora builds. Simon also said what follows if a system is not:

> If there are important systems in the world that are complex without being hierarchic, they may to a considerable extent escape our observation and our understanding.
>
> — [Simon (1962), p. 477](https://homes.cs.washington.edu/~ztatlock/599z-17sp/papers/complexity-simon-62.pdf#page=12)

**Kauffman (1971) to Craver, Tabery and Illari (2024): parts relative to a phenomenon.** The biologist Stuart Kauffman observed that one organism can be divided in different ways for different explanations, and the mechanists built on the point. The body's blood vessels can be divided by place, into those of the arm, the leg and the head. They can also be divided by job, into vessels that bring blood to the tissues, vessels that exchange with the tissues and vessels that carry blood back. A surgeon explaining a loss of blood needs the first division, and a physiologist explaining how muscles get oxygen needs the second. The philosophers Carl Craver, James Tabery and Phyllis Illari call the division of a mechanism into parts

> an immensely complicated issue that blends perspectival and objective elements
>
> — [Craver, Tabery and Illari (2024), "Mechanisms in Science," SEP, §5.2](https://plato.stanford.edu/entries/science-mechanisms/#DiviMechPart)

The perspective is the researcher's: which phenomenon to explain, and which division makes the explanation simple or the intervention possible. The objective element is the causal structure. A researcher is free to divide a system across its strong interactions, and will then find it hard to state in a few general rules how the parts combine. A choice of parts can therefore be better or worse for a purpose, and the system has a say in which it is.

**Marr (1982): levels of description.** The vision scientist David Marr distinguished three ways to describe a device that processes information. The computational level says what the device computes and why that suits the task. The algorithmic level gives the representations and steps it uses. The level of implementation gives

> the details of how the algorithm and representation are realized physically
>
> — Marr (1982), quoted in [Rescorla (2024), "The Computational Theory of Mind," SEP, §6.2](https://plato.stanford.edu/entries/computational-mind/#FunEva)

A cash register and a person with a pencil can both add. They share a description at the first level and differ at the other two. Each level has its own units: the result to be computed, the steps, the physical pieces. Marr was separating kinds of explanation and did not offer a method for choosing parts. The distinction still matters for the choice, because one step may be carried out by many pieces, and one piece may take part in several steps, so a list of physical pieces is not yet a list of steps.

Together, the three ideas say what a choice of parts can be checked against: where the interactions are strong, what is being explained, and which level the claim is about. A choice can also be too easy to confirm. If the pieces may be grouped in any way, and matched to the steps in any way, some match can nearly always be found, so the grouping and the match have to be limited before the test.

<details class="worked-example">
<summary>Objections and replies</summary>

**"Then the parts are only in the eye of the researcher."** The phenomenon is the researcher's choice, and the mechanists grant that this makes parts partly a matter of perspective. They reply that the causal structure still limits the choice. When a division ignores where the interactions are strong,

> one is likely to have difficulty finding economical generalizations to express the composing relations
>
> — [Craver, Tabery and Illari (2024), SEP, §5.2](https://plato.stanford.edu/entries/science-mechanisms/#DiviMechPart)

**A system may be nearly decomposable in more than one way.** The same section allows this. Two divisions can then both be useful, for different purposes, and a finding stated in one does not refute a finding stated in the other.

**Wimsatt (1976) on the strength of interaction.** The philosopher of biology William Wimsatt looked for units where the regularities are. He described levels of organization as "local maxima of regularity and predictability" ([Eronen and Brooks (2023), "Levels of Organization in Biology," SEP, §2.3](https://plato.stanford.edu/entries/levels-org-biology/#ALocaMaxiAcco)): sizes or scales at which more can be predicted than at the scales on either side. On his account, a good unit is one that supports reliable generalizations.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"The smallest units are the real parts."** Simon's cubicles are smaller than his rooms, and the room is the better unit for a slow change in temperature. Smaller units give more detail, and the useful regularity may appear only in groups of them.

**"The units with names are the parts."** Names often come from how a system was built or drawn. Whether the named units are where the interactions divide is a question for measurement.

**"A part has to be in one place."** The mechanists say otherwise:

> Mechanisms are not necessarily localized.
>
> — [Craver, Tabery and Illari (2024), SEP, §2.2](https://plato.stanford.edu/entries/science-mechanisms/#WhatMechNot)

A part can be spread over several locations and still act as one.

**"Marr's levels are sizes."** They are three descriptions of one device. The algorithm is not a smaller or larger thing than the hardware that carries it out.

</details>

## Applications

- **Simon** asks whether the chosen parts interact more within themselves than with each other, and whether anyone measured it.
- **The mechanists** ask which phenomenon the parts are parts for, and whether a different phenomenon would divide the system differently.
- **Marr** asks which level the parts belong to, and whether the evidence is about that level.

The examples are hypothetical.

<details class="worked-example">
<summary>Mechanistic interpretability: no single head matters</summary>

A language model picks the right verb for a subject that appears much earlier in the sentence. A researcher switches off each of its 144 attention heads, one at a time. No head changes accuracy by more than one percentage point, and the report says that no part of the model is responsible for the behavior.

**Simon.** Heads are units that the model's designers chose. The researcher could switch off pairs of heads and see whether the effect of one depends on whether the other is present. If three heads depend strongly on each other and hardly at all on the rest, the group of three is a better candidate for a part than any one of them. This is a wider sense of interaction than Simon's: two heads that do the same job depend on each other in this way even if nothing passes between them.

**The mechanists.** The grouping is for this behavior. For copying a name from earlier in the text, the same heads may fall into different groups. A list of "the model's parts," with no behavior named, leaves out half of the claim.

**Marr.** "Find the subject" and "match the verb to it" are steps, and belong to the algorithm. Heads are units of the architecture, which is closer to the implementation. The experiment shows that no single head is needed for the behavior. It does not show that the model lacks a step that finds the subject, since several heads could carry out one step between them.

The report can say that no single head, switched off alone, changed accuracy by more than one point, and that groups were not tested.

</details>

<details class="worked-example">
<summary>Agent evaluation: which agent failed?</summary>

Three agents write software together: one plans, one writes the code and one checks it. Each does well on a benchmark when tested alone. Together they fail 40% of their tasks, and an evaluator wants to know which agent is the weak part.

**Simon.** The planner and the writer exchange hundreds of messages on each task. The checker sees only the finished code. Going by the interactions, the planner and the writer may be one part and the checker another. A score for the planner alone then describes something that never works alone.

**The mechanists.** The right division depends on the question. To explain wrong plans, the unit may be the exchange between planner and writer. To explain why bad code was accepted, it is the checker. To explain the cost, it may be each call to a model.

**Marr.** "Planner," "writer" and "checker" name steps in how the work is divided. All three may run on the same underlying model. At that level there are three copies of one model, and a weakness of the model would appear in all three agents.

Running the task with one agent replaced at a time, and with pairs replaced together, would show whether the failure belongs to an agent or to a pair.

</details>

<details class="worked-example">
<summary>Science: an agent dividing the brain into regions</summary>

An agent is given recordings from 300 sites in the brain, made while people read. It groups the sites whose activity rises and falls together, finds twelve groups, and reports that reading is carried out by twelve parts of the brain.

**Simon.** Rising and falling together is not the same as interacting. Two sites can move together because both receive the same signal from somewhere else. Stimulating one site and watching the others would show which of them interact.

**The mechanists.** The recordings were made during reading. The same sites might form different groups while people listen to speech. The twelve are candidates for parts of the mechanism of reading.

**Marr.** The groups are places, at the level of implementation. Calling one of them "the word recognizer" makes a claim about a step in the algorithm, and needs evidence about what that group contributes to recognizing words.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Near-decomposability | Algorithms that divide a network into groups with many connections inside and few between, used on social, biological and technical networks | Which phenomenon the groups are parts for, and whether a connection is a causal interaction |
| Parts relative to a phenomenon | Brain atlases that give different maps of regions for anatomy, for connections and for function | Which map to use when they disagree |
| Levels of description | Causal abstraction, which tests by intervention whether a high-level algorithm matches groups of low-level parts, as in [Geiger et al.](https://arxiv.org/abs/2301.04709) | How the match may be drawn. With no limit on it, "any neural network can be mapped to any algorithm," as [Sutter et al.](https://arxiv.org/abs/2507.08802) prove under stated assumptions |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Parts taken from how the system was built or drawn | A starting division | "Units are the attention heads, as defined by the architecture; other divisions were not compared." |
| Parts grouped because their activity rises and falls together | Association among the units | "These units are correlated across the inputs tested; their interactions were not measured." |
| The effect of one unit depends on whether another is present | An interaction, and a reason to treat the two together | "The effect of A changes from X to Y when B is removed." |
| Units interact strongly within groups and weakly between groups, for a stated phenomenon | A near-decomposition, for that phenomenon | "For phenomenon P, interactions within groups averaged X and between groups Y." |
| An algorithm's variables matched to groups of parts, and the match holds under interventions on new inputs | Support for that division at both levels | "Under mapping M, fixed in advance, interventions on the parts changed the output as the algorithm predicts." |

## Limitations

Simon wrote about systems in general, and expected near-decomposability mainly in systems that evolved or were built in stages. Marr wrote about vision. Neither wrote about trained networks. This page covers how to choose parts within one system. Whether the parts of two systems correspond is covered in [Identity Across Systems](/identity/identity-across-systems/).

## Open question

**Does a system have a best division into parts, or only divisions that are better or worse for a purpose?** Simon's account suggests that some systems divide themselves. The mechanists hold that the choice of phenomenon always enters. To ask what the parts of a system are is already to assume that it has parts, an assumption of the kind the philosopher P. F. Strawson studied ([Names and Descriptions](/names/names-and-descriptions/)).

*In interpretability:* a network can be divided into the units its designers chose or into features that a second model learns from its activity. What evidence would show that one of these divisions is the better one, and could a trained network have no good division at all?

---

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Simon, "The Architecture of Complexity," *Proceedings of the American Philosophical Society* 106(6), pp. 467–482](https://homes.cs.washington.edu/~ztatlock/599z-17sp/papers/complexity-simon-62.pdf) | 1962 | Social science | **Near-decomposability**: subsystems whose internal interactions are stronger than the interactions between them |
| [Craver, Tabery and Illari, "Mechanisms in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/science-mechanisms/) | rev. 2024 | Philosophy of science | **Dividing mechanisms into parts**: a choice with perspectival and objective elements |
| Kauffman, "Articulation of Parts Explanation in Biology and the Rational Search for Them," in Buck and Cohen (eds.), *PSA 1970*, Reidel | 1971 | Philosophy of biology | **Different views of one system** give different parts |
| Marr, *Vision*, W. H. Freeman | 1982 | Vision science | **Three levels**: computation, algorithm, implementation |
| [Rescorla, "The Computational Theory of Mind," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/computational-mind/) | rev. 2024 | Philosophy of mind | Source of the passage from Marr |
| [Eronen and Brooks, "Levels of Organization in Biology," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/levels-org-biology/) | rev. 2023 | Philosophy of biology | **Local maxima**: units where regularities are found |
| [Geiger et al., "Causal Abstraction: A Theoretical Foundation for Mechanistic Interpretability," *Journal of Machine Learning Research* 26](https://arxiv.org/abs/2301.04709) | 2025 | Machine learning | **Causal abstraction**: matching a high-level model to groups of low-level variables by intervention |
| [Sutter et al., "The Non-Linear Representation Dilemma: Is Causal Abstraction Enough for Mechanistic Interpretability?"](https://arxiv.org/abs/2507.08802) | 2025 | Machine learning | **Limits of a mapping**: with no restriction on the match, any network fits any algorithm |
