---
title: "Models of Mechanisms"
description: "When does a model of a mechanism describe how it actually works? Craver and Kaplan on phenomenal models, and Craver and Darden on sketches, schemas and how-possibly models, read for AI systems that propose pathways."
---

This page asks one question: **when does a model of a mechanism describe how it actually works?**

A model can fit a system's behavior perfectly and say nothing about its parts. A diagram can name the parts and leave every arrow unexplained. A proposed mechanism can be one of many that would produce the same data. This page covers three distinctions from the philosophy of science that separate these cases:

1. **Phenomenal models: a model can describe what goes in and what comes out without describing the causal structure in between** (Craver and Kaplan, 2020).
2. **Sketches and schemas: a schema has placeholders, and a sketch has gaps.** A schema describes a mechanism with placeholders that can be filled in with known parts and activities. A sketch is incomplete, and its gaps can be marked by black boxes or masked by terms that name an activity without saying how it is carried out (Craver and Darden, 2013).
3. **How-possibly, how-plausibly, how-actually: models of a mechanism range from conjecture to established description.** Schemas range from how-possibly, a loosely constrained conjecture, through how-plausibly, consistent with the known evidence, to how-actually, a description of how the mechanism in fact works. Nonstandard tests, under which rival schemas diverge, are frequently what sorts them (Craver and Darden, 2013).

The closest idea in [psychometrics](/fields/psychometrics/) is *construct representation*: whether a model describes the processes behind the answers, or only reproduces the answers.

## From a model that fits to a model of how it works

**Craver and Kaplan (2020): phenomenal models.** A model can reproduce what a system does without describing how. Carl Craver and David Kaplan call this a phenomenal model:

