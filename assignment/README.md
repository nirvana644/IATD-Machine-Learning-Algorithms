# Week 7 assessment

This folder contains only the assessment **dataset**
(`segmented_customers_assessment_dataset.csv`).

The assessment brief is distributed through the LMS, and no worked
solutions are stored in this repository.


## LaTeX assessment template

The folder now also includes `ML_Algorithms_Report_Alvaro_MG.tex` and its compiled preview `ML_Algorithms_Report_Alvaro_MG.pdf`.
The original description above is retained for history; the template contains the
assessment brief and empty responses, not worked solutions.

The single `article` source preserves the supplied IATD_CoE_PAL_ML_Algorithms_V1.0
assessment: 16 questions across two parts and seven tasks, original numbering
(including the duplicated 2.1 in Part 2), task instructions and word limits,
metadata, overview, checklist, quality guidelines and full marking rubric.
Question boxes use the source IATD purple (#441170). Responses are unboxed and
flow across pages. The 14 word-limited responses require 200–300 words each;
Part 2 Task 5's two responses have no word limit.

### Editing and compiling

Fill in the learner-details table and write inside each `response` environment.
Keep question labels unique even where printed question numbers repeat.
The template supports equations, tables, Python listings and figures. Put images
beside `ML_Algorithms_Report_Alvaro_MG.tex` or in a `figures/` directory. A commented figure example and
an optional in-file bibliography are included; no separate bibliography file or
Biber run is required. Add real references before enabling the bibliography.

Install a TeX distribution with XeLaTeX and the packages named in the preamble.
The template uses Times New Roman and Arial (available on this Mac); change the
font declarations if building on a system without these fonts.
Run from this folder:

```sh
mkdir -p /tmp/iatd-assessment-build
xelatex -interaction=nonstopmode -halt-on-error -output-directory=/tmp/iatd-assessment-build ML_Algorithms_Report_Alvaro_MG.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=/tmp/iatd-assessment-build ML_Algorithms_Report_Alvaro_MG.tex
cp /tmp/iatd-assessment-build/ML_Algorithms_Report_Alvaro_MG.pdf ML_Algorithms_Report_Alvaro_MG.pdf
```

Two runs refresh the contents and cross-references. Temporary compilation files
stay outside the repository. The empty template was compiled with XeLaTeX and
its 11-page PDF checked; completed responses will increase the page count.

### Submission requirement

The original brief explicitly requires `LastName_FirstName_CourseTitle.docx`
and three separate Jupyter notebooks (`SupLearning`, `UnsupLearning`, and
`SemiSupLearning`, each prefixed `LastName_FirstName_`) through OpenLearning.
Confirm IATD accepts a PDF before submitting this LaTeX output; otherwise transfer
the completed answers into the original Word template. Original page references
in the brief are preserved and refer to the Word document.


### Prompt for the SOM experiment

```markdown
Add a separate section titled **Exploratory Experiment: Self-Organising Maps (SOM)** after the existing clustering model selection and evaluation.

The objective is to explore unsupervised neural networks rather than reopen the existing model selection process.

Requirements:

- Preserve the existing six clustering algorithms, results and conclusions.
- Reuse the existing preprocessed and standardised training dataset.
- Implement SOM using MiniSom.
- Assign customers to their Best Matching Units (BMUs), without applying an additional clustering algorithm.
- Perform a small independent hyperparameter search across map dimensions, learning rates and neighbourhood widths, using multiple random seeds.
- Evaluate Silhouette, Davies–Bouldin and Calinski–Harabasz scores in the original standardised feature space.
- Include quantisation error, topographic error, cluster sizes and empty neurons.
- Include U-Matrix, hit map, component planes and a 3D customer segmentation scatter plot.
- Compare SOM against the previously obtained K-Means training results without rerunning the other algorithms.
- Do not use the holdout dataset for hyperparameter optimisation.
- Explain the mathematical foundations of SOM using Markdown and LaTeX formulas.
- Provide an independent conclusion discussing performance, interpretability, limitations and educational value.

Keep the implementation self-contained and avoid modifying the existing clustering pipeline unless strictly necessary.
```

### Prepare handover for task 4

```markdown
Before starting Task 4 in a separate agent session, create a concise handover document at `assignment/TASK_4_HANDOVER.md`.

Include:

- Relevant repository structure and notebook locations.
- Dataset source and the construction of `clean_data_df`.
- Existing data-cleaning and preprocessing methodology.
- Feature selection in the supervised and unsupervised notebooks.
- Training/holdout splits, random seeds and reproducibility conventions.
- Supervised algorithms evaluated, selected model and relevant results.
- Unsupervised algorithms evaluated, selected model and relevant results.
- Important methodological decisions and their rationale.
- Data leakage prevention measures.
- Reusable functions and variables.
- Visualisation and documentation conventions.
- Known limitations, outstanding concerns and dependencies.

Distinguish established experimental findings from assumptions and proposed future work.

Include references to the relevant notebooks and sections rather than duplicating large amounts of code.

Do not modify the existing notebooks or begin implementing Task 4.
```

File [Task 4 Handover](TASK_4_HANDOVER.md) was created

### Promp for Task 4 with NO handover document


I have modified the original Phase 0.

```markdown
# Task 4: Semi-supervised Learning — Incremental Implementation Plan

Develop the semi-supervised learning Jupyter notebook following the methodological and presentation conventions established in the supervised and unsupervised notebooks.

## Objectives

- Investigate whether semi-supervised learning can exploit unlabelled customer data to improve classification performance when only 30% of the training labels are available.
- Compare multiple semi-supervised learning algorithms.
- Compare the selected model against limited-label and fully supervised baselines.
- Demonstrate understanding of the mathematical foundations, assumptions, advantages and limitations of semi-supervised learning.
- Provide sufficient experimental evidence to answer assessment question 4.1.

## Phase 0 — Repository review and implementation planning

Before making any modifications:

- Review the completed supervised and unsupervised learning sections.
- Identify reusable functions, preprocessing pipelines, evaluation methods and visualisation conventions.
- Verify the existing feature selections and training/holdout splits.
- Check installed library versions and API compatibility.
- Identify potential methodological inconsistencies or data leakage risks.
- Present a proposed implementation plan.
- Highlight assumptions, potential issues and decisions requiring my approval.

Do not modify any files during this phase.

## Phase 1 — Introduction and theoretical foundations

- Explain semi-supervised learning, its objectives, assumptions and business applications.
- Explain Label Propagation, Label Spreading and Self-training using Markdown, diagrams where appropriate, and LaTeX formulas.
- Discuss the cluster, smoothness and manifold assumptions.
- Explain how semi-supervised learning differs from supervised and unsupervised learning.
- Discuss circumstances in which unlabelled data may improve or degrade model performance.

## Phase 2 — Data preparation and label masking

### 2.1 Dataset preparation and consistency

- Reuse the existing cleaned dataset `clean_data_df` as the starting point for the semi-supervised learning experiments.
- Inspect and document the cleaning and preprocessing already applied to `clean_data_df`.
- Maintain consistency with the supervised learning notebook regarding feature selection, target variable and training/holdout split, wherever methodologically appropriate.
- Reuse existing preprocessing functions rather than duplicating code.
- Preserve `clean_data_df` unchanged and create separate variables for the semi-supervised experiments.
- Identify and document any necessary deviations from the supervised learning methodology.

### 2.2 Data partitioning and preprocessing

- Preserve the existing supervised training/holdout split where compatible.
- Verify that the training and holdout datasets contain no overlapping observations.
- Ensure that any data-dependent preprocessing, including imputation, standardisation, encoding and optional dimensionality reduction, is fitted exclusively on the corresponding fitting data within each cross-validation fold.
- Verify whether `clean_data_df` already contains transformations fitted using the entire dataset. If so, explain the potential data leakage and propose a suitable alternative before proceeding.
- Keep the holdout features and labels intact and isolated from model development and selection.

### 2.3 Simulation of partially labelled data

- Retain 30% of the training labels using reproducible, stratified random selection.
- Mask the remaining 70% using `-1`, following Scikit-learn's convention for unlabelled observations in semi-supervised learning.
- Preserve the original training labels separately without modifying the source dataset.
- Restrict access to the original masked labels to post-selection diagnostic analysis and the independent fully supervised reference experiment.
- Create Boolean masks and indices identifying labelled and unlabelled observations.
- Ensure that identical labelled and unlabelled subsets are used across all primary semi-supervised experiments.
- Document the random seed and masking methodology.

### 2.4 Verification and exploratory visualisation

Verify and report:

- Dataset dimensions and selected features.
- Missing values and data types.
- Training and holdout sample counts.
- Labelled and unlabelled training sample counts.
- Class distributions before and after label masking.
- Adequate representation of both target classes within the retained labelled subset.
- Absence of overlap between training and holdout observations.
- Absence of data leakage.

Provide appropriate visualisations, including:

- Training/holdout dataset partitioning.
- Labelled/unlabelled proportions.
- Class distributions before and after masking.
- Feature distributions of labelled and unlabelled observations.
- An interactive 3D scatter plot, where appropriate, distinguishing known class labels from unlabelled observations.

Do not reveal the original classes of the masked observations in exploratory visualisations used during model development.

Conclude this phase by summarising the prepared datasets, methodological decisions, verification results and any outstanding concerns.

Stop and wait for my explicit approval before proceeding to Phase 3.

## Phase 3 — Evaluation framework and supervised baselines

### Cross-validation

- Implement custom stratified cross-validation over the available labelled observations.
- Verify whether the available class counts support five-fold stratified cross-validation; use fewer folds if necessary and explain the decision.
- Include the unlabelled training observations in each semi-supervised fitting fold.
- Exclude validation observations entirely from fitting, including as unlabelled observations.
- Fit preprocessing independently within each fold.
- Reuse identical labelled validation observations across supervised and semi-supervised comparisons.
- Select and justify an appropriate primary classification metric before evaluating algorithms.
- Do not access masked ground-truth labels or reserved holdout observations during model selection.

Provide a graphical explanation of the cross-validation design and explicitly verify the fitting and validation indices.

### Supervised baselines

Establish the following reference experiments:

1. Supervised learning using only the 30% labelled training subset.
2. Fully supervised learning using 100% of the training labels as a separate reference benchmark.

Ensure that the limited-label supervised baseline uses exactly the same labelled fitting and validation observations as the semi-supervised experiments.

Where appropriate, compare each Self-training classifier against its equivalent supervised classifier.

Reuse previously obtained fully supervised results only where the experimental conditions are comparable.

Document any differences in preprocessing or evaluation methodology.

## Phase 4 — Semi-supervised algorithm spot check

Evaluate the following candidates:

- Label Propagation.
- Label Spreading.
- Self-training with Logistic Regression.
- Self-training with KNN.
- Self-training with SVM.
- Self-training with Random Forest.

Consider Self-training with MLP as an optional additional experiment, subject to approval.

For each candidate:

- Explain the rationale for inclusion.
- Document its initial configuration.
- Use the approved cross-validation framework.
- Report classification metrics and variability across folds.
- Report convergence issues, warnings and computational requirements.
- Compare results against the limited-label supervised baseline.
- Provide graphical comparisons.

Identify the most promising candidates, but wait for my approval before beginning hyperparameter optimisation.

## Phase 5 — Hyperparameter optimisation

- Shortlist the two or three most promising algorithms based on the spot-check results and my approval.
- Explain the meaning and expected influence of each proposed hyperparameter.
- Present the proposed search spaces and estimated number of fits before executing the search.
- Use GridSearchCV with the approved custom fitting and validation indices.
- Use conditional parameter grids where appropriate.
- Maintain consistent evaluation metrics and preprocessing.
- Report mean scores, standard deviations, convergence issues and invalid configurations.
- Provide suitable hyperparameter visualisations.
- Avoid excessively large searches given the limited number of available labelled customers.

Document the limitations and potential selection bias associated with hyperparameter optimisation on a small dataset.

## Phase 6 — Final model selection

Compare the optimised candidates based on:

- Classification performance.
- Variability across validation folds.
- Improvement over the limited-label supervised baseline.
- Model complexity and interpretability.
- Convergence behaviour.
- Practical suitability for predicting customer purchasing behaviour.

Explain and justify the recommended algorithm and configuration.

Wait for my explicit approval of the final model selection before accessing the reserved holdout for evaluation.

## Phase 7 — Final holdout evaluation

- Refit the selected configuration using all available labelled and unlabelled training observations.
- Freeze the selected algorithm, hyperparameters and preprocessing methodology.
- Evaluate the frozen model and supervised baselines on the same reserved holdout.
- Report appropriate classification metrics.
- Quantify improvement or deterioration relative to the limited-label supervised baseline.
- Compare against the fully supervised reference.
- Discuss uncertainty arising from the small holdout dataset.

Where applicable, evaluate inferred or pseudo-label accuracy using the original masked labels only after model selection has been completed.

Do not use the holdout results or masked ground-truth labels to retrospectively optimise the selected model.

## Phase 8 — Graphical analysis

Provide appropriate visualisations, including:

- Class distributions before and after label masking.
- Labelled and unlabelled feature distributions.
- Interactive 3D feature visualisations, where appropriate.
- Algorithm comparison plots.
- Hyperparameter optimisation visualisations.
- Confusion matrices.
- ROC curves.
- Precision-recall curves.
- Prediction confidence distributions.
- Algorithm-specific learning diagnostics.
- Comparisons against supervised baselines.

For Self-training, investigate pseudo-label coverage, confidence and learning iterations.

For Label Propagation or Label Spreading, investigate inferred labels, class distributions and graph-based learning behaviour.

Explain what each visualisation demonstrates and avoid conclusions unsupported by the data.

Generate relevant visualisations incrementally during earlier phases where they assist methodological validation. This phase consolidates the final graphical analysis.

## Phase 9 — Optional exploratory experiments

Subject to my approval, investigate:

- Performance under different proportions of available training labels.
- Sensitivity to different random label-masking seeds.
- The relationship between label availability and classification performance.
- Circumstances in which semi-supervised learning improves or degrades performance.

Use training-only evaluation and multiple random seeds.

Keep these experiments separate from the primary assessment requirement of 30% labelled training data.

Do not use the reserved holdout to optimise these experiments.

## Phase 10 — Conclusions and comparison of learning paradigms

- Explain and justify the final semi-supervised algorithm selection.
- Assess whether unlabelled data provides measurable predictive benefits.
- Compare limited-label supervised, semi-supervised and fully supervised classification performance.
- Compare the objectives, assumptions, outputs, advantages and limitations of supervised, unsupervised and semi-supervised learning.
- Explain why clustering and classification metrics cannot be directly compared.
- Discuss experimental limitations, data availability and practical business applications.
- Provide sufficient evidence to answer assessment question 4.1.

Base all conclusions on actual experimental results, including negative or inconclusive findings.

# Incremental implementation and mandatory approval checkpoints

**Do not implement the entire notebook in a single operation.**

Implement the notebook incrementally, following the phases defined above.

The phases describe the proposed workflow, not permission to execute all of them.

Wait for my explicit approval before starting each phase.

## For each approved phase

1. Explain the objective and proposed methodology.
2. Explain the relevant mathematical and machine learning concepts.
3. Identify methodological decisions and explain their rationale.
4. Implement only the currently approved phase.
5. Execute the newly implemented cells and any required preceding cells.
6. Verify the outputs, dimensions, metrics and reproducibility.
7. Explain and interpret the actual results.
8. Identify warnings, limitations, unexpected behaviour or methodological concerns.
9. Summarise which files and notebook sections have been modified.
10. Propose the next phase.

**Stop after completing each phase and wait for my explicit approval before proceeding.**

## Additional constraints

- Do not anticipate or fabricate experimental results.
- Do not automatically select algorithms or hyperparameter ranges without explaining the rationale.
- Do not silently modify previously approved methodological decisions.
- If a later phase requires changes to an approved phase, explain why and request approval.
- Do not modify the existing supervised or unsupervised notebooks without my explicit approval.
- Do not use reserved holdout observations for fitting, validation, hyperparameter optimisation or model selection.
- Do not evaluate the reserved holdout until I have explicitly approved the final model selection.
- Keep masked ground-truth labels inaccessible to the semi-supervised model selection process.
- Keep optional exploratory experiments separate from the primary assessment methodology.
- Use reproducible random seeds.
- Avoid unnecessary dependencies.
- Use British English.
- Maintain consistency with the existing notebooks' terminology, mathematical notation, graphical styles and level of theoretical detail.
- Prioritise educational value, methodological correctness, reproducibility and interpretability over implementation speed.
- Document all assumptions, methodological decisions, limitations and deviations from the approved plan.
- Verify that the completed notebook can be executed sequentially from a clean kernel.

The objective is collaborative development of the notebook, allowing me to understand, review and validate each methodological decision before proceeding.

**For now, complete Phase 0: Repository review and implementation planning only. Do not modify any files yet.**
```

### Promp for Task 4 with the handover document

```markdown
# Task 4 — Semi-supervised Learning

We are continuing the IATD Machine Learning assessment. The supervised and unsupervised learning experiments have been completed.

## Project context

Before proceeding, read:

- `assignment/TASK_4_HANDOVER.md`
- The relevant repository instructions and sections of `assignment/assignment.ipynb`

Use these documents as the primary sources of context and requirements. Independently verify their contents against the existing implementation.

## Objective

Investigate whether semi-supervised learning can improve customer purchase prediction when only 30% of the training labels are available.

Follow the phased implementation plan documented in the README, maintaining consistency with the previous experiments wherever methodologically appropriate.

## Working methodology

- Implement one phase at a time.
- Wait for my explicit approval before starting each phase.
- Preserve the completed supervised, unsupervised and SOM experiments.
- Prioritise methodological correctness, prevention of data leakage, reproducibility and educational value.
- Do not silently change previously established methodological decisions.
- Keep the reserved holdout isolated from model selection.
- Base conclusions exclusively on actual experimental results.
- Maintain the existing documentation, mathematical notation and visualisation conventions.
- Use Australian English.

After each implementation phase, report:

- Work completed and files modified.
- Methodological decisions and rationale.
- Execution and verification results.
- Warnings, limitations and outstanding concerns.
- Proposed next steps.

Then stop and wait for my approval.

## Current task: Phase 0 — Repository review and planning

Review the handover, existing implementation and proposed Task 4 plan.

Pay particular attention to:

- The income reconstruction and potential data leakage identified in the handover.
- Comparability with the existing supervised results.
- Reuse of `clean_data_df` and the supervised training/holdout split.
- The proposed label-masking and cross-validation methodology.
- Compatibility of existing preprocessing helpers with semi-supervised estimators.
- Any necessary deviations from the proposed plan.

Present your findings, recommendations and decisions requiring my approval.

## Phase 1 — Introduction and theoretical foundations

- Explain semi-supervised learning, its objectives, assumptions and business applications.
- Explain Label Propagation, Label Spreading and Self-training using Markdown, diagrams where appropriate, and LaTeX formulas.
- Discuss the cluster, smoothness and manifold assumptions.
- Explain how semi-supervised learning differs from supervised and unsupervised learning.
- Discuss circumstances in which unlabelled data may improve or degrade model performance.

## Phase 2 — Data preparation and label masking

### 2.1 Dataset preparation and consistency

- Reuse the existing cleaned dataset `clean_data_df` as the starting point for the semi-supervised learning experiments.
- Inspect and document the cleaning and preprocessing already applied to `clean_data_df`.
- Maintain consistency with the supervised learning notebook regarding feature selection, target variable and training/holdout split, wherever methodologically appropriate.
- Reuse existing preprocessing functions rather than duplicating code.
- Preserve `clean_data_df` unchanged and create separate variables for the semi-supervised experiments.
- Identify and document any necessary deviations from the supervised learning methodology.

### 2.2 Data partitioning and preprocessing

- Preserve the existing supervised training/holdout split where compatible.
- Verify that the training and holdout datasets contain no overlapping observations.
- Ensure that any data-dependent preprocessing, including imputation, standardisation, encoding and optional dimensionality reduction, is fitted exclusively on the corresponding fitting data within each cross-validation fold.
- Verify whether `clean_data_df` already contains transformations fitted using the entire dataset. If so, explain the potential data leakage and propose a suitable alternative before proceeding.
- Keep the holdout features and labels intact and isolated from model development and selection.

### 2.3 Simulation of partially labelled data

- Retain 30% of the training labels using reproducible, stratified random selection.
- Mask the remaining 70% using `-1`, following Scikit-learn's convention for unlabelled observations in semi-supervised learning.
- Preserve the original training labels separately without modifying the source dataset.
- Restrict access to the original masked labels to post-selection diagnostic analysis and the independent fully supervised reference experiment.
- Create Boolean masks and indices identifying labelled and unlabelled observations.
- Ensure that identical labelled and unlabelled subsets are used across all primary semi-supervised experiments.
- Document the random seed and masking methodology.

### 2.4 Verification and exploratory visualisation

Verify and report:

- Dataset dimensions and selected features.
- Missing values and data types.
- Training and holdout sample counts.
- Labelled and unlabelled training sample counts.
- Class distributions before and after label masking.
- Adequate representation of both target classes within the retained labelled subset.
- Absence of overlap between training and holdout observations.
- Absence of data leakage.

Provide appropriate visualisations, including:

- Training/holdout dataset partitioning.
- Labelled/unlabelled proportions.
- Class distributions before and after masking.
- Feature distributions of labelled and unlabelled observations.
- An interactive 3D scatter plot, where appropriate, distinguishing known class labels from unlabelled observations.

Do not reveal the original classes of the masked observations in exploratory visualisations used during model development.

Conclude this phase by summarising the prepared datasets, methodological decisions, verification results and any outstanding concerns.

Stop and wait for my explicit approval before proceeding to Phase 3.

## Phase 3 — Evaluation framework and supervised baselines

### Cross-validation

- Implement custom stratified cross-validation over the available labelled observations.
- Verify whether the available class counts support five-fold stratified cross-validation; use fewer folds if necessary and explain the decision.
- Include the unlabelled training observations in each semi-supervised fitting fold.
- Exclude validation observations entirely from fitting, including as unlabelled observations.
- Fit preprocessing independently within each fold.
- Reuse identical labelled validation observations across supervised and semi-supervised comparisons.
- Select and justify an appropriate primary classification metric before evaluating algorithms.
- Do not access masked ground-truth labels or reserved holdout observations during model selection.

Provide a graphical explanation of the cross-validation design and explicitly verify the fitting and validation indices.

### Supervised baselines

Establish the following reference experiments:

1. Supervised learning using only the 30% labelled training subset.
2. Fully supervised learning using 100% of the training labels as a separate reference benchmark.

Ensure that the limited-label supervised baseline uses exactly the same labelled fitting and validation observations as the semi-supervised experiments.

Where appropriate, compare each Self-training classifier against its equivalent supervised classifier.

Reuse previously obtained fully supervised results only where the experimental conditions are comparable.

Document any differences in preprocessing or evaluation methodology.

## Phase 4 — Semi-supervised algorithm spot check

Evaluate the following candidates:

- Label Propagation.
- Label Spreading.
- Self-training with Logistic Regression.
- Self-training with KNN.
- Self-training with SVM.
- Self-training with Random Forest.

Consider Self-training with MLP as an optional additional experiment, subject to approval.

For each candidate:

- Explain the rationale for inclusion.
- Document its initial configuration.
- Use the approved cross-validation framework.
- Report classification metrics and variability across folds.
- Report convergence issues, warnings and computational requirements.
- Compare results against the limited-label supervised baseline.
- Provide graphical comparisons.

Identify the most promising candidates, but wait for my approval before beginning hyperparameter optimisation.

## Phase 5 — Hyperparameter optimisation

- Shortlist the two or three most promising algorithms based on the spot-check results and my approval.
- Explain the meaning and expected influence of each proposed hyperparameter.
- Present the proposed search spaces and estimated number of fits before executing the search.
- Use GridSearchCV with the approved custom fitting and validation indices.
- Use conditional parameter grids where appropriate.
- Maintain consistent evaluation metrics and preprocessing.
- Report mean scores, standard deviations, convergence issues and invalid configurations.
- Provide suitable hyperparameter visualisations.
- Avoid excessively large searches given the limited number of available labelled customers.

Document the limitations and potential selection bias associated with hyperparameter optimisation on a small dataset.

## Phase 6 — Final model selection

Compare the optimised candidates based on:

- Classification performance.
- Variability across validation folds.
- Improvement over the limited-label supervised baseline.
- Model complexity and interpretability.
- Convergence behaviour.
- Practical suitability for predicting customer purchasing behaviour.

Explain and justify the recommended algorithm and configuration.

Wait for my explicit approval of the final model selection before accessing the reserved holdout for evaluation.

## Phase 7 — Final holdout evaluation

- Refit the selected configuration using all available labelled and unlabelled training observations.
- Freeze the selected algorithm, hyperparameters and preprocessing methodology.
- Evaluate the frozen model and supervised baselines on the same reserved holdout.
- Report appropriate classification metrics.
- Quantify improvement or deterioration relative to the limited-label supervised baseline.
- Compare against the fully supervised reference.
- Discuss uncertainty arising from the small holdout dataset.

Where applicable, evaluate inferred or pseudo-label accuracy using the original masked labels only after model selection has been completed.

Do not use the holdout results or masked ground-truth labels to retrospectively optimise the selected model.

## Phase 8 — Graphical analysis

Provide appropriate visualisations, including:

- Class distributions before and after label masking.
- Labelled and unlabelled feature distributions.
- Interactive 3D feature visualisations, where appropriate.
- Algorithm comparison plots.
- Hyperparameter optimisation visualisations.
- Confusion matrices.
- ROC curves.
- Precision-recall curves.
- Prediction confidence distributions.
- Algorithm-specific learning diagnostics.
- Comparisons against supervised baselines.

For Self-training, investigate pseudo-label coverage, confidence and learning iterations.

For Label Propagation or Label Spreading, investigate inferred labels, class distributions and graph-based learning behaviour.

Explain what each visualisation demonstrates and avoid conclusions unsupported by the data.

Generate relevant visualisations incrementally during earlier phases where they assist methodological validation. This phase consolidates the final graphical analysis.

## Phase 9 — Optional exploratory experiments

Subject to my approval, investigate:

- Performance under different proportions of available training labels.
- Sensitivity to different random label-masking seeds.
- The relationship between label availability and classification performance.
- Circumstances in which semi-supervised learning improves or degrades performance.

Use training-only evaluation and multiple random seeds.

Keep these experiments separate from the primary assessment requirement of 30% labelled training data.

Do not use the reserved holdout to optimise these experiments.

## Phase 10 — Conclusions and comparison of learning paradigms

- Explain and justify the final semi-supervised algorithm selection.
- Assess whether unlabelled data provides measurable predictive benefits.
- Compare limited-label supervised, semi-supervised and fully supervised classification performance.
- Compare the objectives, assumptions, outputs, advantages and limitations of supervised, unsupervised and semi-supervised learning.
- Explain why clustering and classification metrics cannot be directly compared.
- Discuss experimental limitations, data availability and practical business applications.
- Provide sufficient evidence to answer assessment question 4.1.

Base all conclusions on actual experimental results, including negative or inconclusive findings.

# Incremental implementation and mandatory approval checkpoints

**Do not implement the entire notebook in a single operation.**

Implement the notebook incrementally, following the phases defined above.

The phases describe the proposed workflow, not permission to execute all of them.

Wait for my explicit approval before starting each phase.

## For each approved phase

1. Explain the objective and proposed methodology.
2. Explain the relevant mathematical and machine learning concepts.
3. Identify methodological decisions and explain their rationale.
4. Implement only the currently approved phase.
5. Execute the newly implemented cells and any required preceding cells.
6. Verify the outputs, dimensions, metrics and reproducibility.
7. Explain and interpret the actual results.
8. Identify warnings, limitations, unexpected behaviour or methodological concerns.
9. Summarise which files and notebook sections have been modified.
10. Propose the next phase.

**Stop after completing each phase and wait for my explicit approval before proceeding.**

## Additional constraints

- Do not anticipate or fabricate experimental results.
- Do not automatically select algorithms or hyperparameter ranges without explaining the rationale.
- Do not silently modify previously approved methodological decisions.
- If a later phase requires changes to an approved phase, explain why and request approval.
- Do not modify the existing supervised or unsupervised notebooks without my explicit approval.
- Do not use reserved holdout observations for fitting, validation, hyperparameter optimisation or model selection.
- Do not evaluate the reserved holdout until I have explicitly approved the final model selection.
- Keep masked ground-truth labels inaccessible to the semi-supervised model selection process.
- Keep optional exploratory experiments separate from the primary assessment methodology.
- Use reproducible random seeds.
- Avoid unnecessary dependencies.
- Use British English.
- Maintain consistency with the existing notebooks' terminology, mathematical notation, graphical styles and level of theoretical detail.
- Prioritise educational value, methodological correctness, reproducibility and interpretability over implementation speed.
- Document all assumptions, methodological decisions, limitations and deviations from the approved plan.
- Verify that the completed notebook can be executed sequentially from a clean kernel.

The objective is collaborative development of the notebook, allowing me to understand, review and validate each methodological decision before proceeding.

**Do not modify any files or begin Phase 1 yet.**
```