# Task 4 handover: semi-supervised learning

## Scope and status

Prepared from the current repository and recorded experiments; no experiments were rerun for this handover. **Task 4 has not been implemented.** The user selected Random Forest for supervised prediction and K-Means for unsupervised segmentation. Preserve those experiments and the independent SOM exploration.

Read the proposed phased Task 4 workflow under **“Promp for Task 4”** in [README.md](README.md). It requests planning first, explicit approval before each implementation phase, and approval of final model selection before holdout evaluation. Its embedded prompts describe future work, not completed experiments. This handover does not authorise starting those phases.

## Repository map and references

- [assignment.ipynb](assignment.ipynb): authoritative customer-data notebook. Part 1 contains loading/cleaning; Part 2 Task 2 contains supervised experiments; Task 3 contains clustering selection, evaluation and SOM; Task 4 currently contains instructions and unanswered prompts. There are not yet separate completed customer supervised/unsupervised notebooks.
- [explore_unsupervised.ipynb](explore_unsupervised.ipynb): scikit-learn synthetic-dataset clustering demonstration, **not** the customer experiment or a source of its splits/results. It uses different seeds and generic variable names.
- [segmented_customers_assessment_dataset.csv](segmented_customers_assessment_dataset.csv): supplied assessment data. The assessment brief comes through the LMS; upstream dataset provenance beyond this supplied file is not established.
- [main.tex](ML_Algorithms_Report_Alvaro_MG.tex), `ML_Algorithms_Report_Alvaro_MG.pdf`: assessment template/brief. README notes the submission requires a Word document plus separately named supervised, unsupervised and semi-supervised notebooks; current working layout differs.
- `images/`: explanatory SVGs. [../requirements.txt](../requirements.txt): shared dependencies, including `MiniSom==2.3.5`; no separate SOM requirements file remains.
- Root `5_b_SemiSupervised_LabelSpreading_*` and `5_c_SemiSupervised_LabelPropagation_*` notebooks are possible teaching references, not established Task 4 implementations.
- Existing modified README and untracked `Note.txt` are user work; do not overwrite them.

Cell IDs below refer to `assignment.ipynb`; headings are the human-readable navigation references.

## Data construction and preprocessing — established

The CSV has 200 rows and six columns: CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100), Buy. Buy is fully labelled binary data (122 non-buyers, 78 buyers). Missing values: 14 ages and 20 incomes.

1. Setup cell `initial_id` sets `random_state = 42` and loads the path `./segmented_customers_assessment_dataset.csv`. The relative path expects the notebook working directory to be `assignment/`.
2. Cell `d9e9237c745192ac` reads with `pd.read_csv(file_path, na_values=[" "])`, creating `customers_raw_df`. Blank-space fields must be treated as missing.
3. Cell `a28c46be983f0c05` creates `clean_data_df = customers_raw_df.copy()`, makes CustomerID the index and maps Gender as **Male=0, Female=1**. A separate exploratory correlation cell uses a different temporary gender encoding; do not copy that encoding into modelling.
4. Cell `33d71759730cbe44` reconstructs missing incomes from the midpoint of the nearest original observed incomes on either side, using forward/backward filling and their row-wise median. At an edge, the single available neighbour is used. Observed incomes are checked to be sorted; original observed values, other columns and `customers_raw_df` are checked to remain unchanged.
5. **Age is still missing in `clean_data_df`.** It is imputed inside modelling pipelines. There is no fitted scaler/PCA in this dataframe. Income logging was explored visually but not retained.

The interpretation that income-sorted order is useful for reconstructing this particular dataset is documented. It is not proof of the true missing incomes or a deployable rule for new customers.

## Feature selection, splits and reproducibility

| Approach | Features / target | Split and subsequent preprocessing |
|---|---|---|
| Supervised | `X = clean_data_df.drop(columns='Buy')`: Gender, Age, income, spending; `y = clean_data_df['Buy']` | 150 training / 50 test, `test_size=0.25`, `stratify=y`, seed 42. Pipeline imputers fit on fitting folds; scaling for distance/linear/neural methods, not the final forest. |
| Unsupervised | Age, income, spending only; no Gender, Buy or CustomerID | 150 training / 50 reserved, same fraction and seed but **no stratification**. Training-fitted median imputation and standardisation. No PCA in final model. |
| SOM exploration | Existing standardised 150-row unsupervised training matrix | No new split, no holdout optimisation, no additional clustering after direct BMU assignment. |

The supervised and unsupervised 50-row sets are **not identical**. Use CustomerID indices to verify alignment and disjointness; do not compare them as paired predictions.

Current flags: `RUN_SUPERVISED=False`, `RUN_UNSUPERVISED=True`, `RUN_SEMI_SUPERVISED=False`; SOM has its own `RUN_SOM_EXPERIMENT=True`. Setup/cleaning runs independently. Changing flags requires rerunning setup. Seeds are normally 42; stochastic clustering and SOM use 42, 43, 44. Kernels and fitted objects are not guaranteed to survive a new agent session. Inspect saved source/output and reconstruct prerequisites deliberately; do not trigger expensive Run All blindly.