> a model, M, is a phenomenal model of a mechanism if and only if it describes the inputs to, modulators of, and outputs from a mechanism without describing its relevant internal causal structure.
>
> — Craver and Kaplan (2020), quoted in [SEP, §3.3](https://plato.stanford.edu/entries/science-mechanisms/#PurePhenMode)

Their example is old: saying a powder causes hallucinations because it has a hallucinogenic virtue redescribes the effect without explaining it. To be more than phenomenal, Kaplan and Craver had argued earlier, a model's variables must correspond to parts, activities and features of the mechanism, and its equations to the causal relations among them. A model whose variables correspond to nothing in the system can still predict well. It is a model of the phenomenon, not of the mechanism.

**Craver and Darden (2013): sketches and schemas.** Craver and Lindley Darden call a description of a mechanism a schema when its placeholders can be filled in with known parts and activities, and a sketch when they cannot. A diagram can mark its gaps with a black box or a question mark. It can also hide them:

> Terms such as activate, cause, encode, inhibit, produce, process, and represent are often used to indicate a kind of activity in a mechanism without providing any detail about how that activity is carried out.
>
> — Craver and Darden (2013), ch. 3

Their example is the central dogma, DNA to RNA to protein. Pinned above James Watson's desk in 1952 it was a sketch, since nothing was known about the structures of RNA or what the arrows stood for. By 1965 the same three words were a schema whose boxes could be opened. They count turning black boxes into gray boxes into glass boxes among the crucial tasks of discovery.

**Craver and Darden (2013): how-possibly, how-plausibly, how-actually.** A schema also varies in how well it is supported. A how-possibly schema is a loosely constrained guess at how the mechanism works. A how-actually schema describes the parts and activities that are in fact there. Between them lies a range of how-plausibly schemas, each consistent with more or fewer of the known constraints. Two mechanisms can account equally well for a rat learning a maze under normal conditions and come apart under drugs, lesions or unusual training. Those conditions are what move a schema along the range:

> Nonstandard tests are frequently the sieve through which how-possibly is sorted from how-actually.
>
> — Craver and Darden (2013), ch. 4

<details class="worked-example">
<summary>Objections and replies</summary>

**Chirimuuta (2014) and Levy and Bechtel (2013) to the mechanists.** Critics argue that the mechanists overvalue detail, as if every explanation had to descend to the molecules. The entry replies that the requirement is for some details, not all, and that the objection targets a caricature of the view.

**Idealization to the how-actually standard.** Models of mechanisms assume things known to be false: uniform concentrations, cylindrical axons, random mating. If a how-actually schema must be true, no idealized model is one. Craver and Darden accept this and loosen the standard. A false assumption is acceptable when it makes no difference to what the model is being used for.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"More detail is always a better explanation."** The requirement is that a constitutive explanation give some details of the mechanism. The entry calls the stronger "more details better" thesis a misreading ([Craver, Tabery and Illari (2024), SEP, §3.3](https://plato.stanford.edu/entries/science-mechanisms/#PurePhenMode)).

**"An accurate model is a how-actually model."** Accuracy on the data is what a phenomenal model has too. Hodgkin and Huxley's model of the action potential counts as a model of the mechanism because they measured its variables, the ion concentrations and membrane conductances, independently in the nerve. The fit alone would not have been enough.

**"A diagram with arrows is a mechanism schema."** It is a schema only if the arrows can be filled in. An arrow labeled "regulates" between two named genes is a filler term, and a diagram built from filler terms is a sketch however many nodes it has.

</details>

## Applications

- **Phenomenal models** ask whether a model's variables correspond to components of the system or only reproduce its outputs. A foundation model that predicts protein structure, cell state or disease risk is, as reported, a phenomenal model; it becomes a model of a mechanism only where its internal variables are shown to map onto parts and activities.
- **Sketches and schemas** ask what the arrows in a reported pathway stand for. An agent that assembles a pathway from the literature inherits the literature's filler terms, and a pathway in which every arrow reads "regulates" or "activates" is a sketch.
- **How-possibly and how-actually** ask whether a proposed mechanism was tested where rival mechanisms would differ, or only shown to be consistent with the data that suggested it.

Four ladders describe where a reported model sits. They measure different things and a model can be high on one and low on another:

| Ladder | Rungs | Who | What climbing it takes |
|---|---|---|---|
| Causal hierarchy | Association, intervention, counterfactual | Pearl (2019) | Data from interventions, then a model that answers what would have happened; associations alone reach only the first rung |
| Aims served | Prediction, explanation, control | Craver and Darden (2013) | A model that predicts may not explain, and a model that explains may not say how to intervene |
| Completeness | Black box, gray box, glass box | Craver and Darden (2013) | Filling placeholders with known parts and activities |
| Support | How-possibly, how-plausibly, how-actually | Craver and Darden (2013) | Evidence from conditions under which rival schemas diverge |

Pearl's ladder is the one ML readers know, and he states its limit:

> Interventional expressions cannot be inferred from passive observations alone, regardless of how big the data.
>
> — [Pearl (2019), p. 56](https://ftp.cs.ucla.edu/pub/stat_ser/r481-reprint.pdf)

A model fit to observational data with no causal assumptions, however large, is on the first rung of his ladder.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: a diagram of how a model reads reviews</summary>

A language model labels product reviews as positive or negative. A researcher writes a short program that gives the same label on 98% of reviews, and draws it as three boxes: detect opinion words, handle negation, decide. The report says that this is how the model works.

**Phenomenal model.** The program matches the model's inputs and outputs. Nothing yet connects its three steps to parts of the model, so it describes what the model does and not how.

**Sketch.** "Detect," "handle" and "decide" are filler terms. They name activities without saying how any of them is carried out. The diagram becomes a schema when each box can be filled in with components of the model and what they do.

**How-possibly.** A different program, which only compares the number of positive and negative words, might match the model on 95% of reviews, because most reviews are easy. The two programs disagree on a review such as "not bad at all." Testing the model on many such reviews separates them, where ordinary reviews cannot. If the model sides with the first program, the next test is whether changing the component said to handle negation changes the label on those reviews.

</details>

<details class="worked-example">
<summary>AI safety: a formula for how often attacks succeed</summary>

A team tests whether rewording a harmful request gets past a model's refusals. One rewording, chosen at random, succeeds 1% of the time. With 10 rewordings at least one succeeds 10% of the time, and with 100 at least one succeeds 63% of the time. The formula 1 − 0.99ⁿ takes the first number and predicts the other two. The report says that every attempt is a roll of the dice, so limiting the number of attempts will protect the model.

**Phenomenal model.** The formula takes in a number of attempts and gives out a success rate. It fits well and describes nothing inside the model. "A roll of the dice" is an interpretation added to it.

**Sketch.** "The attack gets past the refusals" is a filler phrase. It does not say what happens in the model when a rewording works.

**How-possibly.** On a rival account, one rewording in a hundred always works and the other ninety-nine never do. Someone who draws rewordings at random from a large supply gets the same three numbers. More tests of this kind cannot separate the two. Sending each rewording 100 times can. If every attempt is a roll of the dice, most rewordings will work at least once. On the rival account, only about one rewording in a hundred ever works, and it works every time. The test needs several hundred rewordings, since so few would work on the rival account.

The two accounts call for different defenses. If every attempt is a roll of the dice, limiting attempts lowers the risk, though at least one of ten attempts still succeeds 10% of the time. On the rival account, a person who has found a rewording that works needs one attempt and can share it, so the team also has to find those rewordings first. The truth may lie between the two, and the same test shows where.

</details>

<details class="worked-example">
<summary>LLM evaluation: how a judge reaches its total</summary>

A language model grades essays. It gives each essay 1 to 10 for accuracy, clarity and completeness, and then a total. In 97% of 2,000 essays the total is the rounded average of the three. The report says that the judge assesses the three qualities separately and combines them, so its accuracy score can be used alone to find essays with factual errors.

**Phenomenal model.** The formula relates the numbers that the judge writes to each other. It is at most a phenomenal model of the last step, from three scores to a total. It does not say how an essay leads to any of the scores, which is what the report needs.

**Sketch.** "Assesses" and "combines" are filler terms. How the judge goes from an essay to a 7 for accuracy is an empty box.

**How-possibly.** On a rival account, the judge forms one overall impression, writes three numbers close to it, and averages them. Ordinary essays cannot separate the two accounts, because good essays tend to be good in all three ways. Unusual essays can. Take well-written essays, change three facts in each to false ones, and leave everything else alone. If the accuracy score falls and the clarity score does not, the report's account gains support. If both fall together, the judge may have one impression with three names.

If neither score falls, the judge may not know the facts. The team should change only facts that the judge states correctly when asked directly.

Psychologists call the rival account a halo effect: ratings of different qualities are pulled together by one general impression. [Campbell and Fiske (1959)](https://psycnet.apa.org/doi/10.1037/h0046016) discuss an example from the psychologist Edward Thorndike, in which ratings of teachers' intelligence and of their voices went together more closely than seemed reasonable. The altered essays are a test of discriminant validity: when only the facts change, only the accuracy score should fall.

</details>

<details class="worked-example">
<summary>Science: an agent proposing a signaling pathway</summary>

An agent is given single-cell expression data from a tissue before and after a drug. It fits a model that predicts each cell's post-treatment state from its pre-treatment state, then reads the model's largest weights as a pathway: the drug suppresses gene A, which releases gene B, which activates the response. It reports the pathway as the mechanism of the drug's effect.

**Phenomenal model.** The fitted model describes inputs and outputs. Its weights are not shown to correspond to anything in the cell, so the model is phenomenal, and reading a pathway off its weights adds a mapping the evidence does not supply.

**Sketch.** "Suppresses," "releases" and "activates" are filler terms. The report names three parts and no activity, so it is a sketch with three black boxes.

**How-possibly.** Other pathways through the same genes, and pathways through different genes, would produce the same before-and-after data. Nothing in the report tests the proposed pathway under conditions where the alternatives predict something else, so it is a how-possibly schema, and the right statement is that one possible pathway is P.

</details>

<details class="worked-example" id="dinosaur-chickens">
<summary>Humorous history of science: chickens with dinosaur tails</summary>

The 2015 [Ig Nobel Prize](https://improbable.com/ig/winners/#ig2015) in Biology (a parody of the Nobel Prize, given for real research that makes people laugh and then think) went to a team that attached artificial tails to chickens to learn how dinosaurs walked. Birds descend from dinosaurs, but they walk in a crouch and swing the leg from the knee, while dinosaurs such as *Tyrannosaurus* are thought to have stood straighter and swung it from the hip. One proposed reason is the tail, which put a dinosaur's weight further back. Bruno Grossi and his colleagues raised four chicks to adulthood wearing a stick with a clay base where a tail would be. [The chickens](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0088458) stood with straighter legs and moved them more from the hip.

**Phenomenal model.** Dressing a chicken to look like a dinosaur would only reproduce an appearance. The tail was there to move the bird's weight backward, which is the cause that the explanation proposes.

**Sketch.** "The tail changed the way they walked" leaves a gap, since a stick could also change the walk by being heavy or by getting in the way. A second group of chickens carried the same weight without a tail, and their walk did not change in this way. That filled part of the gap.

**How-possibly.** The result shows that moving the weight can produce this kind of walk in an animal related to dinosaurs. It makes the explanation more plausible. That dinosaurs did walk this way, and for this reason, also needs evidence from bones and footprints.

Researchers train small language models to study large ones for the same reason. The question to ask of the small model is the question to ask of the chicken: does it share the cause that is being studied, or does it only look similar?

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Phenomenal models | Systems neuroscience's distinction between descriptive models of a response and mechanistic models of the circuit that produces it; Hodgkin and Huxley's independent measurements of each variable | Whether a model's variables can be mapped onto parts without opening the system |
| Sketches and schemas | Pathway databases that annotate the evidence behind each edge, so that an arrow with no mechanism is visible as one | How to treat a pathway most of whose edges are filler terms |
| How-possibly and how-actually | Perturbation experiments that block or stimulate each step of a proposed pathway, the strategies described in [SEP §4.1](https://plato.stanford.edu/entries/science-mechanisms/#StraDisc); [causal inference](/fields/causal-inference/)'s insistence on interventional data for interventional claims | Whether the steps tested are the whole mechanism |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Model reproduces outputs, variables do not map to components | A phenomenal model | "The model reproduces the system's behavior; its variables do not correspond to its parts." |
| Pathway assembled from prior findings, arrows unexplained | A sketch | "A sketch of the mechanism is P; the activities at each step are not specified." |
| Proposed mechanism consistent with the data that suggested it | A how-possibly schema | "P is one possible mechanism; it has not been tested against alternatives." |
| Proposed mechanism tested where rivals predict differently, and it held | A how-plausibly or how-actually schema, for the steps tested | "Under conditions C, P predicted the outcome and alternatives Q and R did not." |
| Variables measured independently and found to match the model's values | Evidence for the model-to-mechanism mapping | "Variables v and w were measured directly and match the model." |

## Limitations

The sketch–schema and how-possibly–how-actually distinctions are continua, and the entry says the first "is perhaps too dichotomous" for what is always a matter of degree. Pearl's ladder and the mechanists' ladders were built for different purposes, one for statistical inference about variables and the others for discovery in biology, and the table above aligns them loosely rather than by any formal correspondence.

## Open question

**How much can a model leave out, or get wrong, before it is no longer a model of the mechanism?** Craver and Darden allow false assumptions that make no difference to the model's use. There is no general answer to how far that extends.

*In interpretability:* a simplified copy of a network may reproduce 90% of its behavior. When is the copy a model of how the network works, and what does the missing 10% show?

---

## Textbook chapters

Craver and Darden, *In Search of Mechanisms: Discoveries across the Life Sciences* (University of Chicago Press, 2013). No free PDF available; readable online via the [Internet Archive](https://archive.org/details/insearchofmechan0000crav).

| Chapter | Topics | Principle |
|---|---|---|
| 3, "Representing Biological Mechanisms" | Four dimensions of a schema: completeness, detail, support, scope; black, gray and glass boxes; filler terms; Hodgkin and Huxley | **A description of a mechanism has gaps**: a schema is a sketch until its placeholders can be filled |
| 4, "Characterizing the Phenomenon" | Nonstandard conditions; by-products; sorting how-possibly from how-actually | **Nonstandard tests are the sieve**: rival schemas agree on the normal case and diverge elsewhere |
| 6, "Virtues and Vices of Mechanism Schemas" | Superficiality, incompleteness, incorrectness; tests for each | **Three ways a schema fails**: it describes the phenomenon rather than the mechanism, it leaves gaps, or it is wrong |

Pearl and Mackenzie, *The Book of Why* (Basic Books, 2018), chapter 1, "The Ladder of Causation," for the causal hierarchy written for a general reader.

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Craver, Tabery and Illari, "Mechanisms in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/science-mechanisms/) | rev. 2024 | Philosophy of science | **Phenomenal models, sketches and how-possibly models**: three ways a model falls short of describing the mechanism |
| [Craver and Kaplan, "Are More Details Better? On the Norms of Completeness for Mechanistic Explanations," *British Journal for the Philosophy of Science* 71(1)](https://www.journals.uchicago.edu/doi/10.1093/bjps/axy015) | 2020 | Philosophy of science | **Phenomenal model**: inputs, modulators and outputs without the internal causal structure. DOI [10.1093/bjps/axy015](https://www.journals.uchicago.edu/doi/10.1093/bjps/axy015) |
| Kaplan and Craver, "The Explanatory Force of Dynamical and Mathematical Models in Neuroscience," *Philosophy of Science* (DOI [10.1086/661755](https://www.cambridge.org/core/product/identifier/S0031824800016093/type/journal_article)) | 2011 | Philosophy of science | **Model-to-mechanism mapping**: variables correspond to components, dependencies to causal relations |
| [Craver and Darden, *In Search of Mechanisms*, University of Chicago Press](https://openlibrary.org/isbn/9780226039794) | 2013 | Philosophy of biology | **Sketches, schemas and support**: the dimensions along which descriptions of mechanisms vary |
| [Pearl, "The Seven Tools of Causal Inference, with Reflections on Machine Learning," *Communications of the ACM* 62(3)](https://ftp.cs.ucla.edu/pub/stat_ser/r481-reprint.pdf) | 2019 | Computer science | **Causal hierarchy**: association, intervention, counterfactual |
| [Pearl and Mackenzie, *The Book of Why*, Basic Books](https://www.basicbooks.com/titles/judea-pearl/the-book-of-why/9780465097609/) | 2018 | Computer science | The causal hierarchy for a general reader |
| [Grossi et al., "Walking Like Dinosaurs: Chickens with Artificial Tails Provide Clues about Non-Avian Theropod Locomotion," *PLoS ONE* 9(2)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0088458) | 2014 | Paleontology | **A model that shares the cause**: moving a chicken's weight to test an explanation |
