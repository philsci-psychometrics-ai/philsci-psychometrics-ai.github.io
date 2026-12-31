---
title: "Identity Criteria"
description: "How do conclusions depend on the rule for counting two cases as the same? The Will Rogers phenomenon, four rules of sameness in psychiatric classification, and agreement statistics that hide whether two rules nest or cross, for AI systems that count cases under inherited rules."
---

This page asks one question: **how do conclusions depend on the rule for counting two cases as the same?**

AI systems for science count cases: how many cells are of one type, how many patients have the disease, how many samples carry the variant. Every count rests on a rule for when two cases count as the same, and the rule is usually inherited with the data. This page covers three ideas, drawn from cases in medicine and psychiatry, about what changes when the rule does:

1. **The Will Rogers phenomenon: changing the rule moves the numbers while nothing in the world changes.** Reclassify the same patients under a new rule and the outcome rate in each class moves, with no patient's course altered (Feinstein, 1985; Sormani, 2008).
2. **Sameness under one kind of rule does not carry to another.** Two classification rules can sort the same patients by different relations of sameness. Evidence gathered under one rule bears on another only through an argument that the two pick out the same patients.
3. **An agreement statistic hides whether two rules nest or cross.** The same agreement coefficient arises when one rule's positive class sits inside the other's and when each rule identifies cases the other does not; the cross-classification table shows which, and the coefficient does not.

In [psychometrics](/fields/psychometrics/), this is a question of *score comparability*: whether results counted under two rules can be compared.

## From one rule to another

**Feinstein (1985) and Sormani (2008): changing the rule moves the numbers while nothing in the world changes.** The clinical epidemiologist Alvan Feinstein and colleagues compared lung-cancer cohorts treated before and after new imaging came into use. The new imaging found metastases the old had missed, so patients once staged as "good" were moved to "bad." Those patients had a worse prognosis than the rest of the good stage and a better one than the rest of the bad stage, so survival rose in both stages with no patient's outcome changed. They named it after Will Rogers's remark that the Okies who left Oklahoma for California raised the average intelligence of both states.

The biostatistician Maria Pia Sormani and colleagues found the same effect from a change of diagnostic rule alone. Applied to one cohort of 309 patients a year after a first attack, the older Poser criteria diagnosed 16% with multiple sclerosis and the 2001 McDonald criteria 44%. The share of the diagnosed group reaching moderate disability fell from 46% to 27%, though no patient's course had changed:

