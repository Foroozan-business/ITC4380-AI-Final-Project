# ITC4380 – Artificial Intelligence Principles

## Final Project – December 2026

**Student:** Hosseini
**Student ID:** 271395
**Programming Language:** Python
**Development Environment:** Visual Studio Code and Jupyter Notebook

## 1. Project Overview

This project implements two artificial intelligence solutions:

- Q1: Circuit Fault Diagnosis
- Q2: Disease Prediction using Machine Learning

Both solutions include documented Python code, data processing,
algorithm implementation, evaluation, and result visualisation.

## 2. Q1 – Circuit Fault Diagnosis

The objective is to identify up to two faulty logic gates in
combinational digital circuits and determine the correct outputs.

### Methods

- Directed acyclic graph representation
- Depth-first search and path mapping
- Topological sorting
- Logic gate simulation
- Stuck-at-0 and stuck-at-1 fault modelling
- Exhaustive diagnosis search
- Structural search-space reduction
- Parallel bitwise simulation
- Failure-rate-based diagnosis ranking
- Component replacement recommendations
- Circuit graph visualisation
- Computation time analysis

### Results

| Parameter | Result |
|---|---:|
| Circuits analysed | 7 |
| Logic gate types | 6 |
| Total gate instances | 1285 |
| Observations | 206 |
| Valid diagnoses, including no fault | 12 |
| Recommended component replacements | 11 |
| Corrected output values | 274 |
| Mapped structural paths | 70 |
| Diagnosis verification | Successful |
| Simulated repair verification | Successful |

The six supported logic gate types are AND, OR, NOT, XOR,
NAND and NOR.

The largest circuit requires approximately three minutes
to complete the diagnosis search on the development machine.
Execution time depends on the hardware.

## 3. Q2 – Disease Prediction

The objective is to predict a disease using patient symptoms,
age and sex through a supervised machine learning model.

### Methods

- Duplicate removal from training data
- Patient ID integrity checks
- Data cleaning and preprocessing
- Missing-value handling
- Feature encoding
- Stratified training and validation split
- Random Forest classification
- Hyperparameter tuning
- Classification performance evaluation
- Confusion matrix visualisation
- Computational complexity analysis
- Disease prediction function

### Final Model Configuration

| Parameter | Value |
|---|---:|
| Algorithm | Random Forest |
| Number of trees | 300 |
| Maximum depth | 30 |
| Minimum samples per leaf | 3 |
| Bootstrap | False |
| Random state | 42 |
| Processed features | 102 |
| Disease classes | 35 |

### Dataset Summary

| Dataset | Records |
|---|---:|
| Original training dataset | 5162 |
| Removed training duplicates | 292 |
| Cleaned training dataset | 4870 |
| Model training subset | 3896 |
| Validation subset | 974 |
| Original testing dataset | 725 |

### Final Testing Results

| Metric | Result |
|---|---:|
| Accuracy | 80.83% |
| Macro Precision | 83.72% |
| Macro Recall | 80.60% |
| Macro F1-score | 80.74% |
| Correct predictions | 586 |
| Incorrect predictions | 139 |

### Limitations

The supplied testing dataset was retained without removing
any records or modifying the original CSV file.

A total of 25 patient IDs overlap between the supplied
training and testing datasets. This may affect the
independence of the evaluation.

The testing dataset was also evaluated during an earlier
development version of the project.

The disease prediction model is intended for educational
purposes and has not been clinically validated.

## 4. Repository Structure

| File | Description |
|---|---|
| Hosseini_271395_Q1.ipynb | Circuit fault diagnosis notebook |
| Hosseini_271395_Q2.ipynb | Disease prediction notebook |
| c1.json – c7.json | Seven circuit datasets |
| ITC4380_Q2_train.csv | Disease training dataset |
| ITC4380_Q2_test.csv | Disease testing dataset |
| requirements.txt | Required Python libraries |
| README.md | Project documentation |

## 5. Required Libraries

- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- NetworkX

To install the required libraries locally:

```bash
pip install -r requirements.txt
```

## 6. Running the Project in Google Colab

### Q1 – Circuit Fault Diagnosis

[Open Q1 in Google Colab](https://colab.research.google.com/github/Foroozan-business/ITC4380-AI-Final-Project/blob/main/Hosseini_271395_Q1.ipynb)

### Q2 – Disease Prediction

[Open Q2 in Google Colab](https://colab.research.google.com/github/Foroozan-business/ITC4380-AI-Final-Project/blob/main/Hosseini_271395_Q2.ipynb)

Instructions:

1. Open the required notebook using the link above.
2. Connect to a Python runtime.
3. Select Runtime and then Run all.
4. The required datasets are automatically downloaded
   from GitHub if they are not available locally.
5. Review the generated results and visualisations.

No manual dataset upload is required.

## 7. Running the Project in Visual Studio Code

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Install the Python and Jupyter extensions.
4. Select a compatible Python environment.
5. Install the required Python libraries.
6. Open the Q1 or Q2 notebook.
7. Select Run All.
8. Review the results.

## 8. Conclusion

Q1 demonstrates graph-based reasoning, fault diagnosis,
heuristic ranking and optimised search techniques.

Q2 demonstrates supervised machine learning, data
preprocessing, hyperparameter tuning and classification
performance evaluation.

Both solutions demonstrate practical applications of
artificial intelligence principles.

## 9. Academic Purpose

This project was developed for the ITC4380 Artificial
Intelligence Principles course for academic and
educational purposes.
