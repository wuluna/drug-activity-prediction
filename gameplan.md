# Molecular Activity Prediction Using Graph Neural Networks
## One-Month Personal Project Roadmap

**Project duration:** 4 weeks (30 days)  
**Primary language:** Python  
**Primary objective:** Build an end-to-end machine learning application that predicts the biological activity of chemical compounds using Graph Neural Networks (GNNs).

**Target audience:** Healthcare AI, biotech, pharmaceutical technology, and machine learning engineering recruiters.

---

# 1. Project Overview

## 1.1 Project description

The goal of this project is to develop a machine learning application that predicts whether a chemical compound is likely to inhibit a particular biological target.

For this project, we will focus on **BACE-1 (beta-secretase 1)**, an enzyme involved in processing amyloid precursor protein (APP) and studied extensively in Alzheimer's disease research.

We will train a Graph Neural Network to identify molecular patterns associated with BACE-1 inhibitory activity.

The application will accept a molecule's SMILES representation (a text-based representation of its chemical structure) and return a prediction of whether that compound is likely to be active against BACE-1.

### Why this project?

This project combines several interesting areas:

- **Biology:** Enzyme inhibition, molecular structures, and drug discovery.
- **Machine learning:** Neural networks, classification, graph representation learning, and model evaluation.
- **Software engineering:** Data pipelines, modular code, testing, application development, and deployment.

It also introduces Graph Neural Networks, which are particularly relevant to molecular machine learning because molecules naturally have graph-like structures.

## 1.2 What are we predicting?

The project uses a binary classification task:

- **Active:** The compound is classified as a BACE-1 inhibitor according to the dataset's experimental activity labels.
- **Inactive:** The compound is classified as not active according to those labels.

The model will output a probability associated with the active class.

For example:

Input:
- SMILES representation of a chemical compound.

Output:
- Predicted class: Active.
- Predicted probability: 0.87.
- Molecular structure visualization.
- Explanation of which molecular features influenced the prediction.

The probability is a model score, not a calibrated probability of clinical success.

**Important limitation:** Predicting BACE-1 inhibitory activity does not establish that a compound is an effective or safe Alzheimer's treatment. Drug development also requires investigation of toxicity, pharmacokinetics, selectivity, biological effects, and clinical outcomes.

## 1.3 Final deliverable

By the end of the month, the project should contain:

1. A molecular data preprocessing pipeline.
2. A traditional machine learning baseline.
3. A Graph Neural Network implemented using PyTorch Geometric.
4. A model evaluation and comparison pipeline.
5. An explainability component.
6. An interactive Streamlit application.
7. A GitHub repository with documentation.
8. A deployed application, if time permits.

---

# 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Neural network implementation |
| PyTorch Geometric | Graph Neural Network layers |
| RDKit | Molecular parsing and visualization |
| DeepChem | Accessing MoleculeNet datasets |
| Scikit-learn | Baseline models and evaluation |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Visualizations |
| Streamlit | Interactive web application |
| Git / GitHub | Version control and project hosting |

## Important documentation

