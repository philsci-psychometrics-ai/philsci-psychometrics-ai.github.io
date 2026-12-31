---
title: Philosophy of Science and Psychometrics for Empirical AI Research and Applications
description: How to draw conclusions from evidence and act on them. An open textbook.
head:
  - tag: title
    content: Philosophy of Science and Psychometrics for Empirical AI Research and Applications
---

This textbook examines how to draw conclusions from evidence in AI research, and how to act on them. It teaches the core ideas from two fields, the philosophy of science and psychometrics, and applies them to AI evaluation, AI safety and interpretability.

The **philosophy of science** studies how science works: what makes an experiment a real test of an idea, how explaining an outcome differs from predicting it, and when there is good reason to believe in something that cannot be observed directly. Many of its best examples come from the history of science. One case in this textbook is the thermometer: scientists had to decide which thermometers were accurate before they had a settled account of what temperature was.

**Psychometrics** studies how to measure things that cannot be observed directly, such as reading ability, intelligence or personality. A reading test records only which questions a student answered correctly. Before its scores are used to decide who passes, there should be evidence that they reflect reading ability, and not mainly something else, such as whether the student already knew the topic.

AI research and its applications face the problems that both fields study. A model's reasoning ability or honesty is inferred from what the model does, and the results of benchmarks and safety tests inform decisions about which models to release. In each chapter we take one question and ask what the evidence supports and what can be done with it. We also draw on a third field, causal inference, for much of what we say about causes and about carrying a result to a new setting.

To make the concepts we are teaching more memorable, many chapters include examples such as:

