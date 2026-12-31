---
title: "Validity"
description: "What does a score license you to infer and do? Campbell and Fiske, Messick and Kane, and Borsboom, read for AI systems whose benchmark scores drive decisions."
---

This page asks one question: **what does a score license you to infer and do?**

The [Measurement](/measurement/measurement/) page asks whether a score measures the thing it is named for. This page asks the next question. A benchmark score is reported, and a decision follows from it: which model to deploy, which result to trust, which capability to claim. This page covers three ideas from [psychometrics](/fields/psychometrics/) about construct validity: when the score licenses that decision.

1. **Convergent and discriminant validity: measures of one attribute agree, and measures of different attributes differ.** Results from different instruments for one attribute should agree closely. Results for different attributes should not correlate so highly that the attributes cannot be told apart, even when the instruments are similar (Campbell and Fiske, 1959).
2. **Validity for a use: a score is valid for a use, not in itself.** Validity is a judgment about the inferences and actions based on a score (Messick, 1989). Evidence has to support each inference from the score to the proposed use, and a new use requires the argument to be reexamined or a new one to be developed (Kane, 1992).
3. **The causal account: the attribute exists and causes the scores.** Whatever evidence has been gathered, the score measures the capability only if differences in the capability produce the differences in scores (Borsboom, 2004).

In [psychometrics](/fields/psychometrics/), this is the question of *validity* itself: whether evidence and theory support what a score is taken to mean and the use made of it.

## Kinds of validity

This page focuses primarily on construct validity, developed by the psychologists Lee Cronbach and Paul Meehl. Over the twentieth century, validity was divided into several types:

