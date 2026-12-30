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

# Technological Stack

- Programming Language: Python
- Machine Learning: PyOD, Merlion / TODS
- Deep Learning: PyTorch
- Models: LSTM Autoencoder, Transformer
- Streaming Processing: River
- Data Processing: Pandas, NumPy
- Visualization: Matplotlib
- Development Tools: Jupyter Notebook, Google Colab, GitHub

# Expected Outcomes
1. Develop a system to detect anomalies in multivariate time-series data.
2. Identify unusual patterns in server and industrial telemetry.
3. Compare different machine learning and deep learning models.
4. Evaluate models using point-adjusted and unadjusted metrics.
5. Visualize detected anomalies and analyse false alerts.
6. Improve the reliability of anomaly detection.
   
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