## Supervised findings — recorded, not newly evaluated

References: **“Train / test split”**, **“Spot-check with repeated cross-validation”**, **“Interpreting the results and choosing the final model”** (`8326a3fc95a2cee0`), **“Final Random Forest evaluation”** (`17570928f3583cf5`).

- Evaluated Logistic Regression, Decision Tree, Random Forest, KNN and MLP. Single 5-fold check followed by 5-fold × 10-repeat stratified CV; Decision Tree was not shortlisted. Tuned the other four with GridSearchCV, 5-fold × 5-repeat stratified CV, primary metric ROC-AUC. Compared median and iterative age imputation inside pipelines.
- Tuned mean ROC-AUC: **Forest 0.885 ± 0.048; MLP 0.878 ± 0.063; KNN 0.865 ± 0.068; Logistic Regression 0.849 ± 0.050**. SD describes fold variability, not a confidence interval.
- Final forest: **300 trees, max_depth=5, max_features='sqrt', min_samples_leaf=1, seed 42**, median imputation, no scaling. Chosen for strong observed validation scores and useful interpretation tools; tiny differences do not establish statistical superiority.
- Test: accuracy **0.720**, balanced accuracy **0.703**, precision/recall/F1 **0.632**, ROC-AUC **0.818**. Confusion matrix: TN=24, FP=7, FN=7, TP=12. Test contains 19 buyers and 31 non-buyers. Majority baseline accuracy=0.620.

## Unsupervised findings — recorded

References: **“Summary of the unsupervised algorithm-selection process”** (`225df33c81c355fc`), **“Final algorithm selection: K-Means”**, **“Final K-Means evaluation: interpretation”** (`e4c1f23112eb8153`).

- Reviewed 11 families (Ward grouped under Agglomerative). Affinity Propagation, Mean Shift, OPTICS, BIRCH and Bisecting K-Means were excluded for scope/redundancy, **not demonstrated poor performance**.
- Six-method spot check, 73 configurations / 143 fits: silhouettes K-Means **0.426**, Ward **0.424**, Spectral **0.404**, GMM **0.398**, HDBSCAN **0.301**, DBSCAN **0.251**. Density methods were deprioritised for weaker observed separation and incomplete coverage (86.0% and 89.3%). Noise-excluded scores are not strictly equivalent to full-coverage scores.
- Four-candidate GridSearchCV compared 190 configurations × five 120-row subsamples, including two-component PCA. **Fit and score indices intentionally coincide:** internal clustering separation, not held-out CV. This accommodates Agglomerative/Spectral lacking native unseen-row prediction. Do **not** copy this evaluation design for semi-supervised classification.
- Best mean internal scores: GMM **0.4311**, K-Means **0.4310**, Ward **0.4217**, Spectral **0.4148**. All preferred six groups without PCA. PCA retained 76.3% variance but weakened separation evaluated in the original standardised space. Specific disconnected Spectral graph warnings cause configuration rejection; unrelated warnings remain visible.
- Selected **K-Means, 6 clusters, k-means++, n_init=20, seed 42**, for simplicity/explainability and essentially equivalent separation to GMM.
- Training versus reserved: silhouette **0.425 / 0.373**; Davies–Bouldin **0.835 / 0.939**; negative silhouettes **4/150 / 2/50**; mean squared distance to fixed training centres **0.670 / 0.678**. Evaluation transformed/predicted without refitting; all six groups appeared.
- Separate **“Exploratory Experiment: Self-Organising Maps (SOM)”**: 16 configurations × three seeds, MiniSom, direct BMUs. Selected exploratory 2×3 map, learning rate 0.1, sigma 0.5. Representative seed 44 exactly reproduced K-Means memberships (ARI=1; silhouette 0.4246), but topographic error=0.46. This did not reopen final model selection.

## Leakage controls and unresolved methodological issues

**Existing controls:** CustomerID excluded from predictors; Buy excluded from clustering and feature imputation; fitting-fold imputation/scaling; no refitting during final holdout evaluation; fixed seeds and index-disjoint splits; SOM kept independent. Cluster colour alignment and ARI compare memberships, not ground-truth accuracy.

**Important exceptions:** income reconstruction used the entire dataset before splitting, allowing validation/test incomes to affect training inputs. Existing results are not leakage-free evaluations of the complete preprocessing procedure. The supervised setup also calls `model.score(X_test, y_test)` before model selection, and test results were inspected during development. Both existing holdouts have now been evaluated; they are not historically unseen data.

