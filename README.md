# Stellar Luminosity Regression – Linear & Polynomial Models (From Scratch)

Repository for the homework **Stellar luminosity: Linear and Polynomial Models for Regression**.

## Structure

```
/
├── README.md
├── 01_part1_linreg_1feature.ipynb
└── 02_part2_polyreg.ipynb
```

## Requirements

- All datasets are defined inside the notebooks (hard-coded NumPy arrays).
- Allowed libraries: **Python, NumPy, Matplotlib** (inline plots).
- Not allowed: scikit-learn, statsmodels, TensorFlow/PyTorch, or any high-level regression library.

## How to run locally

1. Create and activate a virtual environment
2. Install:
   - numpy
   - matplotlib
   - jupyter
3. Open and run:
   - `01_part1_linreg_1feature.ipynb`
   - `02_part2_polyreg.ipynb`

## Notebook Analysis

### 01_part1_linreg_1feature.ipynb - Linear Regression with One Feature

This notebook implements a linear regression model to predict stellar luminosity (`L`) using a single feature (Mass `M` or Temperature `T`). It explores the fundamental concepts of gradient descent to find the optimal model parameters.

Key sections include:
- Implementation of the cost function (`J`).
- Calculation of gradient descent for `w` and `b`.
- Visualization of cost convergence over iterations.
- Scatter plots of predicted vs. actual values.

### 02_part2_polyreg.ipynb - Polynomial Regression and Multiple Features

This notebook expands linear regression to polynomial and multiple feature models to improve stellar luminosity prediction. It introduces the concept of the design matrix (`X`) to handle multiple features and polynomial terms.

The models explored are:
- **M1:** `w1*M + w2*T + b`
- **M2:** `w1*M + w2*T + w3*M^2 + b`
- **M3:** `w1*M + w2*T + w3*M^2 + w4*M*T + b`

## AWS SageMaker Execution Evidence (Mandatory)

### Upload steps (example)
1. Open **SageMaker Studio**.
2. In the left sidebar, open **File Browser**.
3. Upload:
   - `01_part1_linreg_1feature.ipynb`
   - `02_part2_polyreg.ipynb`
4. Open each notebook and run **Kernel → Restart Kernel and Run All**.

### Screenshots to include
Add screenshots (paste images below) showing:

1. **Both notebooks visible/open** in SageMaker Studio.
2. **Successful execution** (cells run + outputs visible).
3. **At least one plot rendered** in SageMaker.

<img width="1911" height="976" alt="image" src="https://github.com/user-attachments/assets/6aa1c414-2e5f-423d-b272-f40341480801" />

<img width="1912" height="996" alt="image" src="https://github.com/user-attachments/assets/18d678f8-0f30-449e-b690-e20e19ada138" />



### Comparison: Local vs. AWS SageMaker Execution

*   **Runtime Performance:** Local execution on a standard laptop is often sufficient for these small datasets. However, SageMaker provides a consistent, pre-configured environment (like the `conda_python3` kernel) that eliminates "it works on my machine" issues.
*   **Initialization:** SageMaker might take a few minutes to spin up the instance/kernel compared to near-instant startup on a local machine.
*   **Visualizations:** Matplotlib `inline` plots rendered identically in both environments, though SageMaker Studio's interface provides better integrated file management and resource monitoring for larger-scale architectural projects.
*   **Architectural Perspective:** Running in SageMaker demonstrates how model training can be offloaded to cloud resources, which is essential for scaling intelligence as a quality attribute in enterprise systems.

## Evaluation Criteria

- Correctness of implementation (loss, gradients, training loop)
- Proper use of vectorization (where required)
- Quality and completeness of plots
- Quality of explanations and interpretations
- Successful SageMaker execution documented above
- Screenshot 2: Notebook 1 executed + plots
- Screenshot 3: Notebook 2 executed + plots

### Local vs SageMaker note
Local execution offered a more immediate and familiar setup, ideal for quick development and debugging. In contrast, SageMaker, while requiring initial time to provision the environment, provides a consistent, cloud-managed kernel. We observed that the available RAM in SageMaker was more robust for potentially larger workloads, and its user interface offers integrated tools for project and resource management, which is beneficial for enterprise-scale projects.
## Author
- Raquel Selma