1. [DeepChem — MoleculeNet documentation](https://deepchem.readthedocs.io/en/latest/api_reference/moleculenet.html)
2. [RDKit — Getting Started](https://www.rdkit.org/docs/GettingStartedInPython.html)
3. [PyTorch Geometric — Introduction](https://pytorch-geometric.readthedocs.io/en/latest/get_started/introduction.html)
4. [Scikit-learn — Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
5. [Streamlit documentation](https://docs.streamlit.io/)

---

# 3. Biological and Machine Learning Background

Before implementing the model, understand the concepts behind the problem.

## 3.1 BACE-1 and enzyme inhibition

BACE-1 stands for beta-site amyloid precursor protein cleaving enzyme 1.

It is an enzyme involved in processing amyloid precursor protein, which is relevant to the biological pathways studied in Alzheimer's disease.

An inhibitor is a compound that reduces the activity of an enzyme.

The objective is to identify patterns in molecular structures that are associated with BACE-1 inhibition.

You do not need extensive pharmacology knowledge. Focus on understanding:

- What BACE-1 does.
- What an enzyme is.
- What enzyme inhibition means.
- How molecular structure influences biological activity.
- What experimental activity labels represent.

## 3.2 What is IC50?

IC50 is the concentration of a compound required to inhibit a biological process by 50% under specified experimental conditions.

It is commonly used to describe the potency of an inhibitor.

Generally:
- Lower IC50 means greater inhibitory potency.
- Higher IC50 means lower inhibitory potency.

The BACE classification task already provides binary activity labels, so you do not need to create your own IC50 threshold for this project.

Be aware that experimental assay conditions can influence measured activity.

## 3.3 What is SMILES?

SMILES stands for Simplified Molecular Input Line Entry System.

It represents a molecule as a string of characters.

For example:

`CCO`

This represents ethanol.

Other examples:

- `C` represents methane.
- `CC` represents ethane.
- `O` represents water.

SMILES strings encode information about atoms, bonds, and molecular structure.

RDKit can convert these strings into molecular structures that can be visualized and processed.

## 3.4 Why use Graph Neural Networks?

Traditional machine learning algorithms generally expect fixed-length numerical feature vectors.

However, molecules have variable numbers of atoms and bonds.

A graph is a natural representation of a molecule:

- Nodes represent atoms.
- Edges represent chemical bonds.
- Node features describe atomic properties.
- Edge features describe bond properties.

A Graph Neural Network learns representations of these molecular graphs by repeatedly exchanging information between connected atoms.

This allows the model to learn relationships between atoms and their surrounding chemical environments.

---

# 4. Four-Week Development Roadmap

# WEEK 1 — Biology, Dataset Exploration, and Preprocessing

**Days 1–7**

**Goal:** Understand the biological problem, obtain the dataset, and create a pipeline that converts molecules into graph representations.

## Day 1 — Understand the biological problem

Research:

- What BACE-1 does.
- Its relationship to amyloid precursor protein.
- What enzyme inhibitors are.
- What IC50 measures.
- How experimental drug activity is measured.

Write a short description of the biological problem for your eventual README.

Suggested learning resource:

[NCBI — BACE1 information](https://www.ncbi.nlm.nih.gov/gene/23621)

Deliverable:
- A short biological background section for the project.

## Day 2 — Download and explore the dataset

Use the BACE classification dataset from MoleculeNet.

The dataset contains approximately 1,500 compounds, including:

- SMILES representations.
- Binary activity labels.
- Experimental activity information.

Dataset resource:

[DeepChem — MoleculeNet](https://deepchem.readthedocs.io/en/latest/api_reference/moleculenet.html)

Recommended approach:

Use DeepChem's dataset-loading functionality to obtain the BACE classification dataset.

Explore the resulting data using Pandas.

Investigate:

1. Total number of compounds.
2. Number of active compounds.
3. Number of inactive compounds.
4. Distribution of molecular sizes.
5. Missing values.
6. Invalid SMILES strings.
7. Duplicate compounds.

Create some initial visualizations:

- Bar chart showing active versus inactive compounds.
- Histogram of the number of atoms per molecule.
- Examples of molecular structures.

Deliverable:
- A dataset exploration notebook.

## Days 3–4 — Learn molecular graphs and RDKit

Learn how to convert a SMILES string into a molecular graph.

Recommended resource:

[RDKit — Getting Started](https://www.rdkit.org/docs/GettingStartedInPython.html)

The preprocessing pipeline should perform the following operations:

1. Accept a SMILES string.
2. Parse the string using RDKit.
3. Validate that the molecule is chemically interpretable.
4. Extract atoms.
5. Extract bonds.
6. Generate numerical atom features.
7. Generate numerical bond features.
8. Convert everything into a PyTorch Geometric graph.

### Suggested atom features

| Feature | Description |
|---|---|
| Atomic number | Chemical element |
| Degree | Number of directly connected atoms |
| Formal charge | Charge of the atom |
| Hybridization | Hybridization state |
| Aromaticity | Whether the atom is aromatic |
| Number of hydrogens | Attached hydrogen count |

### Suggested bond features

| Feature | Description |
|---|---|
| Bond type | Single, double, triple, aromatic |
| Conjugation | Whether the bond is conjugated |
| Ring membership | Whether the bond belongs to a ring |
| Stereochemistry | Bond stereochemistry |

For a first implementation, use categorical encodings for the features where appropriate.

### Graph representation

Each molecule should become a PyTorch Geometric `Data` object containing:

- `x`: Atom feature matrix.
- `edge_index`: Graph connectivity.
- `edge_attr`: Bond feature matrix.
- `y`: Activity label.

Remember that molecular bonds are generally represented as bidirectional edges, so each chemical bond should be represented in both directions.

For a molecule with N atoms and F atom features:

`x.shape = [N, F]`

For a molecule with E directed edges:

`edge_index.shape = [2, E]`

`edge_attr.shape = [E, B]`

Where B is the number of bond features.

Deliverable:
- A reusable molecular graph conversion function.
- Several visualized examples of molecular graphs.

## Days 5–6 — Preprocess and split the dataset

Convert all valid molecules into graph objects.

Then split the data into:

- Training: 80%.
- Validation: 10%.
- Testing: 10%.

### Important: Use scaffold splitting

Do not rely exclusively on random splitting.

A random split may place structurally similar molecules in both training and testing sets, making the model appear more effective than it really is.

Scaffold splitting separates compounds according to their underlying molecular scaffolds.

This gives a more challenging and realistic evaluation of whether the model generalizes to structurally different molecules.

Use the same split for the baseline and GNN to make their results comparable.

Important considerations:

- Fix the random seed.
- Avoid duplicate molecules across splits.
- Check class distributions.
- Keep the test set untouched until final evaluation.
- Do not tune hyperparameters using test results.

If using DeepChem's scaffold splitter, verify that your final split proportions and class distributions are reasonable.

Deliverable:
- A reproducible preprocessing and dataset splitting pipeline.

## Day 7 — Sanity checks

Before moving on, verify that the preprocessing pipeline works correctly.

Checklist:

- [ ] Load a SMILES string.
- [ ] Convert the SMILES into an RDKit molecule.
- [ ] Visualize the molecular structure.
- [ ] Extract atom features.
- [ ] Extract bond features.
- [ ] Construct a PyTorch Geometric graph.
- [ ] Batch multiple graphs together.
- [ ] Verify that labels are correct.
- [ ] Confirm that training, validation, and testing sets are separate.

**Week 1 deliverable:** A clean molecular dataset and a reproducible graph preprocessing pipeline.

---

# WEEK 2 — Baseline Model and Graph Neural Network

**Days 8–14**

**Goal:** Implement a traditional machine learning model, build your GNN, and train both models.

## Days 8–9 — Build a traditional machine learning baseline

Before implementing a GNN, establish a baseline.

Recommended model:

**Random Forest classifier using Morgan fingerprints.**

### What are Morgan fingerprints?

Morgan fingerprints encode molecular structures into fixed-length numerical vectors.

They capture information about local molecular environments and chemical substructures.

This allows traditional machine learning algorithms to process molecules without requiring graph neural networks.

Suggested implementation:

1. Convert each SMILES string into an RDKit molecule.
2. Generate Morgan fingerprints.
3. Convert fingerprints into numerical arrays.
4. Train a Random Forest classifier.
5. Evaluate using the validation set.

Suggested starting parameters:

- Fingerprint radius: 2.
- Fingerprint size: 2048 bits.
- Random Forest estimators: 300.
- Random state: fixed for reproducibility.

Use these as starting values, not necessarily the final configuration.

Resources:

[RDKit — Fingerprint documentation](https://www.rdkit.org/docs/GettingStartedInPython.html)

[Scikit-learn — Random Forest](https://scikit-learn.org/stable/modules/ensemble.html#forest)

Deliverable:
- A working Random Forest baseline.
- Initial validation performance.

## Days 10–12 — Implement the Graph Neural Network

This is the central technical component of the project.

Recommended architecture:

**Graph Isomorphism Network with Edge Features (GINE).**

GINE is a good choice because it can incorporate both atom and bond features.

### Architecture

Input molecular graph:

- Atom feature matrix.
- Bond connectivity.
- Bond feature matrix.

↓

GINE convolution layer 1:

- Hidden dimension: 128.
- ReLU activation.
- Batch normalization.

↓

GINE convolution layer 2:

- Hidden dimension: 128.
- ReLU activation.
- Batch normalization.

↓

Global mean pooling:

- Combine individual atom embeddings into a single molecular embedding.

↓

Fully connected layer:

- Hidden dimension: 128.
- ReLU activation.
- Dropout: 0.2.

↓

Output layer:

- One logit representing the predicted activity score.

Use `BCEWithLogitsLoss` for binary classification.

### Suggested initial hyperparameters

| Parameter | Starting value |
|---|---:|
| GNN architecture | GINE |
| Convolution layers | 2 |
| Hidden dimensions | 128 |
| Dropout | 0.2 |
| Learning rate | 0.001 |
| Optimizer | Adam |
| Batch size | 32 |
| Maximum epochs | 100 |
| Loss function | BCEWithLogitsLoss |

These are starting points. Adjust based on validation performance.

### Training process

For each training epoch:

1. Load a batch of molecular graphs.
2. Pass the graphs through the GNN.
3. Calculate predicted logits.
4. Calculate binary cross-entropy loss.
5. Backpropagate gradients.
6. Update model parameters.
7. Evaluate validation loss.

Save the best model checkpoint based on validation performance.

Use early stopping to avoid wasting time on a model that has stopped improving.

Suggested patience: 10–15 epochs.

Recommended learning resource:

[PyTorch Geometric — Introduction](https://pytorch-geometric.readthedocs.io/en/latest/get_started/introduction.html)

Deliverable:
- A working GINE-based molecular classifier.
- Training and validation loss plots.
- Saved model checkpoint.

## Days 13–14 — Train and debug

Experiment with a small number of hyperparameters.

Suggested experiments:

| Experiment | Hidden dimensions | Layers | Dropout |
|---|---:|---:|---:|
| A | 64 | 2 | 0.2 |
| B | 128 | 2 | 0.2 |
| C | 128 | 3 | 0.2 |
| D | 128 | 2 | 0.4 |

Keep the validation set as your basis for model selection.

Investigate:

- Training versus validation loss.
- Overfitting.
- Learning rate sensitivity.
- Whether the model learns meaningful patterns.
- Whether class imbalance affects predictions.

Do not spend too much time trying to achieve an arbitrary accuracy target.

**Week 2 deliverable:** A trained GNN, a traditional baseline, and reproducible training code.

---

# WEEK 3 — Model Evaluation and Explainability

**Days 15–21**

**Goal:** Evaluate your models properly, compare their performance, and investigate why the GNN makes particular predictions.

## Days 15–16 — Evaluate the models

Evaluate your final selected models on the held-out test set.

Recommended metrics:

### ROC-AUC

Measures how effectively the model distinguishes active from inactive compounds across classification thresholds.

This should be your primary metric.

### PR-AUC

Measures the precision-recall trade-off.

Particularly useful if the active and inactive classes are imbalanced.

### Accuracy

Percentage of compounds classified correctly.

### Precision

Of the compounds predicted to be active, how many are actually active?

### Recall

Of the compounds that are actually active, how many does the model identify?

### F1-score

Harmonic mean of precision and recall.

Also generate:

- ROC curve.
- Precision-recall curve.
- Confusion matrix.
- Classification report.

Use the same test split for both models.

## Days 17–18 — Compare models

Create a results table.

| Model | Test ROC-AUC | Test PR-AUC | Test F1 |
|---|---:|---:|---:|
| Random Forest | Your result | Your result | Your result |
| GNN | Your result | Your result | Your result |

Investigate:

- Does the GNN outperform the baseline?
- Does it generalize to structurally different compounds?
- Does it overfit?
- Which compounds are frequently misclassified?
- Does changing the architecture affect performance?

Do not assume that the GNN must outperform Random Forest.

A well-explained result showing that a traditional model performs better is still scientifically meaningful.

Because the dataset is relatively small, consider repeating experiments with a few different random seeds if time permits. This helps distinguish genuine performance differences from variation caused by the split or training process.

## Days 19–20 — Add model explainability

This is an opportunity to make the project more interesting.

The objective is to understand which parts of a molecular structure influence a prediction.

Recommended methods:

### Option 1: GNNExplainer

Identifies important subgraphs and features associated with a model's prediction.

This is a natural fit for molecular graph models.

Documentation:

[PyTorch Geometric — Explainability](https://pytorch-geometric.readthedocs.io/en/latest/modules/explain.html)

### Option 2: Integrated Gradients

Measures how much input features contribute to a model prediction relative to a baseline input.

This can be useful for examining atom-level feature importance.

### Desired output

For an example molecule, your application should ideally display:

- Original molecular structure.
- Predicted activity.
- Important atoms or molecular substructures highlighted.
- Explanation of what the highlighted regions represent.

Important: Feature attribution explains model behaviour, not necessarily the actual biochemical mechanism of inhibition.

## Day 21 — Finalize analysis and visualizations

Create the following figures:

1. Dataset class distribution.
2. Training and validation loss.
3. ROC curves for both models.
4. Precision-recall curves.
5. Confusion matrix.
6. Model comparison chart.
7. Example molecular explanation.

Write a short analysis of your findings.

**Week 3 deliverable:** A thoroughly evaluated model, model comparison, and explainability visualizations.

---

# WEEK 4 — Application Development and Deployment

**Days 22–30**

**Goal:** Turn the model into a usable application and prepare the repository for your resume.

## Days 22–24 — Build a Streamlit application

Build an interface that allows users to enter a molecule's SMILES representation and receive a prediction.

### Suggested application layout

**Section 1: Molecular input**

- Text input for SMILES.
- Example molecules.
- Predict button.

**Section 2: Molecular visualization**

- Draw the molecule using RDKit.
- Display the molecular structure.

**Section 3: Prediction**

- Predicted activity class.
- Predicted probability score.
- Model information.

**Section 4: Explainability**

- Highlight important atoms or substructures.
- Display a short explanation of the model attribution.

### Application workflow

1. User enters a SMILES string.
2. Application validates the string.
3. RDKit converts it into a molecular structure.
4. Graph preprocessing converts it into a PyTorch Geometric object.
5. The trained GNN performs inference.
6. The application displays the prediction and molecular visualization.

Suggested resource:

[Streamlit documentation](https://docs.streamlit.io/)

## Days 25–26 — Add software engineering features

This is particularly important because you want the project to demonstrate software engineering skills in addition to machine learning.

Implement:

### Input validation

- Reject empty inputs.
- Detect invalid SMILES.
- Handle molecules that cannot be converted into graphs.
- Display useful error messages.

### Code organization

Keep the following components separate:

- Data preprocessing.
- Molecular graph construction.
- Model architecture.
- Model training.
- Model evaluation.
- Model inference.
- User interface.

### Testing

Write unit tests for:

- Valid SMILES conversion.
- Invalid SMILES handling.
- Graph construction.
- Correct tensor dimensions.
- Model output dimensions.
- Prediction pipeline.

### Performance

- Load the trained model once rather than on every prediction.
- Use evaluation mode during inference.
- Disable gradient calculations during inference.
- Cache appropriate application resources.

## Days 27–28 — Deployment

Deploy the application using Streamlit Community Cloud or another suitable hosting platform.

Resource:

[Streamlit Community Cloud](https://streamlit.io/cloud)

Prepare:

- `requirements.txt`
- Trained model checkpoint.
- Inference pipeline.
- Application entry point.
- Instructions for local installation.

Test the deployed application using multiple molecules.

If the model checkpoint or dependency requirements make hosting difficult, prioritize a reproducible local application rather than sacrificing the project to deployment issues.

## Days 29–30 — Final polish and documentation

Prepare your GitHub repository.

Your README should include:

### 1. Project overview

Explain the biological problem and the objective.

### 2. Biological background

Briefly explain BACE-1 and enzyme inhibition.

### 3. Dataset

Describe:

- MoleculeNet BACE dataset.
- Number of compounds.
- Input features.
- Classification labels.
- Data splitting methodology.

### 4. Methodology

Explain:

- SMILES parsing.
- Molecular graph construction.
- Atom and bond features.
- Random Forest baseline.
- GNN architecture.
- Training procedure.

### 5. Results

Include:

- Evaluation metrics.
- Performance comparison.
- Training curves.
- Confusion matrix.
- Example predictions.

### 6. Explainability

Describe how the model identifies influential molecular features.

### 7. Application screenshots

Include screenshots of the Streamlit interface.

### 8. Limitations

Discuss:

- Small dataset size.
- Generalization to new molecular scaffolds.
- Experimental assay variability.
- Lack of clinical validation.
- Limitations of model explanations.

### 9. Installation instructions

Explain how someone can reproduce the project locally.

**Week 4 deliverable:** A polished, documented, and preferably deployed molecular activity prediction application.

---

# 5. Suggested GitHub Repository Structure

Organize your project as follows:

```text
drug-activity-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_molecular_graphs.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_gnn_training.ipynb
│   └── 05_model_evaluation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── graph_builder.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── predict.py
│
├── app/
│   └── streamlit_app.py
│
├── models/
│   └── best_model.pt
│
├── tests/
│   ├── test_preprocessing.py
│   └── test_prediction.py
│
├── results/
│   └── figures/
│
├── requirements.txt
└── README.md
```

### Organization principles

- Use notebooks for exploration and experimentation.
- Move reusable functionality into `src/`.
- Separate training and inference code.
- Keep the application independent of the training notebooks.
- Avoid committing large raw datasets unnecessarily.
- Keep model checkpoints and dependency versions documented.
- Use Git commits throughout the project.

---

# 6. Learning Resources — Recommended Order

Rather than reading every documentation page, follow these resources as you reach each stage of the project.

| Order | Resource | What to learn |
|---|---|---|
| 1 | [MoleculeNet / DeepChem](https://deepchem.readthedocs.io/en/latest/api_reference/moleculenet.html) | Dataset and molecular ML workflow |
| 2 | [RDKit](https://www.rdkit.org/docs/GettingStartedInPython.html) | SMILES, molecular structures, atom and bond features |
| 3 | [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/en/latest/get_started/introduction.html) | Graph representation and GNN implementation |
| 4 | [PyTorch Geometric Explainability](https://pytorch-geometric.readthedocs.io/en/latest/modules/explain.html) | Model explanations |
| 5 | [Scikit-learn Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) | Classification metrics |
| 6 | [Streamlit](https://docs.streamlit.io/) | Interactive application development |

Recommended priority:

Spend the most time on RDKit, PyTorch Geometric, and understanding the dataset.

These are the most important new technical concepts in the project.

---

# 7. Project Milestone Tracker

## Week 1 — Data and preprocessing

- [ ] Understand BACE-1 and enzyme inhibition.
- [ ] Download the BACE dataset.
- [ ] Explore the dataset using Pandas.
- [ ] Visualize molecular structures using RDKit.
- [ ] Extract atom features.
- [ ] Extract bond features.
- [ ] Convert molecules into graph objects.
- [ ] Implement scaffold splitting.
- [ ] Verify preprocessing and graph dimensions.

## Week 2 — Machine learning

- [ ] Generate Morgan fingerprints.
- [ ] Train Random Forest baseline.
- [ ] Implement GINE architecture.
- [ ] Implement training loop.
- [ ] Train the GNN.
- [ ] Track training and validation loss.
- [ ] Experiment with hyperparameters.
- [ ] Save the best model checkpoint.

## Week 3 — Evaluation

- [ ] Calculate ROC-AUC.
- [ ] Calculate PR-AUC.
- [ ] Calculate precision, recall, and F1.
- [ ] Generate ROC and PR curves.
- [ ] Generate confusion matrix.
- [ ] Compare Random Forest and GNN.
- [ ] Investigate misclassified molecules.
- [ ] Implement explainability.
- [ ] Document experimental results.

## Week 4 — Application and documentation

- [ ] Build Streamlit interface.
- [ ] Implement SMILES input validation.
- [ ] Display molecular structures.
- [ ] Connect trained GNN to application.
- [ ] Display predictions.
- [ ] Add explainability visualizations.
- [ ] Write unit tests.
- [ ] Deploy application.
- [ ] Write README.
- [ ] Add screenshots.
- [ ] Finalize GitHub repository.

---

# 8. What to Prioritize If Time Runs Short

The project has several components, but they are not equally important.

### Must-have features

1. Working BACE dataset preprocessing pipeline.
2. Molecular graph representation.
3. Random Forest baseline.
4. Trained GNN.
5. Proper test evaluation.
6. Well-documented GitHub repository.

### High-priority additions

1. Interactive Streamlit application.
2. Molecular structure visualization.
3. Training and evaluation plots.
4. Unit tests.
5. Model comparison.

### Optional extensions

1. GNNExplainer or Integrated Gradients.
2. Multiple GNN architectures.
3. Additional molecular properties.
4. More advanced application visualizations.
5. Docker containerization.
6. Cloud deployment.

**My recommendation:** If you fall behind, prioritize a functioning model, rigorous evaluation, and a polished application over advanced explainability or additional model architectures.

---

# 9. Final Resume Entry

Once completed, the project could be described on your resume as follows:

**Molecular Activity Prediction Using Graph Neural Networks**

*Python, PyTorch, PyTorch Geometric, RDKit, Scikit-learn, Streamlit*

- Developed a Graph Neural Network to predict BACE-1 inhibitor activity from molecular structures using atom-level and bond-level features.
- Implemented molecular graph preprocessing and scaffold-based dataset splitting to evaluate generalization to structurally distinct compounds.
- Benchmarked GNN performance against a Random Forest classifier using Morgan molecular fingerprints and evaluated predictive performance using ROC-AUC and PR-AUC.
- Built an interactive Streamlit application for molecular visualization, activity prediction, and model explainability.

Update these bullets with your actual results and implemented features once the project is complete.

---

# 10. Final Recommendations

A few things to keep in mind throughout the month:

**1. Don't spend too long learning the biology.**

You need enough background to understand BACE-1 inhibition, IC50, and the dataset labels. You do not need to become an expert in medicinal chemistry.

**2. Don't spend the entire month tuning the GNN.**

A working application with a properly evaluated model is more valuable as a portfolio project than a marginally better ROC-AUC buried in a notebook.

**3. Don't assume the GNN will outperform Random Forest.**

The comparison itself is valuable. Make sure you understand and can explain the results.

**4. Focus on reproducibility.**

Use fixed seeds, document dependencies, preserve the test split, and make your results easy for another developer to reproduce.

**5. Treat this as a software engineering project as well as an ML project.**

Good architecture, testing, documentation, input validation, and deployment will help distinguish this project from a typical machine learning tutorial.

## Your first task

Start by setting up the GitHub repository and Python environment.

Then:

1. Install RDKit, PyTorch, PyTorch Geometric, DeepChem, and the other dependencies.
2. Load the BACE dataset.
3. Inspect the first 10–20 molecules.
4. Visualize their molecular structures using RDKit.
5. Examine the activity labels.

Once you can successfully load and visualize molecules, you'll have a concrete foundation to build on.

**The ultimate goal:** By the end of 30 days, have a complete, reproducible, interactive drug activity prediction application that demonstrates your ability to apply neural networks to a real biological problem.