> The use of different diagnostic criteria may generate spurious improvements in the medium-term prognosis of MS.
>
> — [Sormani et al. (2008), "Will Rogers phenomenon in multiple sclerosis," *Annals of Neurology*](https://onlinelibrary.wiley.com/doi/10.1002/ana.21464)

A rate is a property of a class, and the class is made by the rule.

**Spitzer (1980) to Borsboom (2017): sameness under one kind of rule does not carry to another.** Psychiatric classification has four research programs, and each counts two patients as having the same disorder by a different relation. The DSM, from its third edition, whose task force Robert Spitzer chaired, counts membership in a stated symptom set, chosen so that clinicians could agree on a diagnosis without agreeing on its cause. The rule admits many ways to qualify. The psychiatrist Mark Zimmerman and colleagues counted them for major depression:

> Altogether, there are 227 different ways to meet the symptom criteria for MDD, and it is possible for 2 patients diagnosed with MDD to have no symptoms in common.
>
> — [Zimmerman et al. (2015), "How many different ways do patients meet the diagnostic criteria for major depressive disorder?," *Comprehensive Psychiatry*](https://linkinghub.elsevier.com/retrieve/pii/S0010440X14002442)

The other three programs sort by other relations. The National Institute of Mental Health's Research Domain Criteria treat mental illnesses as brain disorders, so two patients are alike when the same circuit is impaired. The Hierarchical Taxonomy of Psychopathology builds syndromes from how symptoms covary, so two patients are alike by their position in that structure. On Denny Borsboom's network theory, a disorder is a stable state of a symptom network, so two patients are alike when their symptoms hold each other in the same state. Two patients who meet the DSM rule and share no symptom are one disorder under the first relation and, on the network reading, two. Evidence gathered under one relation bears on another only through an argument that the two pick out the same patients, and that argument is rarely made.

**Guerra (2026) and Goyal (2025): an agreement statistic hides whether two rules nest or cross.** When two rules are applied to one population, the result is a two-by-two table: cases both accept, cases each accepts alone, and cases neither accepts. Studies usually print a summary instead. The Italian multiple sclerosis register applied a neurologists' label and an algorithmic definition of secondary progression to 20,306 patients and reported an overall accuracy of 91.1%. The study also printed its table:

| | Algorithm: yes | Algorithm: no |
|---|---|---|
| Neurologists: yes | 326 | 540 |
| Neurologists: no | 1,277 | 18,163 |

The 91.1% is carried by the 18,163 patients both definitions leave alone. Of the 2,143 patients either one identifies, only 326, about one in seven, are identified by both. The definitions cross: each picks out hundreds the other does not. Where the table is not printed, the coefficient cannot recover it. The endocrinologist Alpesh Goyal and colleagues compared eleven criteria for gestational diabetes on one cohort, 55 pairs in all, and reported each pair as a kappa and a disagreement rate, with no cross-classification table. Two pairs can share a kappa while one nests and the other crosses, and whether a new criterion only adds cases or also drops them is what a clinic changing criteria needs to know.

<details class="worked-example">
<summary>Objections and replies</summary>

**Robins and Guze (1970): one rule is the right one.** One rule is the right one, and research finds it. Eli Robins and Samuel Guze proposed five validators for a psychiatric diagnosis, from clinical description to family study, and the psychiatrist Kenneth Kendler reads the history since as epistemic iteration: each revision tested against the validators, spiraling toward the true disorder. The reply is Kendler's own condition, that modest shifts among validators slow the iteration and large shifts make cumulative progress difficult:

> It will not work if our nosologic revisions reflect largely a power struggle between different branches of psychiatry, each with its own essentialist views of the true nature of mental illness
>
> — [Kendler (2009), "An historical framework for psychiatric nosology," *Psychological Medicine*](https://www.cambridge.org/core/product/identifier/S0033291709005753/type/journal_article)

The four programs apply different validators, so on his account cumulative progress across the programs is difficult.

**"This is inter-rater reliability under another name."** Inter-rater reliability concerns raters applying one rule. Two raters can agree perfectly on who meets the DSM rule, and two others perfectly on who meets a circuit rule, while the two rules sort the patients differently. A rule can be reliable and still cross another.

</details>

<details class="worked-example">
<summary>Misreadings</summary>

**"A high agreement figure means the two rules agree on who is a case."** In the registry comparison, accuracy is 91.1% and the two definitions share 326 of the 2,143 patients either identifies. Percent agreement is dominated by the cases both rules reject. Kappa, which allows for agreement by chance, is about 0.22 for the same table, and that figure still does not show whether the rules nest or cross.

**"A criterion change is a refinement."** A refinement only splits classes: every case the new rule accepts, the old rule accepted. The registry's algorithm accepted 1,277 patients the neurologists did not and missed 540 they accepted. The rules cross, and a result found under one does not carry to the other by subsetting.

**"The rates changed, so the patients changed."** In the multiple sclerosis cohort the same 309 patients were classified twice. The disability rate fell from 46% to 27% because the rule moved patients between classes.

**"The DSM rule is one way of being ill."** It admits 227 ways to qualify for major depression, and two patients can share the diagnosis and no symptom.

</details>

## Applications

- **Feinstein and Sormani** ask, when a label set or a diagnostic threshold is revised, whether the change in the reported rate reflects the cases or the rule, and whether the earlier figures were recomputed under the new rule before being compared.
- **The four programs** ask, when a model is trained on cases labeled under one rule and evaluated on cases labeled under another, what argument shows the two rules pick out the same cases.
- **Guerra and Goyal** ask, when two labelers, two taxonomies or two models are compared by an agreement coefficient, for the table behind it: how many cases each accepts alone.

The author's framework [Mechanistic Views](https://mechanistic-views.github.io/mechanistic-views/) applies the same question to neural networks: what a researcher takes a mechanism to be determines when two descriptions pick out the same one.

The examples are hypothetical, except the one from the history of science.

<details class="worked-example">
<summary>Mechanistic interpretability: how alike two features have to be</summary>

A team breaks a language model's activity into features twice, from two random starts, and asks how many features the two sets share. Each pair of features gets a similarity from 0 to 1. Counting a pair as the same feature at 0.7 or above, 62% of the features are shared. At 0.9 or above, 31% are. One report says that most features are found again, and another says that most are not.

**Feinstein and Sormani.** Neither set of features changed between the two reports. The rule for calling two features the same changed, and the share fell by half.

**Two rules of sameness.** Similarity here compares directions in the model's activity. A second rule could count two features as the same when they are active on the same passages. Two features can point in similar directions and respond to different text, so evidence under the first rule does not settle the second.

**Agreement statistics.** Suppose that both rules give 60%. They may be picking out the same features, or each may accept many that the other rejects. The two percentages cannot show which. A table of the pairs that both rules accept, and that only one accepts, can.

The team could report the share at several cutoffs and say which rule it used. A comparison with another team's result needs the same rule and the same cutoff.

**In published work.** [Paulo and Belrose (2025)](https://arxiv.org/abs/2501.16615) count two features as shared when their similarity is at least 0.7 by two separate measures, and find that 30% are shared in one large set.

</details>

<details class="worked-example">
<summary>Agent evaluation: a stricter rule for a solved task</summary>

A benchmark counts a coding task as solved when the tests pass. A new version also requires that the agent leave unrelated files unchanged. The evaluators apply both rules to the same recorded runs. The share of solved tasks falls from 60% to 45%.

**Feinstein and Sormani.** No run changed. Suppose the runs that moved from solved to failed are worse than the other solved runs and better than the other failed ones. The average quality of the solved runs then rises, and so does the average quality of the failed runs. A comparison of last year's agent under the old rule with this year's under the new one would mix the change in the rule with any change in the agents.

**The four programs.** Passing the tests and being acceptable to an engineer are different ways for two runs to count as the same. Evidence gathered under the first applies to the second only with an argument that the two pick out the same runs.

**Guerra and Goyal.** On a harder benchmark, two graders judge 1,000 runs and agree on 90% of them. The table shows 50 runs that both call solved, 50 that only the first does, 50 that only the second does, and 850 that neither does. Of the 150 runs that either grader calls solved, they agree on 50. The 90% comes mostly from the failures.

Testing programs meet this problem whenever a test is revised. They answer it by linking the two versions, for instance by giving both to the same people, before any years are compared. Equating, the strictest form of linking, requires both versions to measure the same construct with similar reliability ([AERA, APA and NCME, 2014, ch. 5](https://www.testingstandards.net/open-access-files.html)). A rule that adds a new requirement may not meet that condition.

</details>

<details class="worked-example">
<summary>AI safety: how many weaknesses were found?</summary>

Last year testers listed 120 different attacks that worked on a model. They counted two attacks as the same only if the wording was the same. This year, on a new model, they count two attacks as the same if they use the same trick, such as pretending to be a doctor, and they list 30. The report says that the number of weaknesses fell from 120 to 30.

**Feinstein and Sormani.** The rule changed along with the model. Sorted by trick, last year's 120 attacks make 20. Under one rule for both years, the number rose from 20 to 30.

**The four programs.** The engineers count in a third way: two attacks are the same if one repair stops both. "Same wording," "same trick" and "same repair" are three relations of sameness. The number of tricks tells the engineers how many repairs they need only if there is an argument that tricks and repairs match.

**Guerra and Goyal.** Two of the rules nest. Attacks with the same wording always use the same trick, so last year's list could be converted by merging. The rules for trick and repair can cross, since one trick may need several repairs and one repair may stop several tricks. To compare those two rules, take last year's attacks two at a time and ask whether each rule calls the pair the same. The rules agree on 94% of all pairs, because most pairs are different under both. Of the 500 pairs that either rule calls the same, they agree on only 100.

Counting both years under all three rules, with the same testing effort in each, would show what changed in the model.

</details>

<details class="worked-example">
<summary>Science: an agent pooling cell-type labels from two atlases</summary>

An agent is asked how common a rare cell type is across tissues. It pools two single-cell datasets, each annotated by a different laboratory with its own clustering and marker rules, matches the labels by name, and reports a prevalence with a confidence interval.

**Feinstein and Sormani.** The second laboratory's rule assigns borderline cells to the rare type that the first laboratory's rule leaves in a neighboring type. The reported prevalence is a property of the mixed rule, and the two datasets' rates were never comparable before pooling.

**The four programs.** One laboratory defines the type by marker genes, the other by position in a clustering of expression profiles. Those are different relations of sameness, and a cell can satisfy one and not the other. Matching the labels by name assumes the relations coincide; nothing in the report tests it.

**Guerra and Goyal.** If both rules were applied to one dataset, the agent could print the table: cells both rules call the rare type, cells each calls it alone. A single agreement figure over all cells would be carried by the common cells that are not the rare type, and would not show whether the two rules nest or cross on the type in question.

</details>

<details class="worked-example">
<summary>History of science: immigrants and literacy in 48 states</summary>

In the United States in 1930, states with more immigrants had fewer people who could not read and write. It would be easy to conclude that immigrants were more literate than other residents. The sociologist W. S. Robinson had the census counts for individuals, and they showed the opposite: 9.9% of immigrants could not read and write, compared with 3.1% of people born in the country ([Robinson, 1950](https://www.stats.uwo.ca/faculty/aim/2015/9938/articles/Robinson1950AmericanSociologicalReview.pdf)). Immigrants tended to live in states where the residents born in the country were relatively literate. The statistician David Freedman described the mistake:

> The ecological fallacy consists in thinking that relationships observed for groups necessarily hold for individuals
>
> — [Freedman (1999), "Ecological Inference and the Ecological Fallacy"](https://www.stat.berkeley.edu/~census/549.pdf)

**Feinstein and Sormani.** In the Will Rogers phenomenon, moving people from one group to another changes the average of each group, though no person has changed. Here no one is moved, and both sets of figures are correct. The two cases share a lesson about rates. A literacy rate is a property of a state, and it does not describe any person who lives there.

**Two rules of sameness.** One analysis counts states and the other counts people. A result from the first bears on the second only with an argument that the pattern is the same at both levels, and in 1930 it was not.

**What a single number hides.** A correlation across 48 states does not show who in each state could read. The table of individuals does, as a cross-classification table shows which patients two rules disagree about.

The same mistake can be made with language models. Models that express more confidence on average may also be right more often on average. It does not follow that one model is right more often when it expresses more confidence. The first fact helps in choosing a model. Deciding which of its answers to trust requires the second, measured within that model.

</details>

## In current practice

| Idea | Where practitioners already do it | What it doesn't cover |
|---|---|---|
| A rule change moves the rates | Trials that forbid historical controls across a criterion change, and reports that restate earlier cohorts under the current rule | Changes of rule that are not announced as such, as when annotation software is updated |
| Sameness does not carry across kinds of rule | Crosswalks between classification systems that state which codes map to which, as between the DSM and the ICD | Whether the mapped classes contain the same patients, which the crosswalk does not test |
| The table, not the coefficient | Studies that print the cross-classification of two criteria, as the registry comparison above does | The majority that print only a coefficient, from which the table is usually not recoverable |

## Evidence patterns

| Evidence pattern | What it establishes | Statement |
|---|---|---|
| A rate rises after a change of rule, with no change in the cases | The Will Rogers phenomenon | "Under rule R1 the rate was X; under R2 it is Y; the same cases reclassified under R2 give Z." |
| Results pooled across datasets labeled under different rules | A mixed class with no stated relation of sameness | "Dataset A was labeled by rule R1 and dataset B by R2; whether R1 and R2 pick out the same cases was not tested." |
| Two rules compared by a coefficient alone | Agreement without the nesting information | "Rules R1 and R2 agree at kappa K; the cross-classification is not reported." |
| Two rules compared with the table printed | Whether the rules nest or cross | "R1 and R2 accept A cases jointly, B under R1 alone, C under R2 alone, D under neither." |

## Limitations

The cases are from clinical medicine and psychiatry, where a rule is a published document and the patients it sorts can be recounted; a labeling rule inside a pipeline is often implicit and the cases cannot be re-sorted after the fact. The taxonomy of kinds of rule (symptom set, system dysfunction, position in a covariation space, network state) and the reading of agreement coefficients against the cross-classification table are this page's synthesis of the sources cited, which supply the cases and the counts, not the general rules. [Identity Across Systems](/identity/identity-across-systems/) asks what evidence shows that a name carried to a new system still picks out the same thing.

## Open question

**When two rules sort the same cases differently, is one of them right?** Robins and Guze expected research to converge on one rule. The four programs in psychiatry apply different validators, which makes convergence difficult.

*In agent evaluation:* two failed runs can count as the same failure because they made the same mistake, broke the same rule or caused the same harm. Is one of these groupings the correct one, or does it depend on what the count is for?

## Sources

| Source | Year | Field | Principle |
|---|---|---|---|
| [Feinstein, Sosin and Wells, "The Will Rogers Phenomenon: Stage Migration and New Diagnostic Techniques as a Source of Misleading Statistics for Survival in Cancer," *New England Journal of Medicine* 312](https://www.nejm.org/doi/10.1056/NEJM198506203122504) | 1985 | Clinical epidemiology | **Stage migration**: reclassifying patients raises the survival rate of every stage with no change in any patient's outcome. DOI [10.1056/NEJM198506203122504](https://www.nejm.org/doi/10.1056/NEJM198506203122504) |
| [Sormani et al., "Will Rogers phenomenon in multiple sclerosis," *Annals of Neurology* 64(4)](https://onlinelibrary.wiley.com/doi/10.1002/ana.21464) | 2008 | Neurology | **Two rules, one cohort**: Poser and McDonald criteria on 309 patients; the disability rate in the diagnosed group moves from 46% to 27%. DOI [10.1002/ana.21464](https://onlinelibrary.wiley.com/doi/10.1002/ana.21464) |
| [American Psychiatric Association, *Diagnostic and Statistical Manual of Mental Disorders*, third edition, Introduction](https://openlibrary.org/works/OL19013725W) | 1980 | Psychiatry | **Criteria for reliability**: explicit symptom criteria adopted so that clinicians agree on identification without agreeing on cause. |
| [Zimmerman et al., "How many different ways do patients meet the diagnostic criteria for major depressive disorder?," *Comprehensive Psychiatry* 56](https://linkinghub.elsevier.com/retrieve/pii/S0010440X14002442) | 2015 | Psychiatry | **Polythetic heterogeneity**: 227 ways to meet the rule, 170 observed, two patients with no symptom in common. DOI [10.1016/j.comppsych.2014.09.007](https://linkinghub.elsevier.com/retrieve/pii/S0010440X14002442) |
| [Insel et al., "Research Domain Criteria (RDoC): Toward a New Classification Framework for Research on Mental Disorders," *American Journal of Psychiatry* 167(7)](https://psychiatryonline.org/doi/10.1176/appi.ajp.2010.09091379) | 2010 | Psychiatry | **Circuit-based sameness**: mental illnesses as brain disorders, sorted by the system impaired. DOI [10.1176/appi.ajp.2010.09091379](https://psychiatryonline.org/doi/10.1176/appi.ajp.2010.09091379) |
| [Kotov et al., "The Hierarchical Taxonomy of Psychopathology (HiTOP): A dimensional alternative to traditional nosologies," *Journal of Abnormal Psychology* 126(4)](https://psycnet.apa.org/doi/10.1037/abn0000258) | 2017 | Clinical psychology | **Covariation-based sameness**: syndromes constructed from observed symptom covariation. DOI [10.1037/abn0000258](https://psycnet.apa.org/doi/10.1037/abn0000258) |
| [Borsboom, "A network theory of mental disorders," *World Psychiatry* 16(1)](https://onlinelibrary.wiley.com/doi/10.1002/wps.20375) | 2017 | Psychometrics | **Network-state sameness**: disorders as alternative stable states of strongly connected symptom networks. DOI [10.1002/wps.20375](https://onlinelibrary.wiley.com/doi/10.1002/wps.20375) |
| [Guerra et al., "HerMeS: a registry-based evaluation of the HERCULES criteria for identifying nonrelapsing SPMS," *Journal of Neurology* 273](https://link.springer.com/10.1007/s00415-026-13716-1) | 2026 | Neurology | **The table behind the accuracy**: two definitions on 20,306 patients, 91.1% accuracy, 326 of 2,143 positives in common. DOI [10.1007/s00415-026-13716-1](https://link.springer.com/10.1007/s00415-026-13716-1) |
| [Goyal et al., "Agreement and disagreement between diagnostic criteria for gestational diabetes and implications for clinical practice," *Diabetes and Metabolic Syndrome: Clinical Research and Reviews* 19](https://linkinghub.elsevier.com/retrieve/pii/S1871402125000931) | 2025 | Endocrinology | **Coefficients without tables**: eleven criteria, 55 pairwise kappas and disagreement rates, no cross-classification. DOI [10.1016/j.dsx.2025.103207](https://linkinghub.elsevier.com/retrieve/pii/S1871402125000931) |
| [Robins and Guze, "Establishment of Diagnostic Validity in Psychiatric Illness: Its Application to Schizophrenia," *American Journal of Psychiatry* 126(7)](https://psychiatryonline.org/doi/10.1176/ajp.126.7.983) | 1970 | Psychiatry | **Validators**: five interacting phases by which a diagnosis is shown valid. DOI [10.1176/ajp.126.7.983](https://psychiatryonline.org/doi/10.1176/ajp.126.7.983) |
| [Kendler, "An historical framework for psychiatric nosology," *Psychological Medicine* 39(12)](https://www.cambridge.org/core/product/identifier/S0033291709005753/type/journal_article) | 2009 | Psychiatry | **Epistemic iteration**: revision as a spiral of improvement, conditional on stable validators. DOI [10.1017/S0033291709005753](https://www.cambridge.org/core/product/identifier/S0033291709005753/type/journal_article) |
| [Kendler, "Epistemic iteration as a historical model for psychiatric nosology: promises and limitations," in Kendler and Parnas (eds.), *Philosophical Issues in Psychiatry II*, Oxford University Press](https://academic.oup.com/book/24538/chapter/187643862) | 2012 | Psychiatry | **The realist expectation**: the true disorder performs better on the validators. DOI [10.1093/med/9780199642205.003.0015](https://academic.oup.com/book/24538/chapter/187643862) |
| [Robinson, "Ecological Correlations and the Behavior of Individuals," *American Sociological Review* 15](https://www.stats.uwo.ca/faculty/aim/2015/9938/articles/Robinson1950AmericanSociologicalReview.pdf) | 1950 | Sociology | **Groups and individuals**: a correlation across states that reverses across people |
| [Freedman, "Ecological Inference and the Ecological Fallacy," *International Encyclopedia of the Social & Behavioral Sciences* 6](https://www.stat.berkeley.edu/~census/549.pdf) | 1999 | Statistics | **The ecological fallacy**, with its causes |
