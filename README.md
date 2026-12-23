# Sutraveskh

### Graph-Based Financial Fraud Intelligence Using Temporal Anomaly Detection

<p align="center">

**An open-source research and engineering project for identifying suspicious financial transaction patterns and interconnected networks through graph-based and temporal anomaly detection.**

</p>

---

## Overview

**Sutraveskh** is an experimental financial fraud intelligence system designed to investigate suspicious transaction patterns, anomalous financial relationships, and potentially coordinated fraudulent activities using graph-based machine learning and temporal anomaly detection.

Traditional fraud detection approaches often evaluate financial transactions individually, relying on transaction attributes and historical patterns. However, sophisticated fraudulent activities may involve multiple interconnected accounts, customers, merchants, and transactions. These relationships can reveal suspicious structures that are difficult to identify through transaction-level analysis alone.

Sutraveskh addresses this research challenge by representing financial transactions as interconnected graph structures and investigating how graph intelligence and temporal behavioural analysis can improve fraud detection.

The system aims to combine conventional machine learning baselines, graph-based anomaly detection, temporal behavioural intelligence, and explainable risk assessment within a modular architecture.

## Problem Statement

Financial fraud is an evolving problem involving increasingly complex transaction patterns and interconnected financial relationships.

Conventional transaction-level detection approaches may struggle to identify:

- Coordinated fraudulent activities involving multiple accounts.
- Suspicious relationships between financial entities.
- Unusual transaction structures and network patterns.
- Behavioural changes that emerge over time.
- Fraudulent activities that appear legitimate when individual transactions are examined independently.

A graph-based representation provides a way to investigate these relationships collectively, while temporal analysis introduces the ability to examine how transaction behaviour and financial networks evolve.

Sutraveskh explores the combination of these approaches to develop a more comprehensive financial fraud intelligence framework.

## Project Objectives

- Develop a structured financial transaction data acquisition and preprocessing pipeline.
- Represent financial entities and transaction relationships using graph structures.
- Establish conventional machine learning models as fraud detection baselines.
- Investigate structural, node-level, and edge-level graph anomalies.
- Explore graph neural networks and graph representation learning.
- Implement temporal transaction graph representations and behavioural analysis.
- Detect suspicious transaction frequency, volume, and relationship changes.
- Integrate multiple detection outputs into a unified fraud risk assessment framework.
- Develop explainability mechanisms for interpreting suspicious activity.
- Build interactive transaction graph visualizations and investigation interfaces.
- Establish reproducible experimentation, evaluation, and deployment workflows.

## System Architecture

Sutraveskh follows a modular architecture in which individual components handle specific stages of the fraud intelligence pipeline.

```mermaid
flowchart TD
    A["Financial Transaction Data"] --> B["Data Acquisition & Preprocessing"]
    B --> C["Transaction Graph Construction"]

    B --> D["Baseline Fraud Detection"]
    C --> E["Graph-Based Anomaly Detection"]
    C --> F["Temporal Anomaly Detection"]

    D --> G["Fraud Intelligence & Risk Scoring"]
    E --> G
    F --> G

    G --> H["Explainability & Network Investigation"]
    H --> I["Graph Visualization"]
    H --> J["Fraud Intelligence Dashboard"]

    I --> K["Sutraveskh Application"]
    J --> K
```

### Core Components

| Component | Responsibility |
|---|---|
| Data acquisition and preprocessing | Acquire, validate, clean, and transform financial transaction data. |
| Transaction graph construction | Represent financial entities and transaction relationships as graph structures. |
| Baseline fraud detection | Establish conventional machine learning benchmarks. |
| Graph-based anomaly detection | Identify suspicious nodes, edges, structures, and interconnected networks. |
| Temporal anomaly detection | Analyze evolving transaction patterns and behavioural changes. |
| Fraud intelligence and risk scoring | Combine detection outputs and prioritize suspicious activity. |
| Explainability and investigation | Provide interpretable detection results and relationship-based investigation. |
| Visualization and dashboard | Present transaction networks, risk indicators, and analytical findings. |

## Detection Methodologies

