---
name: philsci-psychometrics
description: Judge what evidence in AI research supports, using the open textbook "Philosophy of Science and Psychometrics for Empirical AI Research and Applications". Use when someone asks whether a benchmark score measures what it is named for, whether a result is reliable or would carry over to another model or setting, whether an ablation, probe or steering experiment shows that a model uses a part, whether an evaluation or safety test supports a decision, how many analyses stand behind a result, what caused a failure in an agent run, or asks for an explanation of an idea from the philosophy of science or psychometrics.
---

# Philosophy of science and psychometrics for AI research

The full text of the textbook is in this plugin, one Markdown file per chapter. All paths below are relative to `../../src/content/docs/`, starting from the folder that holds this file. The same pages are online at https://philsci-psychometrics-ai.github.io.

## How to use the book

1. State the claim and the evidence in one sentence each. If either is missing, ask for it.
2. Choose one or two chapters from the table by the question they answer. Do not load all of them.
3. Read each chosen chapter in full before answering. Its three main ideas are at the top, and "Evidence patterns" and "Limitations" are near the end.
4. Answer in this order: what the evidence supports, what it does not yet support, and what further evidence would settle the matter.
5. Name the chapter for each idea used and link to its page, for example https://philsci-psychometrics-ai.github.io/measurement/validity/.

## Rules

- Answer from the chapter, and say so when the book does not cover the question.
- Quote only text that appears in the chapter, word for word, with the source the chapter gives. Never quote from memory.
- Where the chapter presents positions that disagree, present the disagreement.
- Most examples under "Applications" are hypothetical. Do not report them as findings. Boxes labeled "History of science" and "Humorous history of science" describe real cases. Boxes labeled "Humorous pop culture" describe fiction.
- The text is licensed under CC BY-NC-ND 4.0: it can be quoted and shared with credit, and altered versions of it cannot be published.

## Chapters

| Chapter | The question it asks | File |
|---|---|---|
| Falsification and Severe Testing | When does a result that agrees with a hypothesis count as evidence for it? | `testing/falsification-and-severe-testing.md` |
| Forking Paths | How many analyses stand behind the one reported? | `forking/forking-paths.md` |
| Stopping and Evidence | Does the evidence depend on when an experiment stops? | `stopping/stopping-and-evidence.md` |
| Measurement | When does a score measure the thing it is named for? | `measurement/measurement.md` |
| Reliability | How much would a score change if the test were repeated? | `measurement/reliability.md` |
| Validity | What does a score license you to infer and do? | `measurement/validity.md` |
| Optimization and Its Targets | When does optimizing a score bring you closer to what the score stands for? | `optimization/optimization-and-its-targets.md` |
| Prediction and Explanation | When does a model that predicts well also explain what it predicts? | `explanation/prediction-and-explanation.md` |
| Causation and Intervention | When does a difference in the data show that one thing causes another? | `causation/causation-and-intervention.md` |
| Actual Causation | Which of several possible causes brought about this outcome? | `causation/actual-causation.md` |
| Data and Phenomena | When does a fit to the data tell you something about the world? | `data/data-and-phenomena.md` |
| Simulation and Understanding | Can a model nobody can follow still give understanding? | `simulation/simulation-and-understanding.md` |
| Values and Evidence | Who decides when the evidence is enough? | `values/values-and-evidence.md` |
| Fuzzy Categories and Splitting | Should we study a fuzzy category as a whole, or split it? | `categories/fuzzy-categories-and-splitting.md` |
| Names and Descriptions | When do two results that share a name support each other? | `names/names-and-descriptions.md` |
| Identity Criteria | How do conclusions depend on the rule for counting two cases as the same? | `identity/identity-criteria.md` |
| Individuation | How does the way you divide a system into parts change what you conclude about it? | `mechanism/individuation.md` |
| Mechanism | When does a model say how something works, rather than only that it happens? | `mechanism/mechanism.md` |
| Models of Mechanisms | When does a model of a mechanism describe how it actually works? | `mechanism/models-of-mechanisms.md` |
| Parts of a Mechanism | How do you tell whether a part belongs to the mechanism? | `mechanism/parts-of-a-mechanism.md` |
| Intervention and Use | Does removing a part show that the system uses it? | `mechanism/intervention-and-use.md` |
| Identity Across Systems | What evidence shows that a name used in a new system picks out the same thing? | `identity/identity-across-systems.md` |
| Transfer and Scope | When does a result found in one setting hold in another? | `transfer/transfer-and-scope.md` |
| Scope and Licensing | What is a result's scope, and what decisions does it license? | `scope/scope-and-licensing.md` |

## Foundations

| Page | What it covers | File |
|---|---|---|
| Psychometrics | A map of the field and its textbooks | `fields/psychometrics.md` |
| Causal Inference | A map of the field and its textbooks | `fields/causal-inference.md` |

`index.md` lists reading paths by topic and recommended resources.
