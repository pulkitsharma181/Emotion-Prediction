# 😊 Emotion Prediction Using Deep Learning

### NLP | Deep Learning | BiGRU | TensorFlow | FastAPI

An NLP-based Deep Learning project that identifies human emotions from text using an advanced **Bidirectional Gated Recurrent Unit (BiGRU)** neural network.

The model analyzes text and predicts one of six emotions: sadness, joy, love, anger, fear, and surprise.

## 🚀 Project Overview

The objective of this project is to build a text-based emotion classification system using Recurrent Neural Networks (RNNs).

Different neural network architectures were explored and compared, including Simple RNN, LSTM, GRU, and Bidirectional GRU.

The final BiGRU model is integrated with FastAPI to provide real-time emotion predictions through a web interface.

## 🎯 Key Features

- Text Preprocessing and Cleaning
- Natural Language Processing (NLP)
- Exploratory Data Analysis (EDA)
- Text Tokenization and Sequence Padding
- RNN, LSTM and GRU Model Comparison
- Bidirectional GRU Architecture
- Class Weight Balancing
- Early Stopping
- Model Evaluation and Confusion Matrix
- FastAPI Model Deployment
- Interactive Web Interface
- Emotion Prediction with Confidence Scores

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Deep Learning | TensorFlow, Keras |
| NLP | Tokenization, Text Preprocessing |
| Model Architecture | RNN, LSTM, GRU, BiGRU |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Model Storage | Keras, Pickle |
| Environment | Jupyter Notebook |

## 📊 Dataset

**Emotion Dataset – Hugging Face**

Source: [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion)

The dataset contains text samples categorized into six emotion classes:

- 😢 Sadness
- 😄 Joy
- ❤️ Love
- 😠 Anger
- 😨 Fear
- 😲 Surprise

The dataset provides training and testing splits for developing and evaluating the classification models.

## 🧠 Deep Learning Workflow

1. Dataset Loading using Hugging Face Datasets
2. Exploratory Data Analysis (EDA)
3. Text Preprocessing
4. Tokenization using Keras Tokenizer
5. Sequence Padding
6. Class Weight Calculation
7. Model Training and Comparison
8. RNN, LSTM and GRU Implementation
9. Advanced Bidirectional GRU Development
10. Model Evaluation
11. Model and Tokenizer Serialization
12. FastAPI Deployment

## 🤖 Model Architecture

This project explores four different neural network architectures:

**1. Simple RNN**
- Basic recurrent neural network for sequential text processing.

**2. LSTM (Long Short-Term Memory)**
- Designed to capture long-term dependencies in text.

**3. GRU (Gated Recurrent Unit)**
- Uses gating mechanisms to learn sequential patterns.

**4. Bidirectional GRU (BiGRU)**
- Processes text in both forward and backward directions.
- Captures contextual information from both sides of a sequence.
- Uses embedding layers and dropout regularization.

**Final Model:** Advanced Bidirectional GRU.

## ⚙️ Model Configuration

| Parameter | Configuration |
|---|---|
| Vocabulary Size | 10,000 |
| Maximum Sequence Length | 50 |
| Embedding Dimension | 300 |
| Dropout | 0.5 |
| Batch Size | 32 |
| Early Stopping | Enabled |
| Class Weighting | Balanced |

## 📈 Model Evaluation

The project evaluates the final model using:

- Confusion Matrix
- Normalized Confusion Matrix
- Test Loss
- Test Accuracy
- Class-wise prediction analysis

The notebook also explores class imbalance and prediction bias across emotion categories.

## 📁 Project Structure

```text
Emotion-Prediction/
│
├── Artifacts/
│   ├── BiGRU_Model.keras
│   └── tokenizer.pkl
│
├── notebooks/
│   └── final_clean.ipynb
│
├── static/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── main.py
├── requirements.txt
├── runtime.txt
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pulkitsharma181/Emotion-Prediction
```

### 2. Navigate to the Project

```bash
cd Emotion-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the FastAPI Application

```bash
uvicorn main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

### 6. API Documentation

Explore and test API endpoints using Swagger UI:

```text
http://127.0.0.1:8000/docs
```

## 🔌 API Endpoints

**1. Homepage**

```text
GET /
```

Loads the emotion prediction web interface.

**2. Health Check**

```text
GET /health
```

Checks server status and model loading status.

**3. Emotion Prediction**

```text
POST /predict
```

Example Input:

```json
{
  "text": "I feel so happy and excited today!"
}
```

Example Response:

```json
{
  "text": "I feel so happy and excited today!",
  "predicted_emotion": "joy",
  "confidence": 0.95,
  "all_probabilites": {
    "sadness": 0.01,
    "joy": 0.95,
    "love": 0.01,
    "anger": 0.01,
    "fear": 0.01,
    "surprise": 0.01
  }
}
```

*Example response values are illustrative, not measured model output.*

## 🔮 Future Improvements

- Improve classification performance across all emotion categories.
- Experiment with Transformer-based NLP architectures.
- Explore BERT and other pretrained language models.
- Improve minority-class emotion prediction.
- Deploy the application to a cloud platform.
- Enhance the user interface and prediction visualization.

## 👨‍💻 Author

**Pulkit Sharma**

Aspiring Data Analyst | AI & Machine Learning Enthusiast

Interested in Deep Learning, NLP, Generative AI, and Data Science.

---

⭐ If you find this project interesting, don't forget to star the repository!

**Teaching Machines to Understand Human Emotions.**