Sutraveskh investigates multiple complementary approaches to financial fraud detection.

### 1. Conventional Machine Learning

Traditional machine learning models will establish baseline performance against which graph-based approaches can be evaluated.

Potential approaches include:

- Logistic Regression
- Random Forest
- Gradient Boosting
- Other suitable supervised classification methods

### 2. Graph-Based Anomaly Detection

Financial transaction networks will be represented through graph structures consisting of entities and their relationships.

The project investigates:

- Structural graph anomaly detection.
- Node-level anomaly detection.
- Edge-level anomaly detection.
- Suspicious neighbourhood and network patterns.
- Graph representation learning.
- Graph Neural Networks (GNNs).

Potential architectures and techniques include:

- Graph Convolutional Networks (GCN).
- Graph Attention Networks (GAT).
- GraphSAGE.
- Node2Vec and DeepWalk.

### 3. Temporal Anomaly Detection

Temporal analysis will investigate how financial transaction behaviour and relationships change over time.

Potential approaches include:

- Temporal transaction graph representations.
- Time-based transaction behavioural features.
- Transaction frequency and volume anomaly detection.
- Sequential behavioural analysis.
- Evolving relationship detection.
- Temporal graph learning.

### 4. Fraud Intelligence and Explainability

Detection outputs from different methodologies will be integrated into a unified fraud intelligence framework.

Planned capabilities include:

- Unified fraud risk scoring.
- Suspicious entity and transaction prioritization.
- Detection output integration.
- Feature importance and model interpretability.
- Graph-based anomaly explanations.
- Suspicious network investigation.

These methodologies are research directions under investigation, not claims of already implemented functionality.

## Technology Stack

The following technologies are candidates for the project's development. The final stack will be determined as implementation progresses.

| Technology | Intended Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computation |
| Pandas | Data manipulation and preprocessing |
| Scikit-learn | Conventional machine learning and evaluation |
| NetworkX | Graph construction and structural analysis |
| PyTorch | Deep learning implementation |
| PyTorch Geometric | Graph neural networks and graph learning |
| Matplotlib / Seaborn | Exploratory data analysis and static visualizations |
| Plotly | Interactive data visualization |
| Streamlit or an equivalent framework | Dashboard and application interface |
| Git & GitHub | Version control and project collaboration |

## Dataset Considerations

Sutraveskh requires financial transaction datasets containing sufficient information to investigate transaction behaviour and relationships between financial entities.

Potential datasets for research and experimentation include:

| Dataset | Research Relevance |
|---|---|
| IEEE-CIS Fraud Detection | Transaction-level fraud classification and feature analysis. |
| PaySim | Synthetic mobile money transactions with account identifiers and timestamps. |
| Credit Card Fraud Detection | Transaction-level fraud detection and classification benchmarks. |

Dataset selection will depend on:

- Availability of entity identifiers and transaction relationships.
- Availability of timestamps and temporal information.
- Presence of fraud labels or suitable evaluation targets.
- Data quality and completeness.
- Suitability for graph construction and temporal analysis.
- Licensing and research usage conditions.

Dataset availability, licensing, and suitability must be verified before use.

## Evaluation Strategy

The effectiveness of Sutraveskh will be evaluated through comparative experiments involving conventional, graph-based, and temporal fraud detection approaches.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision | Measures the proportion of predicted fraudulent cases that are actually fraudulent. |
| Recall | Measures the proportion of actual fraudulent cases successfully identified. |
| F1-score | Balances precision and recall. |
| ROC-AUC | Evaluates classification performance across decision thresholds. |
| PR-AUC | Evaluates precision-recall trade-offs, particularly under class imbalance. |

Additional evaluation considerations include:

- False-positive rates.
- Detection threshold selection.
- Computational efficiency.
- Model generalization.
- Temporal data leakage prevention.
- Performance across different transaction periods.
- Comparative evaluation and ablation studies.

## Repository Structure

The repository is expected to follow a modular structure as development progresses.

