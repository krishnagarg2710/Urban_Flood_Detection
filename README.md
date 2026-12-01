# 🌊 Urban Flood Detection and Depth Prediction

### A Comparative Study Using Deep Learning and Machine Learning

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange?logo=pytorch)](https://pytorch.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-ML-green)](https://xgboost.readthedocs.io/)

## 📌 Project Overview

Urban flooding is a major challenge for modern cities. Heavy rainfall, surface characteristics, terrain elevation and drainage infrastructure can contribute to water accumulation and urban inundation.

This project explores machine learning and deep learning techniques for **urban flood detection and maximum flood-depth prediction** using geospatial and rainfall information.

The project implements and compares six model approaches:

- Convolutional Neural Network (CNN)
- Graph Neural Network (GNN)
- Hybrid CNN-GNN
- Logistic Regression
- Random Forest
- XGBoost

The objective is to identify flooded regions, estimate maximum flood depth and compare the predictive performance of different algorithms.

## 🎯 Project Objectives

- Detect flooded and non-flooded regions in urban environments.
- Predict maximum flood depth for individual grid cells.
- Study the effectiveness of CNN and GNN architectures for spatial flood prediction.
- Explore whether combining CNN and GNN improves prediction performance.
- Compare deep learning models with traditional machine learning algorithms.
- Evaluate models using independent test scenarios.

## 📂 Dataset

This project uses the **UrbanFlood24-Lite dataset**.

The dataset contains simulated urban flood information, rainfall descriptors and geospatial features.

### Input features

| Feature | Description |
|---|---|
| Absolute DEM | Digital elevation information |
| Imperviousness | Surface imperviousness information |
| Manhole | Manhole/drainage-related spatial information |
| Rainfall | 18 rainfall descriptor values |

The input representation contains **21 channels**:

- 3 geospatial channels
- 18 rainfall channels

Each input sample has a spatial resolution of `128 × 128`.

### Prediction targets

**1. Flood classification**

A binary classification task:

- 0 — Non-flooded
- 1 — Flooded

**2. Flood-depth prediction**

A regression task that predicts the maximum flood depth at each grid cell over the simulation period.

The flood-depth target is calculated by taking the maximum value across the temporal dimension of the flood simulation data.

## 🧠 Models Implemented

### 1. Convolutional Neural Network (CNN)

A U-Net-like CNN architecture is implemented to learn spatial patterns from geospatial and rainfall inputs.

It uses convolutional layers, an encoder-decoder structure and skip connections.

It produces two outputs:

- Flood classification
- Maximum flood-depth prediction

### 2. Graph Neural Network (GNN)

The urban grid is represented as a graph.

- Each grid cell represents a graph node.
- Each node contains 21 input features.
- Four-neighbour connectivity represents spatial relationships.
- GraphSAGE-style layers aggregate neighbouring node information.

The GNN learns spatial relationships between neighbouring grid cells.

### 3. Hybrid CNN-GNN

The hybrid architecture combines convolutional feature extraction with graph-based message passing.

Workflow:

1. CNN extracts spatial features.
2. CNN feature maps are converted into graph-node features.
3. GraphSAGE layers aggregate neighbourhood information.
4. Classification and regression heads generate predictions.

The purpose is to investigate whether combining local spatial feature extraction and graph connectivity improves flood prediction.

### 4. Traditional Machine Learning

The following algorithms are also implemented:

- Logistic Regression — flood classification
- Ridge Regression — flood-depth regression
- Random Forest Classifier and Regressor
- XGBoost Classifier and Regressor

These models provide traditional machine-learning baselines for comparison.

## ⚙️ Methodology

The project follows this workflow:

1. Load the UrbanFlood24-Lite dataset.
2. Extract geospatial and rainfall features.
3. Construct 21-channel input tensors.
4. Generate maximum flood-depth and binary flood targets.
5. Normalize input features using training-set statistics.
6. Divide rainfall scenarios into training, validation and test sets.
7. Train CNN, GNN and Hybrid CNN-GNN models.
8. Train traditional machine-learning models.
9. Evaluate all models on held-out test scenarios.
10. Compare classification and regression performance.

### Dataset split

| Partition | Samples |
|---|---:|
| Training | 18 |
| Validation | 6 |
| Testing | 12 |
| **Total** | **36** |

The split uses separate rainfall configurations for training, validation and testing. All three locations are represented across the partitions.

## 📊 Evaluation Metrics

### Classification metrics

- Accuracy
- Precision
- Recall
- F1-score
- Intersection over Union (IoU)

### Regression metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Wet-pixel MAE
- Wet-pixel RMSE

Wet-pixel metrics evaluate depth errors only on cells with positive ground-truth flood depth.

## 🏆 Final Test Results

The following table presents the experimental results obtained on the held-out test dataset.

| Model | Accuracy | F1-score | IoU | Depth MAE | Depth RMSE |
|---|---:|---:|---:|---:|---:|
| **CNN** | **0.8759** | **0.8641** | **0.7607** | 0.0665 | 0.1686 |
| GNN | 0.6241 | 0.6629 | 0.4958 | 0.0847 | 0.2016 |
| Hybrid CNN-GNN | 0.7447 | 0.7009 | 0.5395 | 0.0745 | 0.1944 |
| Logistic Regression | 0.6327 | 0.6632 | 0.4961 | 0.1043 | 0.2025 |
| **Random Forest** | 0.7250 | 0.7304 | 0.5753 | **0.0612** | **0.1391** |
| XGBoost | 0.7160 | 0.7183 | 0.5605 | 0.0732 | 0.1558 |

*Note: Logistic Regression is used for classification and Ridge Regression for depth prediction. Their results are grouped in the same row for compact presentation.*

### Key findings

- **CNN achieved the best flood classification performance**, with an F1-score of 0.8641.
- **Random Forest achieved the best depth prediction performance**, with an MAE of 0.0612 and RMSE of 0.1391.
- The Hybrid CNN-GNN model improved upon the standalone GNN in the reported classification and depth metrics.
- Combining CNN and GNN did not outperform CNN for classification or Random Forest for depth estimation.

These findings indicate that the best model depends on the prediction objective.

## 📈 Visualizations

The project includes visual analysis of model predictions and performance:

1. Actual versus predicted flood-depth maps.
2. CNN and Random Forest prediction maps.
3. Absolute depth-error maps.
4. Confusion matrices for classification models.
5. Model comparison charts for accuracy, F1-score, MAE and RMSE.
6. Scenario-wise test performance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Numerical operations and array processing |
| Pandas | Data handling and result analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| PyTorch | CNN, GNN and Hybrid model implementation |
| Scikit-learn | Traditional ML algorithms and evaluation |
| XGBoost | Gradient-boosting models |
| Google Colab | Notebook execution and experimentation |
| GitHub | Project version control and sharing |

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Open the repository:
   https://github.com/krishnagarg2710/Urban_Flood_Detection

2. Open `predictfloodmodel.ipynb`.

3. Select **Open in Colab** if available, or download the notebook and upload it to Google Colab.

4. Upload or mount the UrbanFlood24-Lite dataset in the expected directory structure.

5. Execute the notebook cells in order.

6. Review training histories, model predictions, evaluation metrics and visualizations.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/krishnagarg2710/Urban_Flood_Detection.git
```

Navigate to the project directory:

```bash
cd Urban_Flood_Detection
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn
pip install torch scikit-learn xgboost
pip install jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `predictfloodmodel.ipynb` and execute the cells.

**Important:** The dataset must be obtained separately and placed in the directory structure expected by the notebook. The notebook may require Google Colab-specific path adjustments when running locally.

## 🔬 Research Significance

This project provides a comparative experimental study of spatial deep-learning and traditional machine-learning approaches for urban flood prediction.

It demonstrates that:

- CNNs can effectively learn spatial patterns for flood-extent classification.
- Graph neural networks provide an alternative way to represent spatial neighbourhood relationships.
- Hybrid architectures can combine convolutional features and graph message passing.
- Traditional ensemble methods can be competitive for flood-depth regression.
- Classification and depth prediction should be evaluated as separate objectives.

## ⚠️ Limitations

- The experiment uses a relatively small number of scenario samples.
- The same three locations are represented in training, validation and testing.
- The models predict maximum flood depth rather than the complete temporal evolution of flooding.
- The rainfall representation does not explicitly model sequential temporal dynamics.
- Further evaluation on geographically unseen locations is required.

The reported results should be interpreted as experimental findings on the selected dataset subset, not as evidence of operational flood-warning readiness.

## 🔮 Future Improvements

- Test on additional rainfall scenarios and urban locations.
- Explore ConvLSTM and Transformer-based architectures.
- Improve graph construction using drainage-network information.
- Investigate physics-informed neural networks.
- Improve high-depth flood prediction.
- Add uncertainty estimation and model explainability.
- Evaluate computational efficiency and inference time.

## 📚 Dataset and References

- **UrbanFlood24 dataset:** https://holmescao.github.io/datasets/urbanflood24
- **Project repository:** https://github.com/krishnagarg2710/Urban_Flood_Detection

Please refer to the original dataset publication and its citation instructions when using the dataset in research work.

## 👨‍💻 Author

**Krishna Garg**

GitHub: [@krishnagarg2710](https://github.com/krishnagarg2710)

---

⭐ If you find this project useful, consider giving the repository a star.

*This project was developed for academic and research purposes to explore machine-learning approaches for urban flood detection and depth prediction.*
