# SCSE3040 — MLOps Lab Practicals

**Machine Learning Operations | B.Tech CSE, 5th Semester | Bennett University | Session 2026–27**

A collection of 13 laboratory practicals developed as part of the Machine Learning Operations (MLOps) course. All practicals follow a continuous, hands-on project focused on building a **Food Delivery Time Prediction System**.

The practicals demonstrate the progression of an end-to-end machine learning lifecycle, from model development and experiment tracking to deployment, automation, and monitoring.

## Learning Journey

The practicals follow this progression:

**Notebook → Model Development → Packaging → Experiment Tracking → API Development → Docker → Kubernetes → Logging → CI/CD → Pipeline Automation → Model Monitoring**

## Practical Overview

| No. | Practical | Focus Area |
|:---:|---|---|
| P01 | Your MLOps Workbench | Environment Setup |
| P02 | Your First Honest Model | Model Development |
| P03 | Choosing a Model Honestly | Model Evaluation and Selection |
| P04 | From Notebook to Package | Python Packaging |
| P05 | Settings in a File, Bugs Caught by a Robot | Configuration and Testing |
| P06 | Remembering Every Experiment | MLflow Experiment Tracking |
| P07 | Putting the Model Behind an Address | Model Serving and API |
| P08 | Packing the Service into a Container | Docker |
| P09 | Describing the Service to a Cluster | Kubernetes |
| P10 | Logs You Can Actually Search | Logging |
| P11 | A Robot That Checks Your Work | CI/CD with GitHub Actions |
| P12 | A Pipeline You Can Re-run | Pipeline Automation |
| P13 | Watching a Model Get Worse | Model Monitoring |


## Technologies and Tools

The repository covers the following technologies and concepts:

- **Programming:** Python
- **Development:** Jupyter Notebook
- **Experiment Tracking:** MLflow
- **Data and Model Versioning:** DVC
- **API Development:** FastAPI
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **Automation:** GitHub Actions and CI/CD
- **Testing:** Automated Testing
- **Monitoring:** Model Monitoring and Logging

## Repository Structure

```text
SCSE3040/
│
├── P01-workbench/
├── P02-first-model/
├── P03-model-choice/
├── P04-package/
├── P05-config-tests/
├── P06-mlflow/
├── P07-serving/
├── P08-docker/
├── P09-kubernetes/
├── P10-logging/
├── P11-ci/
├── P12-pipeline/
├── P13-monitoring/
│
├── data/
├── scripts/
├── README.md
├── SETUP.md
├── requirements-lock.txt
└── requirements-tools.txt
```

*Each practical has its own directory containing the corresponding learning materials and implementation files. The structure above represents the main repository organization.*

## System Requirements

| Requirement | Specification |
|---|---|
| Operating System | Windows, Linux or macOS |
| RAM | Minimum 8 GB |
| Disk Space | Approximately 3 GB free |
| Python Environment | Course virtual environment |
| GPU | Not required |
| Additional Software | Docker Desktop for P08 |

Refer to [SETUP.md](SETUP.md) for environment setup and installation instructions.

## How to Run the Practicals

1. Clone the repository:

```bash
git clone https://github.com/ravishcodes/SCSE3040.git
```

2. Navigate to the required practical directory.

3. Activate the course virtual environment and install the required dependencies as described in `SETUP.md`.

4. Launch JupyterLab from the practical directory. For example:

```bash
cd P01-workbench
jupyter lab P01.ipynb
```

5. Execute the notebook cells sequentially using **Shift + Enter**.

Follow the instructions provided in each practical notebook.

## Practical Notebook Structure

Each practical follows a consistent three-part learning approach:

**1. Walkthrough**
- Step-by-step instructions and demonstrations.
- Working examples to understand the concepts.

**2. Your Turn**
- Three hands-on tasks.
- TODO sections with hints to complete the implementation.

**3. Self-Check**
- Automated validation of completed tasks.
- PASS/FAIL results to evaluate your implementation.

## Learning Outcomes

Through these practicals, the repository demonstrates hands-on exposure to:

- Understanding the machine learning development lifecycle.
- Developing, evaluating and selecting machine learning models.
- Organizing ML code into reusable Python packages.
- Managing configurations and automated tests.
- Tracking experiments and model artifacts using MLflow.
- Deploying machine learning models through APIs.
- Containerizing applications using Docker.
- Understanding Kubernetes deployment concepts.
- Implementing application logging.
- Automating workflows using GitHub Actions.
- Building reproducible machine learning pipelines.
- Monitoring model performance and identifying degradation.

## Academic Information

| Detail | Information |
|---|---|
| Course Code | SCSE3040 |
| Course | Machine Learning Operations |
| Programme | B.Tech Computer Science and Engineering |
| Semester | 5th Semester |
| Institution | Bennett University |
| Academic Session | 2026–27 |
| Practicals | 13 |

## Faculty Contact

**Dr. Gaurav Tripathi**  
Assistant Professor, School of Computer Science Engineering and Technology (SCSET)  
Bennett University

- **Email:** [gaurav.tripathi@bennett.edu.in](mailto:gaurav.tripathi@bennett.edu.in)
- **LinkedIn:** [Dr. Gaurav Tripathi](https://www.linkedin.com/in/gauravt50/)

---

**Repository:** [github.com/ravishcodes/SCSE3040](https://github.com/ravishcodes/SCSE3040)

*This repository documents laboratory practicals completed as part of the SCSE3040 academic coursework at Bennett University.*