For Task 4, propose and obtain agreement on preserving the reconstructed dataset for comparability versus starting from raw incomes and imputing within folds for stricter isolation. Do not silently change previous work or claim both exact comparability and full isolation. Changing preprocessing requires comparable baselines under the new procedure.

Other limits: 200 observations; small minority counts; no business acceptance threshold; overlapping repeated folds/subsamples; selection optimism; clustering resampling stability not established. Classification accuracy/ROC-AUC and silhouette measure different objectives and must not be numerically ranked against one another.

## Reusable code, variables and presentation

| Location | Reusable items / cautions |
|---|---|
| Task 2 tuning, `8a71cff247ffa528` | `build_pipeline(clf, imputer=None)`; named imputer/scaler/model steps. Forest bypasses scaling via `isinstance`, so a self-training wrapper requires deliberate handling rather than assuming the helper recognises its underlying forest. Defined only if supervised cells run. |
| Task 2 evaluation, `4b0dc17ffaf9143f` | `evaluation_scores(actual, predicted, probabilities)`; accuracy, balanced accuracy, precision/recall/F1 for Buy=1, ROC-AUC. Probability column selected through `classes_`, not assumed blindly. |
| Supervised state | `X_train`, `X_test`, `y_train`, `y_test`, `searches`, `spot_check_df`, `tuning_df`, `final_model`, `test_results`. Fresh kernels with supervised disabled will not contain these. |
| Task 3 | `unsup_grid_train`, `unsup_grid_holdout`, `unsup_grid_searches`, `unsup_final_model`, `unsup_final_metrics_df`, `unsup_reserved_assignments`; `unsup_silhouette_X` is already fitted/scaled and unsuitable for fold-isolated Task 4 preprocessing. |
| Plotting | `unsup_reference_map`, `unsup_aligned_labels`, `unsup_group_colors`, `unsup_cluster_profiles`; Hungarian matching aligns colours to K-Means. SOM uses separate `som_*` variables/neurons. |

Preserve source data; use a distinct semi-supervised prefix. Do not import/run the whole notebook merely to obtain a helper. There is no standalone shared cleaning module; reference or extract functions only with approval.

Conventions: British English; explanatory Markdown before code, LaTeX maths where useful, actual-result interpretation afterwards; mean ± SD with stated meaning; original units for profiles, standardised space for distance metrics; aligned colours/axes across comparable plots; mark imputed ages with crosses. Existing plots use Matplotlib/Seaborn (`whitegrid`), pandas tables, ROC/confusion plots, silhouette plots and 3D scatters. Record warnings and limitations, never fabricate results. Some earlier comments/markdown describe a previous stage or contain TODOs; later final-result sections are the relevant recorded outcomes.

## Task 4 — requirements and proposed work, not findings

See Task 4 instructions in cell `3f9ff05a9c0b9c92` and the phased README plan. The assessment asks for 200–300-word responses on algorithm choice, evaluation/comparison and reinforcement learning; no semi-supervised model/results exist yet.

- Preserve/reproduce the supervised stratified split where appropriate. On 150 training rows, retaining 30% means **45 labelled / 105 unlabelled**; mask only training labels with `-1`, keep test labels intact. Stratified masking and its seed remain to be implemented/verified.
- Keep original masked labels separately; do not use them for tuning or developmental plots. Reuse identical labelled subsets across candidate methods and limited-label baselines.
- Proposed CV: split available labelled rows stratifiably; add unlabelled training rows to each fitting fold; exclude validation customers entirely, including as unlabelled inputs. Fit preprocessing on each fitting fold only. Check class counts before choosing fold count and justify the primary metric before results.
- Proposed candidates: Label Propagation, Label Spreading, self-training with Logistic Regression/KNN/SVM/Random Forest; MLP optional with approval. Include limited-label supervised baselines and a separate fully supervised reference. Benefits from unlabelled data are a hypothesis, not guaranteed.
- Approve final model before evaluating the same holdout for the new comparisons. Explain historical holdout exposure. Keep optional masking-seed/label-fraction experiments separate and training-only. Reuse old scores only when conditions match.

## Environment and next-session workflow

Project: `/Users/alvaro/PycharmProjects/IATD-Machine-Learning-Algorithms`; last configured interpreter: `.venv/bin/python`, Python 3.12. Requirements pin NumPy 1.26.4, pandas 2.2.2, SciPy 1.13.1, scikit-learn 1.5.1, Matplotlib 3.9.2 and MiniSom 2.3.5. **Recheck actual installed versions and APIs**, especially self-training constructor parameters. No new dependencies are currently justified.

Follow the available Jupyter skill: notebook edits/execution through the session-bound `mcp__jetbrains_air_ide__execute_tool`, not raw JSON writes. Consult the Python environment skill before Python toolchain commands. Read current source and cell IDs before edits; kernels are session-specific. Future implementation must be tested sequentially from a clean kernel, with explicit phase approvals. This handover created only this Markdown file and did not modify notebooks or begin Task 4.
