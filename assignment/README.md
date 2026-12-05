# Week 7 assessment

This folder contains only the assessment **dataset**
(`segmented_customers_assessment_dataset.csv`).

The assessment brief is distributed through the LMS, and no worked
solutions are stored in this repository.


## LaTeX assessment template

The folder now also includes `main.tex` and its compiled preview `main.pdf`.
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
beside `main.tex` or in a `figures/` directory. A commented figure example and
an optional in-file bibliography are included; no separate bibliography file or
Biber run is required. Add real references before enabling the bibliography.

Install a TeX distribution with XeLaTeX and the packages named in the preamble.
The template uses Times New Roman and Arial (available on this Mac); change the
font declarations if building on a system without these fonts.
Run from this folder:

```sh
mkdir -p /tmp/iatd-assessment-build
xelatex -interaction=nonstopmode -halt-on-error -output-directory=/tmp/iatd-assessment-build main.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=/tmp/iatd-assessment-build main.tex
cp /tmp/iatd-assessment-build/main.pdf main.pdf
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
