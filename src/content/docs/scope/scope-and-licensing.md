---
title: "Scope and Licensing"
description: "What is a result's scope, and what decisions does it license? Woodward on domains, Kane on the decision inference, and the regulatory practice of context of use, read for AI systems whose results are relied on elsewhere."
---

This page asks one question: **what is a result's scope, and what decisions does it license?**

A benchmark score is used to decide which model to deploy. An interpretability finding on one model is cited for another. A validated predictor is applied to a new hospital's patients. In each case the result was obtained under conditions, and the use assumes those conditions still hold. This page covers three ideas, from the philosophy of science, [psychometrics](/fields/psychometrics/) and regulation, about that step:

1. **The domain is stated separately from the result.** The domain over which a generalization holds may be specified imprecisely. The generalization itself may not, since vague restrictions built into it leave it without definite content (Woodward, 2000).
2. **The decision inference: a score can be accurate and still not support the decision made with it.** The decision needs evidence of its own (Kane, 2013).
3. **Context of use: a result is licensed for one stated use.** Regulators qualify a biomarker as reliable within a stated context of use, and ask each qualification effort to identify a single one (FDA, 2018). A biomarker qualified for a limited context can later be qualified for an expanded one as evidence accumulates.

In [psychometrics](/fields/psychometrics/), this is a question of *validity for a stated use*: whether acting on a score achieves its purpose without unacceptable harm.

## From a result to its use

**Woodward (2000): the domain is stated separately from the result.** The philosopher James Woodward argued that a generalization and the range of cases it holds over are two things, and that they are held to different standards:

> this sort of imprecision is allowable in the specification of the domain over which an explanatory generalization holds but not acceptable when specifying the generalization itself
>
> — Woodward (2000), "Explanation and Invariance in the Special Sciences," *British Journal for the Philosophy of Science*, p. 235

The domain can be described loosely, because the limits of a result are often not fully known. The result itself cannot be. A result reported as holding subject to prompt sensitivity and possible distribution shift has put its uncertainty inside the claim, where nothing can check it. The same result stated plainly, with its known conditions recorded alongside, can be compared with any new setting it is carried to.

**Kane (2013): a decision is its own inference.** The psychometrician Michael Kane, whose chain of inferences appears on [Validity](/measurement/validity/), ends the chain with a decision:

> The decision inference takes us from a person’s score to a decision about the person
>
> — [Kane (2013), "Validating the Interpretations and Uses of Test Scores," *Journal of Educational Measurement*, p. 11](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000)

The earlier links ask whether the score is right and what it says about the person. The decision link asks something else: whether acting on the score achieves what the action is for. Kane is explicit that this needs its own evidence, that the procedure "achieves its goals without unacceptable negative consequences." A score can pass every earlier test and fail this one. A benchmark built to rank models against each other can rank them correctly, and still give no evidence about which model will do the job it is deployed for. In the vocabulary of validity, this is the consequential side, which Messick tied to the actions taken on scores; whether the result holds in a new population is external validity, the subject of [Transfer and Scope](/transfer/transfer-and-scope/).

