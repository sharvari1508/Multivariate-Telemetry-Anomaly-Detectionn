# Multivariate-Telemetry-Anomaly-Detectionn

# Project Description

This project focuses on detecting unusual patterns and unexpected behaviour in multivariate time-series telemetry data. Telemetry data contains information collected from systems, such as server performance and industrial equipment.

The main aim is to identify abnormal activities or potential system failures using machine learning techniques. The project will also focus on evaluating anomaly detection models using suitable time-series evaluation metrics.

We will compare point-adjusted and unadjusted evaluation scores to understand how evaluation methods can affect model performance. A random baseline will also be used to demonstrate the limitations of point-adjusted F1 scores.

The overall goal is to develop and evaluate a reliable anomaly detection approach that can identify unusual system behaviour while reducing false alerts.


# Why We Selected This Project

We selected this project because anomaly detection is an important application of machine learning in real-world systems. Modern servers and industrial equipment continuously generate telemetry data, and detecting unusual behaviour at an early stage can help prevent system failures and performance issues.

We are interested in understanding how machine learning can identify abnormal patterns in data and how different evaluation methods affect the accuracy of anomaly detection systems.

Through this project, we aim to gain practical knowledge of time-series analysis, machine learning, and model evaluation while developing a useful solution for detecting unusual system behaviour.

# Proposed Methodology

We plan to solve this problem using the following steps:

1. Dataset Collection: Collect multivariate time-series telemetry data from publicly available datasets such as AIOps KPI or SWaT and WADI datasets.

2. Data Preprocessing: Clean the dataset, handle missing values, and prepare the data for analysis.

3. Exploratory Data Analysis: Study the data and identify patterns, trends, and unusual behaviour.

4. Model Development: Apply anomaly detection techniques using machine learning and deep learning models, such as PyOD-based methods, LSTM Autoencoder, and Transformer-based detectors.

5. Model Evaluation: Evaluate the models using appropriate time-series metrics. Compare point-adjusted and unadjusted scores and include a random baseline.

6. Result Analysis: Analyse the model performance and measure the number of alerts generated per day to understand the possibility of false alerts.

7. Visualization: Present the detected anomalies and model evaluation results using graphs and visualizations.


# Research Papers and References

1. Towards a Rigorous Evaluation of Time-Series Anomaly Detection (2022)
Authors: Siwon Kim, Kukjin Choi, Hyun-Soo Choi, Byunghan Lee and Sungroh Yoon.
Research Paper: https://arxiv.org/abs/2109.05257
2. Constructing Large-Scale Real-World Benchmark Datasets for AIOps (2022)
Authors: Zeyan Li and colleagues.
Research Paper: https://arxiv.org/abs/2208.03938

# Dataset References
1. AIOps KPI Anomaly Detection Dataset
https://github.com/NetManAIOps/KPI-Anomaly-Detection

2. SWaT (Secure Water Treatment) Dataset
https://www.sutd.edu.sg/itrust/itrust-labs/datasets/dataset-characteristics/swat/

3. WADI (Water Distribution) Dataset
https://www.sutd.edu.sg/itrust/itrust-labs/datasets/dataset-characteristics/wadi/

4. Numenta Anomaly Benchmark (NAB)
https://github.com/numenta/NAB