- **History of science:** [two planets that no one had seen](/testing/falsification-and-severe-testing/#neptune-vulcan), [eighteen genes for depression](/forking/forking-paths/#eighteen-genes)
- **Humorous history of science:** [a suspected enemy submarine later identified as herring flatulence](/names/names-and-descriptions/#herring), [the Donkey Kong transistor](/mechanism/intervention-and-use/#donkey-kong)
- **Humorous pop culture:** [*Futurama*'s missing link that is always missing](/testing/falsification-and-severe-testing/#missing-link), [*It's Always Sunny*'s trial over a bowl of cereal](/causation/actual-causation/#cereal-defense)

For background and further study, we recommend the following resources, [described below](#recommended-resources):

- **Philosophy of science:** the [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/), [Craver](https://philosophy.washu.edu/people/carl-f-craver) and [Darden](https://philosophy.umd.edu/directory/lindley-darden)'s [*In Search of Mechanisms*](https://openlibrary.org/isbn/9780226039794) textbook (paid)
- **Psychometrics and LLM evaluation:** [Truong](https://ai.stanford.edu/~sttruong/) and [Koyejo](https://cs.stanford.edu/~sanmi/)'s [*AI Measurement Science*](https://aimslab.stanford.edu/textbook/) textbook (free)
- **AI safety:** [BlueDot Impact](https://bluedot.org/)'s [Technical AI Safety course](https://bluedot.org/courses/technical-ai-safety)
- **Mechanistic interpretability:** [*Learn Mechanistic Interpretability*](https://learnmechinterp.com/), [ARENA](https://learn.arena.education/)

In the repository, we additionally include a [Claude Code plugin](/claude-code-plugin/) for applying the textbook's ideas to your own experiments, evaluations and papers.

### How do we learn about the world from data and experiments?

The chapters are grouped under five questions, each studied in different fields:

- **Evidence** *(philosophy of science, statistics, psychometrics)*: could the test have failed, and does the score measure what it is named for?
- **Explanation** *(philosophy of science)*: why does the outcome occur, and what does explaining it add to predicting it?
- **Objects of Study** *(philosophy of science and language, medicine)*: what is being studied, and when do two studies study the same thing?
- **Mechanism** *(philosophy of science, causal inference)*: what parts and activities produce the outcome?
- **Transfer** *(causal inference, psychometrics)*: when does a finding in one system or setting hold in another?

No other single textbook covers all five questions, and answering them requires methods spread across many fields. Current research in machine learning often spans several of these questions: AI evaluations commonly address **evidence**, through measurement and validity, whereas mechanistic interpretability commonly addresses **mechanism** and **explanation**. Every experiment raises questions of **evidence**, but **transfer** is less often tested.

AI systems are now used throughout the scientific research process, from proposing hypotheses to interpreting results, which makes research methodology increasingly important.

Each chapter introduces three key ideas that address its question, quotes primary sources or the Stanford Encyclopedia of Philosophy, and applies the ideas to worked examples from fields such as AI evaluation, AI safety, interpretability, machine learning and science. Together, the chapters give the fields above a common vocabulary for empirical research methodology.

**Reading paths**

The chapters below can be read in any order. For a particular topic, start here:

- **Benchmarks and leaderboards:** [Measurement](/measurement/measurement/) → [Reliability](/measurement/reliability/) → [Validity](/measurement/validity/) → [Optimization and Its Targets](/optimization/optimization-and-its-targets/)
- **Experiments run and reported by an agent:** [Falsification and Severe Testing](/testing/falsification-and-severe-testing/) → [Forking Paths](/forking/forking-paths/) → [Stopping and Evidence](/stopping/stopping-and-evidence/)
- **How a model works:** [Individuation](/mechanism/individuation/) → [Mechanism](/mechanism/mechanism/) → [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/) → [Intervention and Use](/mechanism/intervention-and-use/)
- **Why a system did what it did in one case:** [Causation and Intervention](/causation/causation-and-intervention/) → [Actual Causation](/causation/actual-causation/) → [Intervention and Use](/mechanism/intervention-and-use/)
- **Whether two studies found the same thing:** [Fuzzy Categories and Splitting](/categories/fuzzy-categories-and-splitting/) → [Names and Descriptions](/names/names-and-descriptions/) → [Identity Criteria](/identity/identity-criteria/)
- **A result carried to a new model or dataset:** [Identity Across Systems](/identity/identity-across-systems/) → [Transfer and Scope](/transfer/transfer-and-scope/) → [Scope and Licensing](/scope/scope-and-licensing/)

**Part 1: Evidence**

| # | Page | The question it asks |
|---|---|---|
| 1 | [Falsification and Severe Testing](/testing/falsification-and-severe-testing/) | When does a result that agrees with a hypothesis count as evidence for it? |
| 2 | [Forking Paths](/forking/forking-paths/) | How many analyses stand behind the one reported? |
| 3 | [Stopping and Evidence](/stopping/stopping-and-evidence/) | Does the evidence depend on when an experiment stops? |
| 4 | [Measurement](/measurement/measurement/) | When does a score measure the thing it is named for? |
| 5 | [Reliability](/measurement/reliability/) | How much would a score change if the test were repeated? |
| 6 | [Validity](/measurement/validity/) | What does a score license you to infer and do? |
| 7 | [Optimization and Its Targets](/optimization/optimization-and-its-targets/) | When does optimizing a score bring you closer to what the score stands for? |

**Part 2: Explanation**

| # | Page | The question it asks |
|---|---|---|
| 8 | [Prediction and Explanation](/explanation/prediction-and-explanation/) | When does a model that predicts well also explain what it predicts? |
| 9 | [Causation and Intervention](/causation/causation-and-intervention/) | When does a difference in the data show that one thing causes another? |
| 10 | [Actual Causation](/causation/actual-causation/) | Which of several possible causes brought about this outcome? |
| 11 | [Data and Phenomena](/data/data-and-phenomena/) | When does a fit to the data tell you something about the world? |
| 12 | [Simulation and Understanding](/simulation/simulation-and-understanding/) | Can a model nobody can follow still give understanding? |
| 13 | [Values and Evidence](/values/values-and-evidence/) | Who decides when the evidence is enough? |

**Part 3: Objects of Study**

| # | Page | The question it asks |
|---|---|---|
| 14 | [Fuzzy Categories and Splitting](/categories/fuzzy-categories-and-splitting/) | Should we study a fuzzy category as a whole, or split it? |
| 15 | [Names and Descriptions](/names/names-and-descriptions/) | When do two results that share a name support each other? |
| 16 | [Identity Criteria](/identity/identity-criteria/) | How do conclusions depend on the rule for counting two cases as the same? |
| 17 | [Individuation](/mechanism/individuation/) | How does the way you divide a system into parts change what you conclude about it? |

**Part 4: Mechanism**

| # | Page | The question it asks |
|---|---|---|
| 18 | [Mechanism](/mechanism/mechanism/) | When does a model say how something works, rather than only that it happens? |
| 19 | [Models of Mechanisms](/mechanism/models-of-mechanisms/) | When does a model of a mechanism describe how it actually works? |
| 20 | [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/) | How do you tell whether a part belongs to the mechanism? |
| 21 | [Intervention and Use](/mechanism/intervention-and-use/) | Does removing a part show that the system uses it? |

**Part 5: Transfer**

| # | Page | The question it asks |
|---|---|---|
| 22 | [Identity Across Systems](/identity/identity-across-systems/) | What evidence shows that a name used in a new system picks out the same thing? |
| 23 | [Transfer and Scope](/transfer/transfer-and-scope/) | When does a result found in one setting hold in another? |
| 24 | [Scope and Licensing](/scope/scope-and-licensing/) | What is a result's scope, and what decisions does it license? |

**Foundations**

Beyond the philosophy of science, the chapters rely on two additional foundations: psychometrics and causal inference. Each page maps its field and the textbooks available.

| Page | What it maps |
|---|---|
| [Psychometrics](/fields/psychometrics/) | Reliability, item response theory, factor analysis and validity, and which textbook teaches it |
| [Causal Inference](/fields/causal-inference/) | The kinds of causal question, what each assumes, and which textbook teaches it |

<span id="recommended-resources"></span>**Recommended resources**

- **Mechanistic interpretability:** [*Learn Mechanistic Interpretability*](https://learnmechinterp.com/), a free textbook and course on the methods and findings of the field, and [ARENA](https://learn.arena.education/), a free course with coding exercises
- **LLM evaluation and psychometrics:** Truong and Koyejo's [*AI Measurement Science*](https://aimslab.stanford.edu/textbook/) (2026), free online, for the mathematics and code of measuring AI systems, including item response models, reliability and adaptive testing
- **AI safety:** [BlueDot Impact](https://bluedot.org/)'s [Technical AI Safety course](https://bluedot.org/courses/technical-ai-safety), a free online course in small groups
- **Philosophy of science:** the [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/), free online, with articles by specialists on many of the positions covered in the chapters, and Craver and Darden's [*In Search of Mechanisms*](https://openlibrary.org/isbn/9780226039794) (2013), an introduction to how scientists discover mechanisms, by two of the philosophers known as the new mechanists

**Limitations**

The chapters cover the standard positions in each debate, but do not constitute a complete survey of the literature.

**Sources and quotations**

Quotations are verified against their source text using the [`citations`](https://reproducible.science/tools/citations/) CLI tool from the [Reproducible Science](https://reproducible.science) toolkit, with records in the repository's claims folder. The DOIs in the chapters' source tables were checked against the Crossref and DataCite registries.

**Use of AI tools**

Claude Code (Anthropic) was used for assembling sources, extracting quotations and drafting text. Perplexity (Perplexity AI) was used for literature search and review of drafts. The author wrote, edited and revised the text and takes full responsibility for the work.

**Origin**

This textbook is adapted from [*AI for Science × Philosophy of Science*](https://ai4science-philsci.github.io) (2026) for AI safety, LLM evaluation and mechanistic interpretability, with additional chapters on categories, names, individuation and actual causation.

**Citation**

Tower, E. (2026). *Philosophy of Science and Psychometrics for Empirical AI Research and Applications*. Zenodo. https://zenodo.org/records/25825732

```bibtex
@book{tower2026philscipsych,
  author    = {Tower, Elliot},
  title     = {Philosophy of Science and Psychometrics for Empirical AI Research and Applications},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25825732},
  url       = {https://philsci-psychometrics-ai.github.io}
}
```

**License**

The text is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), and the site's code under the MIT License. Quoted passages remain under their authors' copyright.

**Contact:** Questions and discussion are welcome through [issues on GitHub](https://github.com/philsci-psychometrics-ai/philsci-psychometrics-ai.github.io/issues) or personal communication with the author ([elliot@elliottower.ai](mailto:elliot@elliottower.ai)).