The testing standards distinguish two kinds of bad consequence. One can be traced to a flaw in the test, such as an important skill that it leaves out, and counts against the interpretation of the score. The other has a different source. It can still be a reason not to use the test, without showing that the score means something else ([AERA, APA and NCME, 2014, ch. 1](https://www.testingstandards.net/open-access-files.html)).

**Context of use (FDA, 2018): a result is licensed for one stated use.** Drug regulators give the question a practical form for biomarkers. A biomarker is not qualified in general but for a context of use, defined as

> the circumstances under which the drug development tool is to be used in drug development and regulatory review
>
> — [U.S. Food and Drug Administration, *Biomarker Qualification: Evidentiary Framework*](https://www.fda.gov/media/119271/download)

and the guidance asks that "Each biomarker qualification effort should identify a single COU." Outside that context the biomarker is unqualified. Other regulated fields do the same with models. The bank regulators' guidance on model risk warns that a model can be sound and still dangerous:

> Even a fundamentally sound model producing accurate outputs consistent with the design objective of the model may exhibit high model risk if it is misapplied or misused.
>
> — [Board of Governors of the Federal Reserve System, *Supervisory Guidance on Model Risk Management* (SR 11-7)](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf)

<details class="worked-example">
<summary>Objections and replies</summary>

**The endless-list objection to Woodward (2000).** No one can list every condition a result depends on, so stating the domain seems impossible. Woodward's distinction answers it: the domain may be stated imprecisely, because its limits are often unknown, and only the result itself must be precise. A partial, honest list of conditions is still something a new setting can be checked against.

**The slowing-science objection to context of use.** Licensing a result for one use seems to forbid using it for anything new. The FDA's answer is that scope grows with evidence: the guidance allows a sponsor to "qualify a biomarker for a COU that is limited in scope" and to qualify it for an expanded scope as evidence accumulates. The restriction is on using the result beyond its evidence, not on extending the evidence.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"A validated model is valid for any use."** Validation is for a purpose. The model-risk guidance puts it directly: a model producing accurate outputs can still carry high risk "if it is misapplied or misused." The guidance adds that models are simplifications that events can show to be inappropriate, a risk "even more of a concern if a model is used outside the environment for which it was designed."

**"Listing limitations in the paper bounds the result."** A limitations section written as hedges inside the claim does what Woodward warns against. A result is bounded when its conditions are recorded as conditions, separately, in a form a reader can compare with their own setting.

**"An accurate score licenses any decision made with it."** Accuracy is evidence for the earlier links in Kane's chain. The decision link asks whether acting on the score achieves its goal, and that is a separate question with separate evidence.

</details>

## Applications

- **Woodward** asks whether a result's conditions are recorded beside it or folded into hedges inside it.
- **Kane** asks what decision the result is being used for, and what evidence shows that the decision, not just the score, does what it is meant to.
- **Context of use** asks what use the result was validated for, and whether the decision now resting on it is that use.

The examples are hypothetical, except the two from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: a finding used as a safeguard</summary>

Researchers find a direction in a language model's internal activity and show that removing it stops the model from insulting users on 500 English test prompts. A product team removes the direction in its own version of the model and drops its other safeguards against insults.

**Woodward.** The paper says that the finding "may not generalize." That sentence gives the product team nothing to check. The model version, the language, the kind of prompts and the strength of the change, listed beside the result, would let the team compare them with its own case.

**Kane.** The finding is that removing the direction changes the model's answers to those prompts. The decision is to rely on the removal alone. The decision needs its own evidence: what else the removal changes, how often insults still occur in use, and what happens when they do.

**Context of use.** The finding was tested as a claim about how one model works. A safeguard is a different use, and so is the same safeguard in the next version of the model.

</details>

<details class="worked-example">
<summary>Agent evaluation: a simulated lab and a deployment decision</summary>

An agent evaluates three models on a suite of laboratory-automation tasks run in a simulated lab, and a team uses the top score to choose a model to run real instruments.

**Woodward.** The report gives the score with a note that results "may vary with environment." That puts the uncertainty inside the claim. Recording the simulator version, the task set and the tools the agent could call, beside the score, would let the team compare them with the real lab.

**Kane.** The scores may rank the three models correctly in simulation. The decision is which model should run real instruments, and nothing in the evaluation measured what happens when it does: errors with real samples, or the cost of a failed run.

**Context of use.** The score was produced to compare models in simulation. Choosing a model to drive real instruments is a different use, and nothing in the evaluation was validated for it.

</details>

<details class="worked-example">
<summary>AI safety: the same rate and twenty times the harm</summary>

A company tests a new assistant with a small group of users who signed up to try it. In a month they have 20,000 conversations, and reviewers find 20 harmful answers, or 0.1%. The company's limit is 0.2%. The report says that the assistant is safe enough, and the company plans to open it to all of its free users, who would have about 400,000 conversations a month.

**Woodward.** "20 harmful answers in 20,000 conversations" is a precise result. Its domain belongs beside it: one month, and people who signed up to try a new product. Free users are a different group. Some of them will try to get harmful answers, and the rate among them has not been measured.

**Kane.** The rate can be right and the decision can still fail. Suppose that the rate stays at 0.1%. In 400,000 conversations that is 400 harmful answers a month, twenty times as many as before. The company's limit is a rate, so the limit would be met. The people harmed are a number, and the report does not give it.

**Context of use.** The trial was run to find faults before a wider release. During the trial, two reviewers read every conversation that a user reported, and followed up each harmful answer within a day. Two people cannot do that for twenty times as many. The result was obtained with a protection that the release would not have.

The company could open the assistant in stages, starting with 40,000 conversations a month. Each stage would show whether the rate holds for the new users and whether the reviewers can keep up.

</details>

<details class="worked-example">
<summary>History of science: a drug approved for clearing plaques</summary>

People with Alzheimer's disease have deposits in the brain called amyloid plaques. The drug aducanumab clearly reduced them. Whether it helped patients was less clear: of two large trials with the same design, one found a small benefit at the high dose and the other found none. In 2020 the outside experts advising the U.S. Food and Drug Administration (FDA) were asked whether the better trial could serve as the main evidence that the drug works. Ten members voted no and one was uncertain. In 2021 the FDA approved the drug on a different basis, its effect on plaques:

> This reduction in plaques is reasonably likely to result in clinical benefit.
>
> — [U.S. Food and Drug Administration (2021), "FDA's Decision to Approve New Treatment for Alzheimer's Disease"](https://web.archive.org/web/20231030123452/https://www.fda.gov/drugs/news-events-human-drugs/fdas-decision-approve-new-treatment-alzheimers-disease)

**Woodward.** "The drug reduces plaques" is a precise result. Its domain was patients in an early stage of the disease who were known to have plaques. The first label covered everyone with Alzheimer's disease, and it was later narrowed to the early stages.

**Kane.** The measurement of plaques can be accurate and the decision can still fail, because the decision is about memory and daily life. The inference from fewer plaques to a benefit for patients needs its own evidence. Members of the advisory committee wrote that trials had given [no substantial evidence](https://pmc.ncbi.nlm.nih.gov/articles/PMC11694499/) that lowering amyloid predicts a benefit to patients. The FDA held that the step was likely enough, for a serious disease with few treatments.

**Context of use.** The approval was of a kind that allows some uncertainty and asks for more evidence later. The company had to run another trial to show whether patients did better, with a final report due in 2030.

The trial was never finished. In January 2024 the company announced that it would stop selling the drug and end the trial. It had [weighed the cost and the years the trial would take](https://www.ajmc.com/View/Biogen-Abandons-Aducanumab-Pivots-Focus-to-Lecanemab-for-Alzheimer-Disease), had found no partner to help pay for it, and wanted to [spend the money on a newer drug](https://alzforum.org/node/2993026). The FDA's approval had relied on this trial to show whether patients did better, and the reasons given for ending it did not concern whether the drug helps patients.

</details>

<details class="worked-example">
<summary>History of science: a test for schoolchildren, used on immigrants</summary>

In 1905 the psychologists Alfred Binet and Théodore Simon published a set of short tests to identify children in the schools of Paris who needed special classes. Binet limited what the results could be used to say. They described a child's condition at the time, and about the child's future he wrote:

> we do not attempt to establish or prepare a prognosis
>
> — [Binet (1905), "New Methods for the Diagnosis of the Intellectual Level of Subnormals," trans. Kite](https://psychclassics.yorku.ca/Binet/binet1.htm)

In 1913 the American psychologist Henry Goddard had the tests given to immigrants arriving at Ellis Island, most of them adults and many through interpreters. An adult's score was the age of the children who usually passed the same questions. Even by the more lenient of his two rules, about 40% were classed as "feeble-minded," the term then used for intellectual disability. In [his report](https://gwern.net/doc/iq/1917-goddard.pdf) Goddard noted that many of them had never held a pen or a pencil. He thought that a poor environment was a likelier cause than heredity. He still concluded that immigrants could be tested "with considerable degree of accuracy."

**Woodward.** Binet's results were about children in Paris schools. Adults from other countries, tested in translation, were outside that domain, and nothing in the original work showed that the scores meant the same for them.

**Kane.** One inference runs from the answers to intelligence. It assumes that everyone tested had a similar chance to learn what the questions asked for, and Goddard's own remark about pens is evidence against it. A second inference runs from the score to a decision about who may enter a country. It would need support of its own, even if the first inference held.

**Context of use.** The tests had been developed for one use, placing children in classes that might help them. Deciding whom to turn away was a different use with a different cost of error.

Goddard reported that the number of people deported as "feeble-minded" rose by about 350% in 1913 and 570% in 1914, compared with the five years before. He credited doctors who believed that mental tests could detect the condition.

</details>

## In current practice

Six regulated fields tie a result to a stated use and say what happens when the use is exceeded.

| Regime | What it bounds | When the bound is exceeded |
|---|---|---|
| Biomarker qualification ([FDA](https://www.fda.gov/media/119271/download)) | An assay, for one stated context of use | Unqualified outside it |
| Bank model risk ([SR 11-7](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf)) | A model, for a stated purpose | Use suspended or restricted |
| Operational design domain (automated driving) | A driving system, for stated road and weather conditions | Control handed back to the driver |
| Applicability domain (predictive chemistry) | A model, for inputs like those it was built on | Prediction not accepted |
| Model credibility (ASME V&V 40, medical devices) | A simulation, for a stated question | Credibility reassessed |
| Conformity assessment (metrology, [JCGM 106](https://www.bipm.org/documents/20126/2071204/JCGM_106_2012_E.pdf)) | A pass or fail decision on a measurement | The risk of a wrong decision is stated |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| Result reported with caveats inside the claim | An unbounded result | "The result may vary; no conditions are recorded." |
| Conditions recorded beside the result | A declared domain | "The result holds under conditions C1 to Cn, recorded separately." |
| Score accurate, decision not evaluated | Support for the score, not the decision | "The model ranked first; whether deploying it achieves the goal was not tested." |
| Decision evaluated against its goal | Support for the decision | "Deployment achieved its goal in setting S, with outcome O." |
| Result validated for one use and applied to another | Use beyond scope | "Validated for U1; the present decision is U2." |

## Limitations

The regulatory regimes were built for measurements and models with long validation histories, and none was designed for evaluations of general-purpose AI systems. Kane wrote for educational and psychological tests, where decisions are made about people; applying the decision inference to the choice of a model is an extension.

## Open question

**How should the limits of a result be stated when no one knows them all?** Woodward allows the domain to be stated imprecisely. A decision may still need to know whether one particular case falls inside it.

*In AI safety:* a general-purpose model is put to uses that its evaluators did not think of. Can a result about it be licensed for one stated use, as a biomarker is, when the uses cannot be listed in advance?

---

## Textbook chapters

Woodward, *Making Things Happen: A Theory of Causal Explanation* (Oxford University Press, 2003), develops the account of invariance and its domain that the 2000 paper introduces.

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Woodward, "Explanation and Invariance in the Special Sciences," *British Journal for the Philosophy of Science* 51(2)](https://www.journals.uchicago.edu/doi/10.1093/bjps/51.2.197) | 2000 | Philosophy of science | **Domain stated separately**: imprecision allowed in the domain, not in the generalization |
| [U.S. Food and Drug Administration, *Biomarker Qualification: Evidentiary Framework* (draft guidance)](https://www.fda.gov/media/119271/download) | 2018 | Regulatory science | **Context of use**: a biomarker is qualified for one stated use |
| [Board of Governors of the Federal Reserve System and Office of the Comptroller of the Currency, *Supervisory Guidance on Model Risk Management* (SR 11-7)](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf) | 2011 | Financial regulation | **Model risk from misuse**: a sound model used outside its design is a risk |
| Joint Committee for Guides in Metrology, *The Role of Measurement Uncertainty in Conformity Assessment* (JCGM 106) | 2012 | Metrology | Decision rules stated separately from the measurement |
| Automated Vehicle Safety Consortium, *Best Practice for Describing an Operational Design Domain* (AVSC00002202004) | 2020 | Automotive engineering | The conditions a driving system is designed for |
| Langevin et al., "Impact of Applicability Domains to Generative Artificial Intelligence," *ACS Omega* | 2023 | Computational chemistry | Predictions accepted only within a model's applicability domain |
| Morrison et al., "Assessing Computational Model Credibility Using a Risk-Based Framework," *ASAIO Journal* | 2019 | Medical devices | Model credibility assessed for a stated question of interest |
| [Kane, "Validating the Interpretations and Uses of Test Scores," *Journal of Educational Measurement* 50(1)](https://onlinelibrary.wiley.com/doi/10.1111/jedm.12000) | 2013 | Psychometrics | **The decision inference**: a decision needs evidence that it achieves its goal |
| [U.S. Food and Drug Administration, "FDA's Decision to Approve New Treatment for Alzheimer's Disease"](https://web.archive.org/web/20231030123452/https://www.fda.gov/drugs/news-events-human-drugs/fdas-decision-approve-new-treatment-alzheimers-disease) | 2021 | Regulatory science | **Accelerated approval**: a decision based on a measure expected to predict a benefit |
| [Alexander et al., "Revisiting FDA Approval of Aducanumab," *New England Journal of Medicine* 385(9)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11694499/) | 2021 | Medicine | The case against that decision, by members of the advisory committee |
| [Binet, "New Methods for the Diagnosis of the Intellectual Level of Subnormals," trans. Kite](https://psychclassics.yorku.ca/Binet/binet1.htm) | 1905 | Psychology | **A stated use**: a child's present condition, with no prognosis |
| [Goddard, "Mental Tests and the Immigrant," *Journal of Delinquency* 2(5)](https://gwern.net/doc/iq/1917-goddard.pdf) | 1917 | Psychology | **A new use**: the same tests applied to adults arriving from other countries |