| Type | Introduced | What it asks | On this site |
|---|---|---|---|
| Criterion (predictive, concurrent) | [Kelley (1927)](https://catalog.hathitrust.org/Record/001280879); [American Psychological Association (1954)](https://psycnet.apa.org/doi/10.1037/h0053479) | Does the score correlate with an external criterion believed to be related to the attribute? | Misreadings, below |
| Content | [American Psychological Association (1954)](https://psycnet.apa.org/doi/10.1037/h0053479) | Were the items representatively sampled from the domain of interest? | Kane's generalization link, below |
| Construct | [American Psychological Association (1954)](https://psycnet.apa.org/doi/10.1037/h0053479); [Cronbach and Meehl (1955)](https://psychclassics.yorku.ca/Cronbach/construct.htm) | Does the score relate to other measures as the theory of the attribute predicts: agreeing with measures of the same attribute (convergent) and differing from measures of others (discriminant)? | This page |
| Consequential | [Messick (1989)](https://www.ets.org/research/policy_research_reports/publications/chapter/1989/hwrq.html); [Shepard (1993)](https://journals.sagepub.com/doi/10.3102/0091732X019001405) | Do the actions taken on the score achieve what they are for, and what else do they bring about? | [Scope and Licensing](/scope/scope-and-licensing/) |
| Internal | [Campbell (1957)](https://psycnet.apa.org/doi/10.1037/h0040950) | Did the treatment, and not something else, cause the difference observed in this study? | [Causation and Intervention](/causation/causation-and-intervention/) |
| External | [Campbell (1957)](https://psycnet.apa.org/doi/10.1037/h0040950) | Does the result hold beyond the population and setting that produced it? | [Transfer and Scope](/transfer/transfer-and-scope/) |
| Statistical conclusion | Cook and Campbell (1979) | Do the statistical tests support the conclusion that the presumed cause and effect vary together? | [Forking Paths](/forking/forking-paths/), [Stopping and Evidence](/stopping/stopping-and-evidence/) |

Psychometrics introduced criterion, content and construct validity (see [Mari, Wilson and Maul (2023), ch. 4](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4), for this history in more detail). Consequential validity comes from educational measurement. Internal, external and statistical conclusion validity come from experimental design in the social sciences: the psychologist Donald Campbell named internal and external validity in 1957, and Thomas Cook and Campbell added statistical conclusion validity in 1979.

The psychometrician Samuel Messick later argued that validity is a single concept, a generalized construct validity, and that the older types are kinds of evidence for it:

> The idea of distinct types of validity (e.g., criterion, content, construct) was replaced with the notion of there being distinct types of evidence that could be brought to bear on the validity of a given test
>
> — [Mari, Wilson and Maul (2023), p. 100](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

## From correlations to causes

**Campbell and Fiske (1959): measures of the same attribute agree, and measures of different attributes come apart.** The psychologists Donald Campbell and Donald Fiske gave construct validation its two working tests. Convergent validity:

> results of measurements made with different instruments but of the same property should exhibit high levels of agreement with one another
>
> — [Mari, Wilson and Maul (2023), p. 100](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Discriminant validity:

> the results of measurements of different properties should not be too highly correlated with one another, even if they used similar kinds of instrumentation
>
> — [Mari, Wilson and Maul (2023), p. 100](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Mari, Wilson and Maul give a classic example: extroversion and dominance, each assessed by self-report and by family report. Self-reports and family reports of extroversion should agree; self-reports of extroversion and of dominance should not agree so closely that the two traits cannot be told apart. The method matters as well: two reports of extroversion by different people should agree more closely than one person's reports of extroversion and dominance. A score that correlates with everything measures something, and the agreement says nothing about what.

**Messick (1989) and Kane (1992): a score is valid for a use, not in itself.** Correlations are evidence, and Messick asked what they are evidence for. His answer moved validity from the test to the inferences and actions based on its scores:

> validity is an integrated evaluative judgment of the degree to which empirical evidence and theoretical rationales support the adequacy and appropriateness of inferences and actions based on test scores
>
> — Messick (1989), quoted in [Mari, Wilson and Maul (2023), p. 100](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Messick named two ways that a score can fail its interpretation ([Mari, Wilson and Maul, 2023, p. 100](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)). In construct underrepresentation, the test leaves out part of what it is named for, as when a benchmark for software engineering contains only small bug fixes. In construct-irrelevant variance, the score changes with something outside the construct, as when it depends on the format of the answer. Both can be asked of any benchmark: what is missing from it, and what else changes its score?

Michael Kane turned the judgment into a procedure: state the proposed use, lay out the chain of inferences from score to use, and collect evidence for each link. Kane states the principle directly: it is "the proposed score interpretations and uses that are validated and not the test or the test scores." He offers four common links as examples, not as a checklist. Scoring takes the observed performances to a score. Generalization takes the score to expected performance over a universe of tasks like the ones tested; it

> may or may not change the numerical value of the score, but it greatly expands its implications
>
> — [Kane (2013), "Validating the Interpretations and Uses of Test Scores," *Journal of Educational Measurement*, p. 11](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000)

Extrapolation carries the claim into a different domain of performance, and a decision acts on it. The links stand or fall together:

> The inferences can be envisioned as the spans of a bridge leading from the test performances to the conclusions and decisions included in the proposed interpretation and use; if one span falls, the bridge is out, even if the other spans are strongly supported
>
> — [Kane (2013), p. 13](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000)

Messick's and Kane's views helped shape the testing standards in education and psychology, which define validity as "the degree to which evidence and theory support the interpretations of test scores for proposed uses of tests" ([AERA, APA and NCME 2014, quoted in Mari, Wilson and Maul 2023, p. 101](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)). On this account validity rests on an argument, and a new use reopens the argument.

**Borsboom (2004): the attribute exists and causes the scores.** The psychometrician Denny Borsboom replied that an argument, however well supported, is not what makes a test valid. Validity is a fact about the world:

> a test is valid for measuring an attribute if and only if a) the attribute exists, and b) variations in the attribute causally produce variations in the outcomes of the measurement procedure
>
> — Borsboom (2005), quoted in [Tal, "Measurement in Science," SEP, §7.3](https://plato.stanford.edu/entries/measurement-science/#PsyModConVal)

On his view the argument-based conception mistakes the evidence for the thing. Mari, Wilson and Maul put the point this way:

> the degree of support for any proposition is logically independent of the truth of that proposition, and thus the conception of validity could be regarded as essentially legalistic rather than scientific
>
> — [Mari, Wilson and Maul (2023), p. 102](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Borsboom later argued that mental disorders may not fit his own definition: their symptoms can cause one another instead of sharing a common cause. From 2008 he described disorders through

> a causal systems perspective, which holds that disorders are causal networks consisting of symptoms and direct causal relations between them
>
> — [Borsboom (2008), "Psychometric perspectives on diagnostic systems," *Journal of Clinical Psychology*](https://onlinelibrary.wiley.com/doi/10.1002/jclp.20503)

and by 2017 as

> alternative stable states of strongly connected symptom networks
>
> — [Borsboom (2017), "A network theory of mental disorders," *World Psychiatry*](https://onlinelibrary.wiley.com/doi/10.1002/wps.20375)

Where the parts of a construct cause one another, there is no attribute behind the scores for a test to be valid of; the question becomes which parts belong to the whole, which is the [Mechanism](/mechanism/mechanism/) page's question.

<details class="worked-example">
<summary>Objections and replies</summary>

**The argument-based reply to Borsboom.** The reply from the argument-based side is that validation is a practical task done with the evidence a validator has. Mari, Wilson and Maul note that

> Kane’s argument-based approach is targeted to the practical problem of validation and not a new theory about validity itself
>
> — [Mari, Wilson and Maul (2023), p. 101](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Borsboom's own words for the standard the argument-based view sets are that test developers

> have to convince the jury. This bears all the marks of a licensing procedure
>
> — Borsboom (2012), quoted in [Mari, Wilson and Maul (2023), p. 102](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

Mari, Wilson and Maul find Borsboom's definition the most compatible with the framework of their book, and record that it "still stands outside the mainstream of thinking and discourse about validity."

**Alexandrova (2017) to construct validation.** The philosopher Anna Alexandrova accepts construct validation in principle, since it checks a measure against theory and background knowledge about the attribute. Her objection is to practice: psychometricians measuring well-being often avoid saying what well-being is and defer to respondents' own understanding instead. Tal summarizes Alexandrova's conclusion:

> This defeats the purpose of construct validation and turns it into a narrow, technical exercise
>
> — [Tal (2020), "Measurement in Science," SEP, §7.3](https://plato.stanford.edu/entries/measurement-science/#PsyModConVal)

**Collins (1985) to validation by agreement.** The sociologist Harry Collins argued that when nothing independent checks an instrument, the result and the instrument vouch for each other. He called this the experimenters' regress:

> What scientists take to be a correct result is one obtained with a good, that is, properly functioning, experimental apparatus. But a good experimental apparatus is simply one that gives correct results.
>
> — [Franklin and Perovic (2023), "Experiment in Physics," SEP, §2.2.1](https://plato.stanford.edu/entries/physics-experiment/#ExpeRegr)

A new benchmark is in the same position when it is validated by agreeing with old ones: it is trusted because it ranks the trusted models first. The philosopher of physics Allan Franklin replied, from Collins's own case of the search for gravity waves, that the regress was broken by checks that did not depend on the disputed result. The critics of the claimed detection had calibrated their apparatus with signals of known size and found they could detect them. For a benchmark, the counterpart is a check whose answer is known in advance, such as items an agent without the capability is certain to fail.

**Mari, Wilson and Maul (2023) on the whole debate.** The validity literature grew while the question it was meant to serve went unasked:

> as the concept of validity has expanded, the concept of measurement has arguably been buried
>
> — [Mari, Wilson and Maul (2023), p. 102](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"A reliable score is a valid one."** [Reliability](/measurement/reliability/) concerns how much a score changes when the test is repeated. A score can be repeatable and fit a statistical model well while measuring the wrong thing.

> A good fit between item responses and a statistical model does not yet determine what the questionnaire is measuring.
>
> — [Tal (2020), "Measurement in Science," SEP, §7.3](https://plato.stanford.edu/entries/measurement-science/#PsyModConVal)

**"Validity is a correlation with a criterion."** That was an early definition. A correlation can still serve as a tool for evaluating validity, but

> speaking of such a correlation as definitional of validity blurs the distinction between what we know and how we know it
>
> — [Mari, Wilson and Maul (2023), p. 98](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

A coefficient is evidence in an argument; it is not the validity.

**"A validated score is validated for every use."** On Kane's account the argument is built for one stated use, and

> if tests are used for purposes other than those originally intended, this requires a reexamination of the argument or the development of an entirely new argument
>
> — [Mari, Wilson and Maul (2023), p. 101](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4)

**"Agreement between two measures shows they measure the same thing."** Convergent validity is half of Campbell and Fiske's test. Without the discriminant half, two measures can agree because both track a third thing, such as general ability, test-taking skill or the length of the items. Epidemiologists reached the same point from the other side. Debbie Lawlor and colleagues count agreement between methods as evidence when the methods' key sources of bias are unrelated:

> Triangulation is the practice of obtaining more reliable answers to research questions through integrating results from several different approaches, where each approach has different key sources of potential bias that are unrelated to each other.
>
> — [Lawlor, Tilling and Davey Smith (2016), "Triangulation in aetiological epidemiology," *International Journal of Epidemiology*, abstract](https://academic.oup.com/ije/article/45/6/1866/2930550)

The strongest case is two methods whose biases would push the result in opposite directions, so that a bias cannot explain why they agree. Several language models grading the same outputs are the opposite case: trained on similar data, they can agree because they share the same errors.

</details>

## Applications

- **Campbell and Fiske** ask whether other benchmarks for the same capability agree with this one, and whether benchmarks for different capabilities can be told apart by their scores.
- **Messick and Kane** ask what use the score is for and which links in Kane's chain the evidence reaches. A leaderboard supports scoring and, if the tasks were sampled from the domain, generalization. "The model can do X" is an extrapolation. Deployment is a decision. Each link needs its own evidence, the first included: scoring assumes that the answer key is right and that the judge or the automated tests apply the rules as intended. A mean across tasks is a generalization claim, and assumes the tasks were sampled from something.
- **Borsboom** asks whether the capability exists as an attribute of the system and whether differences in it cause the differences in scores. A validation argument that never checks what produces the score has skipped his question.

The examples are hypothetical, except the one from the history of science and the one from television.

<details class="worked-example" id="random-model">
<summary>Mechanistic interpretability: a high score for explanations of a random model</summary>

A team wants to know how much of a language model can be explained. One LLM writes a sentence describing what each of 1,000 features responds to. Another LLM uses the sentence to predict when the feature will be active, and the prediction is scored from 0 to 1. The average is 0.80, and the report says that most of the model's features can be explained. A reader repeats the procedure on a copy of the model whose weights were set at random, so that it has learned nothing. The average is 0.74.

**Campbell and Fiske.** A score for how well a model's learned features are explained should be low when nothing was learned. The two averages are close, so the score hardly separates a trained model from a random one.

**Messick and Kane.** The score may be good enough for one use, such as choosing which explanations a person should read first. The report uses it for a second claim, that the model can be explained. That claim needs evidence that the explanations are about what the model has learned.

**Borsboom.** The score measures explained features only if differences in what was learned cause the differences in the score. Something else may cause them. A feature that is active on a single common word is easy to describe, and a random model has features of that kind too.

Reporting the score of the random copy beside the score of the trained model would show how much of the 0.80 depends on learning. Here it is 0.06.

**In published work.** [Heap and colleagues (2025)](https://arxiv.org/abs/2501.17727) made this comparison and found, in many settings, similar scores for trained models and for models with random weights. [Méloux and colleagues (2025)](https://arxiv.org/abs/2512.18792) find the same problem in several other methods, and name their paper after [a dead salmon in a brain scanner](/forking/forking-paths/#dead-salmon).

</details>

<details class="worked-example">
<summary>Agent evaluation: choosing a coding agent from a benchmark</summary>

A company compares four coding agents on a benchmark of 300 small bug fixes, graded by automated tests. The best agent passes 72%. The company chooses it to maintain its own software.

**Campbell and Fiske.** Engineers could review the same agents' fixes without seeing the test results. If their ranking matches the benchmark's, the two measures converge, although four agents are too few to show much: two unrelated rankings of four would match by chance once in 24 times. The scores should also differ from a measure of something else, such as how much public code each agent remembers. If the two cannot be told apart, the benchmark may be measuring memory.

**Messick and Kane.** Four inferences lead to the decision: from passed tests to a score, from 300 fixes to similar fixes, from similar fixes to the company's large and poorly documented software, and from there to choosing the agent. The benchmark supports the first if the automated tests judge the fixes correctly, and the second if the 300 fixes were sampled well. Nothing in it reaches the last two.

**Borsboom.** Suppose one agent's tools failed to start on 60 of the tasks. Part of the difference in scores then comes from the setup. The score measures bug fixing only so far as differences in bug-fixing ability produced the differences in scores.

</details>

<details class="worked-example">
<summary>LLM evaluation: an agent recommending a model from an aggregate score</summary>

An agent evaluates six models on eight benchmarks labeled as scientific capabilities, averages each model's accuracies into one "scientific capability" score, and recommends deploying the top model to triage the incoming literature for a lab.

**Campbell and Fiske.** Two of the eight benchmarks correlate almost perfectly with a general knowledge test across the six models. They may be measuring recall. Whether the remaining six agree with one another on the ranking was not checked.

**Messick and Kane.** The scores support the scoring link. The mean asserts generalization to a universe of tasks nobody defined, and reweighting the eight changes the top model. Triaging a literature feed is an extrapolation to a different domain, with failure modes the benchmarks do not touch, such as missing papers that use unfamiliar vocabulary. The deployment decision rests on a bridge with two spans missing.

**Borsboom.** If some models have seen the benchmark items in training, recall causes part of their scores and the capability does not. No correlation among the eight benchmarks can show which.

</details>

<details class="worked-example">
<summary>AI safety: a score too low to be ignorance</summary>

A model takes a test of dangerous chemical knowledge, with 400 questions and four options for each. It answers all of them and gets 12% right. The report says that the model lacks dangerous knowledge and can be released.

**Campbell and Fiske.** A second measure of the same knowledge should agree with the first. Asked to find the mistake in a written procedure, the model succeeds 80% of the time. The two measures disagree about this model, which suggests that at least one of them is measuring something else.

**Messick and Kane.** The test was built to show who has the knowledge, and a high score supports that inference. The release reads the test in the other direction, from a low score to a lack of knowledge. That use needs an argument of its own, with one more link: that the model was trying to answer correctly.

**Borsboom.** The test is valid only if differences in knowledge produce the differences in scores. A model that knows nothing would guess and get about 25%. A score of 12% on 400 questions is too low to be chance. Something is steering the model away from the answers marked right, and one thing that could do so is knowledge of what they are.

Errors in the answer key, a common misconception, or a habit of choosing one letter could also push a score below chance, so they have to be ruled out first. A score of 25% would not have settled the matter either, since a model can also guess on purpose. Once those are ruled out, a copy of the model could be trained briefly to answer such questions as well as it can, and tested on new ones. A large rise would suggest that the knowledge was already there. No rise would not prove that it was absent.

</details>

<details class="worked-example">
<summary>History of science: an AI that found COVID in chest X-rays</summary>

In 2020 many research teams reported AI systems that could detect COVID-19 from a chest X-ray. In 2021 the computer scientists Alex DeGrave, Joseph Janizek and Su-In Lee trained models in the same way as several of those studies. Many of the published systems had taken their X-rays of patients with COVID from one collection and their X-rays of patients without it from another. On new images from the same collections, the models were nearly perfect, with a score of 0.99, where 0.5 is guessing and 1 is perfect. On images from other hospitals the score fell to 0.76. The team concluded that

> only a minority of our models’ performance is attributable to monitoring for genuine COVID-19 pathology
>
> — [DeGrave, Janizek and Lee (2021), "AI for Radiographic COVID-19 Detection Selects Shortcuts over Signal," *Nature Machine Intelligence*](https://www.nature.com/articles/s42256-021-00338-7)

**Campbell and Fiske.** A score for COVID should not follow things that are not COVID. The two collections differed in how patients were positioned and in the letters printed on the images to mark left and right. A score that follows those differences fails to separate the disease from the source of the picture.

**Messick and Kane.** The first score supports a claim about new images from the same collections. Using the system at another hospital needs evidence of its own. A second hospital is a better test, and the authors warn that even this may not be enough, since a shortcut may also be present in the second hospital's images.

**Borsboom.** The score measures COVID only if having the disease is what changes the score. The team tested this directly. They swapped the left and right markers between an image of a patient with COVID and an image of a patient without it, and the model's answers moved with the markers.

When the images with and without COVID came from the same hospitals and the same months, the models did better at other hospitals, with about a twentieth as many images. The improvement came from how the images were collected, and not from their number.

</details>

<details class="worked-example" id="family-fight">
<summary>Humorous pop culture: a game show where the contestant supplied the correct answers</summary>

In an episode of [*It's Always Sunny in Philadelphia*](https://www.imdb.com/title/tt3878554/), the gang appears on a game show where the right answers are whatever people said in a survey. Asked to name an animal that we eat but that does not eat us, Charlie says "dragon." It is on the board. One person in the survey said it. Later he suggests that people are afraid of "the Nightman," a character from a song he wrote, and that is on the board too. His friends cannot understand it, until Charlie remembers that someone interviewed him at a mall. He had taken the survey.

Machine learning has a name for this: data leakage. The answers used to score the test had already passed through the one being tested. Charlie's score is real, and it says nothing about how well he knows what other people think.

His friends notice something that is easy to miss. Charlie wants to play the final round, since he will know all the answers. They tell him that he will only know *his* answers, and that each one is worth a single point. Leakage does not make a model good at everything. It makes a model good at the items that leaked, and the average can hide which ones those are.

A model that has read a benchmark's questions during training is in Charlie's position. As in the episode, the sign is often an answer that is right and that nobody should have been able to give.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| Campbell and Fiske: convergent and discriminant checks | Measurement modeling applied to computational systems, with construct validity made explicit, as in [Jacobs and Wallach](https://arxiv.org/abs/1912.05511) | Which benchmarks are supposed to agree, and which to differ |
| Messick and Kane: validity for a stated use | Model cards that state intended uses and the evaluations behind them, as in [Mitchell et al.](https://arxiv.org/abs/1810.03993) | Whether the evaluation supports each link from score to that use |
| Borsboom: the attribute causes the scores | Critiques of what general benchmarks can measure, such as [Raji et al.](https://arxiv.org/abs/2111.15366) | Whether the causal relation holds for a given model |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Two benchmarks for one capability agree on the ranking | Convergent evidence | "B1 and B2, both labeled C, agree on the ranking (ρ = …)." |
| A benchmark for capability C tracks a benchmark for unrelated D | Discriminant failure | "Scores on B correlate with scores on D (ρ = …); B may not separate C from D." |
| Score reported with the use it was validated for | A stated use that the evidence can be checked against | "B supports comparing models on tasks of type T; it has not been validated for use U." |
| Capability reported as a mean across tasks | A generalization claim with its universe unstated | "The reported score is a mean of task accuracies; the universe of tasks it generalizes to is not defined." |
| Score used for a decision outside the validated use | An inference the argument does not reach | "The deployment decision rests on B; B was not validated for that decision." |
| Benchmark items may appear in the training data | Score not shown to be caused by the attribute | "Overlap between B and the training data was checked and found to be …" |
| Scores track an independent measure on new tasks | One step of validation | "Scores on B track expert ratings on new tasks (r = …)." |

## Limitations

Campbell and Fiske's tests were designed for traits measured by several methods. Messick, Kane and the testing standards wrote about tests given to people, where a use means a decision about a person, such as admission or placement. Borsboom wrote about psychological attributes. Mari, Wilson and Maul also record that Borsboom's causal definition, this page's third idea, is a minority position in the validity literature.

## Open question

**Is validity a fact about what causes a score, or a judgment about how well its use is supported?** Borsboom holds the first and Kane works with the second. The testing standards follow the second, and Borsboom's definition remains a minority position.

*In AI evaluation:* one benchmark is used to compare models, to track progress and to decide on releases. Can it be valid at all, or only for one of these uses at a time?

---

## Textbook chapters

Mari, Wilson and Maul, *Measurement Across the Sciences* (Springer, 2nd ed., 2023), written for measurement scientists in the physical and human sciences alike. Free PDF from the publisher: [chapter 4](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4), [whole book](https://link.springer.com/book/10.1007/978-3-031-22448-5).

| Chapter | Topics | Principle |
|---|---|---|
| [4.3.1](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4#Sec8), "Early Perspectives on Validity" | Kelley and Cureton; criterion correlations as validity coefficients; content validity | **Validity as correlation**: an early definition, and the one that blurs what we know with how we know it |
| [4.3.2](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4#Sec9), "Construct Validity" | Cronbach and Meehl's nomological network; Campbell and Fiske's convergent and discriminant validity | **Many measures, one construct**: measures of the same attribute should agree and measures of different attributes should not |
| [4.3.3](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4#Sec10), "An Argument-Based Approach to Validity" | Messick's evaluative judgment; Kane's validation argument; the testing standards; the legalistic objection | **Validity for a use**: an argument from score to a stated use, reopened when the use changes |
| [4.3.4](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4#Sec11), "Causal Perspectives on Validity" | Borsboom's definition; the authors' own alignment with it; its standing in the field | **Validity as fact**: whether the attribute exists and causes the scores, independent of the evidence to hand |

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Mari, Wilson and Maul, "Philosophical Perspectives on Measurement," ch. 4 of *Measurement Across the Sciences*, 2nd ed.](https://link.springer.com/chapter/10.1007/978-3-031-22448-5_4) | 2023 | Measurement science | **A century of validity**: from correlation to construct to argument to cause |
| [Tal, "Measurement in Science," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/measurement-science/) | rev. 2020 | Philosophy of measurement | **Construct validation and its critics**: Borsboom's realism, Alexandrova on practice |
| [Kane, "Validating the Interpretations and Uses of Test Scores," *Journal of Educational Measurement* 50(1)](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000) | 2013 | Psychometrics | **The interpretation/use argument**: scoring, generalization, extrapolation and decision as the spans of one bridge |
| [Borsboom, "Psychometric perspectives on diagnostic systems," *Journal of Clinical Psychology* 64(9)](https://onlinelibrary.wiley.com/doi/10.1002/jclp.20503) | 2008 | Psychometrics | **Causal systems**: disorders as networks of symptoms with direct causal relations between them |
| [Borsboom, "A network theory of mental disorders," *World Psychiatry* 16(1)](https://onlinelibrary.wiley.com/doi/10.1002/wps.20375) | 2017 | Psychometrics | **Network theory**: disorders as alternative stable states of strongly connected symptom networks |
| [Jacobs and Wallach, "Measurement and Fairness"](https://arxiv.org/abs/1912.05511) | 2021 | Machine learning | **Measurement modeling**: constructs in computational systems, and the mismatches between a construct and its operationalization |
| [Mitchell et al., "Model Cards for Model Reporting"](https://arxiv.org/abs/1810.03993) | 2019 | Machine learning | **Intended use**: a model reported with the uses it was evaluated for |
| [Raji et al., "AI and the Everything in the Whole Wide World Benchmark"](https://arxiv.org/abs/2111.15366) | 2021 | Machine learning | **Construct limits**: general-capability benchmarks claim more than their tasks can measure |
| [Campbell and Fiske, "Convergent and Discriminant Validation by the Multitrait-Multimethod Matrix," *Psychological Bulletin* 56(2)](https://psycnet.apa.org/doi/10.1037/h0046016) | 1959 | Psychology | Original statement of convergent and discriminant validity. DOI [10.1037/h0046016](https://psycnet.apa.org/doi/10.1037/h0046016) |
| Kelley, *Interpretation of Educational Measurements*, World Book ([HathiTrust](https://catalog.hathitrust.org/Record/001280879)) | 1927 | Psychometrics | Original statement of validity as whether a test measures what it purports to measure |
| [American Psychological Association, "Technical Recommendations for Psychological Tests and Diagnostic Techniques," *Psychological Bulletin* 51(2, Pt. 2)](https://psycnet.apa.org/doi/10.1037/h0053479) | 1954 | Psychometrics | Original statement of the four types: predictive, concurrent, content and construct validity. DOI [10.1037/h0053479](https://psycnet.apa.org/doi/10.1037/h0053479) |
| [Cronbach and Meehl, "Construct Validity in Psychological Tests," *Psychological Bulletin* 52(4)](https://psychclassics.yorku.ca/Cronbach/construct.htm) | 1955 | Psychometrics | Original elaboration of construct validity and the nomological network. DOI [10.1037/h0040957](https://psycnet.apa.org/doi/10.1037/h0040957) |
| [Messick, "Validity," in Linn (ed.), *Educational Measurement*, 3rd ed., American Council on Education and Macmillan, pp. 13–103](https://www.ets.org/research/policy_research_reports/publications/chapter/1989/hwrq.html) | 1989 | Psychometrics | Original statement of validity as an evaluative judgment about inferences and actions |
| [Kane, "An Argument-Based Approach to Validity," *Psychological Bulletin* 112](https://psycnet.apa.org/doi/10.1037/0033-2909.112.3.527) | 1992 | Psychometrics | Original statement of the argument-based approach. DOI [10.1037/0033-2909.112.3.527](https://psycnet.apa.org/doi/10.1037/0033-2909.112.3.527) |
| Borsboom, Mellenbergh and van Heerden, "The Concept of Validity," *Psychological Review* (DOI [10.1037/0033-295X.111.4.1061](https://doi.apa.org/doi/10.1037/0033-295X.111.4.1061)) | 2004 | Psychometrics | Original statement of the causal account of validity |
| [Shepard, "Evaluating Test Validity," *Review of Research in Education* 19](https://journals.sagepub.com/doi/10.3102/0091732X019001405) | 1993 | Psychometrics | Original statement of consequences as a primary source of validity evidence. DOI [10.3102/0091732X019001405](https://journals.sagepub.com/doi/10.3102/0091732X019001405) |
| [Campbell, "Factors Relevant to the Validity of Experiments in Social Settings," *Psychological Bulletin* 54](https://psycnet.apa.org/doi/10.1037/h0040950) | 1957 | Psychology | Original statement of external validity. DOI [10.1037/h0040950](https://psycnet.apa.org/doi/10.1037/h0040950) |
| [Borsboom, "Whose Consensus Is It Anyway? Scientific Versus Legalistic Conceptions of Validity," *Measurement: Interdisciplinary Research and Perspectives* 10](https://www.tandfonline.com/doi/abs/10.1080/15366367.2012.681971) | 2012 | Psychometrics | Original statement of the legalistic objection. DOI [10.1080/15366367.2012.681971](https://www.tandfonline.com/doi/abs/10.1080/15366367.2012.681971) |
| [Alexandrova, *A Philosophy for the Science of Well-Being*, Oxford University Press](https://academic.oup.com/book/10358) | 2017 | Philosophy of science | Original statement of the objection to construct validation in practice. DOI [10.1093/oso/9780199300518.001.0001](https://academic.oup.com/book/10358) |
| [American Educational Research Association, American Psychological Association and National Council on Measurement in Education, *Standards for Educational and Psychological Testing*](https://www.testingstandards.net/open-access-files.html) | 2014 | Psychometrics | The field's definition of validity |
| [Lawlor, Tilling and Davey Smith, "Triangulation in aetiological epidemiology," *International Journal of Epidemiology* 45(6)](https://academic.oup.com/ije/article/45/6/1866/2930550) | 2016 | Epidemiology | **Triangulation**: agreement counts when the methods' biases are unrelated |
| [Franklin and Perovic, "Experiment in Physics," *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/physics-experiment/) | rev. 2023 | Philosophy of science | **The experimenters' regress** and Franklin's reply |
| [Collins, *Changing Order: Replication and Induction in Scientific Practice*, Sage](https://press.uchicago.edu/ucp/books/book/chicago/C/bo3623576.html) | 1985 | Sociology of science | Original statement of the experimenters' regress |
| [DeGrave, Janizek and Lee, "AI for Radiographic COVID-19 Detection Selects Shortcuts over Signal," *Nature Machine Intelligence* 3](https://www.nature.com/articles/s42256-021-00338-7) | 2021 | Medical imaging | **Shortcuts**: a score can follow the source of the images and not the disease |