```text
Sutraveskh/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── docs/
│   ├── architecture/
│   ├── research/
│   └── methodology/
│
├── notebooks/
│   ├── exploratory_analysis/
│   ├── graph_analysis/
│   └── experiments/
│
├── src/
│   └── sutraveskh/
│       ├── data/
│       ├── preprocessing/
│       ├── graph/
│       ├── baselines/
│       ├── detection/
│       ├── temporal/
│       ├── intelligence/
│       ├── explainability/
│       └── visualization/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── evaluation/
│
├── configs/
│
├── scripts/
│
├── .gitignore
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── README.md
└── requirements.txt
```

*Note: This is the proposed repository organization. Directories and modules will be introduced as the corresponding components are implemented.*

## Getting Started

Sutraveskh is under active development. The following instructions describe the intended local setup workflow; commands and dependencies may evolve as the implementation progresses.

### Prerequisites

- Python 3.10 or a compatible version supported by the selected dependencies.
- Git.
- pip.
- A code editor such as Visual Studio Code or PyCharm.

### 1. Clone the repository

```bash
git clone https://github.com/rpiyushdev-it/Sutraveskh.git
```

### 2. Navigate to the project directory

```bash
cd Sutraveskh
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install dependencies

Once the project's dependency file is established:

```bash
pip install -r requirements.txt
```

### 6. Begin development

Follow the repository documentation and open GitHub issues for implementation-specific instructions.

*Note: A complete executable application and end-to-end pipeline are not yet assumed to be available.*

## Development Roadmap

Sutraveskh is organized into eight development milestones.

| Milestone | Focus |
|---|---|
| M0 | Research foundation and system architecture |
| M1 | Financial data acquisition and preprocessing |
| M2 | Transaction graph construction engine |
| M3 | Baseline fraud detection and graph analytics |
| M4 | Graph-based anomaly detection engine |
| M5 | Temporal anomaly detection and behavioural intelligence |
| M6 | Fraud intelligence, explainability and evaluation |
| M7 | Integration, visualization and deployment |

The complete development lifecycle is tracked through the [Sutraveskh GitHub Project](https://github.com/users/rpiyushdev-it/projects/6/views/1).

## Contributing

Contributions from developers, researchers, students, and individuals interested in financial fraud detection and graph machine learning are welcome.

Potential contribution areas include:

- Research and literature reviews.
- Financial dataset analysis and preprocessing.
- Graph construction and analysis.
- Machine learning and anomaly detection.
- Temporal graph learning.
- Explainability and fraud intelligence.
- Visualization and dashboard development.
- Testing, documentation, and optimization.

Before contributing:

1. Explore the repository and understand its architecture.
2. Review open issues and the development roadmap.
3. Read the contribution guidelines.
4. Discuss significant architectural or methodological changes before implementation.
5. Submit focused, documented, and testable contributions.

For questions, research discussions, and technical collaboration, visit the repository's **GitHub Discussions**.

## Research Considerations and Limitations

Sutraveskh is an experimental research and engineering project.

Its detection outputs are intended to identify potentially suspicious activities and provide analytical indicators. An anomaly score or model prediction does not independently establish that a transaction or entity is fraudulent.

The effectiveness of the system will depend on dataset quality, available entity relationships, fraud-label reliability, temporal coverage, model assumptions, and evaluation methodology.

Particular attention will be given to:

- Class imbalance and limited fraud examples.
- False-positive reduction.
- Data leakage during temporal evaluation.
- Model generalization across transaction environments.
- Explainability and interpretability.
- Privacy and responsible handling of financial data.

## Security

Please do not disclose real financial account information, personally identifiable information, credentials, or confidential transaction records in public issues or discussions.

For security-related concerns, follow the instructions in the repository's `SECURITY.md` file.

## License

This project is licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for details.

## Acknowledgements

Sutraveskh builds upon research and developments in:

- Financial fraud detection.
- Graph theory and network science.
- Graph neural networks.
- Temporal machine learning.
- Anomaly detection.
- Explainable artificial intelligence.

We acknowledge the researchers, open-source developers, dataset providers, and communities whose work contributes to these fields.

---

<p align="center">

**Sutraveskh**

*Exploring financial fraud through connected intelligence.*

</p>
