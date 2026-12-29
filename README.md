# 📰 AI Fake News Detection System

An AI-powered Fake News Detection System that predicts whether a news headline or article is **REAL** or **FAKE** using Machine Learning. Users can enter news text or upload an image containing news text. The system extracts text from images using OCR and classifies it using a trained machine learning model.

## 🚀 Project Features

- **Text-Based Detection:** Enter a news headline or complete article to predict whether it is real or fake.
- **Image-Based Detection:** Upload an image or screenshot containing news text.
- **OCR Text Extraction:** Uses Tesseract OCR to extract text from uploaded images.
- **Machine Learning Prediction:** Uses TF-IDF and Logistic Regression to classify news.
- **Interactive Interface:** Built using Gradio with separate tabs for text and image detection.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Tesseract OCR
- Pytesseract
- Gradio
- Pickle

## 📂 Dataset

The project uses the Real and Fake News dataset from Kaggle.

**Dataset Link:**  
https://www.kaggle.com/datasets/razanaqvi14/real-and-fake-news

The dataset contains two CSV files:

- `Fake.csv` – Fake news articles
- `True.csv` – Real news articles

The dataset includes columns such as title, text, subject, and date.

## ⚙️ Machine Learning Model

The project uses a Machine Learning pipeline consisting of:

1. **TF-IDF Vectorizer:** Converts news text into numerical features.
2. **Logistic Regression:** Classifies the news as REAL or FAKE.

### Model Performance

The model achieved approximately **99.04% accuracy** on the held-out test set used during training.

| Metric | Result |
|---|---:|
| Accuracy | 99.04% |
| Training Split | 80% |
| Testing Split | 20% |

*Note: This result is based on a random split of the supplied dataset. It does not guarantee the same performance on new or real-world news. The model identifies patterns in its training data; it does not independently verify news claims.*

## 🖥️ How to Run the Project

### Step 1: Open Google Colab

Open [Google Colab](https://colab.research.google.com/).

### Step 2: Upload the Notebook

Upload `FakeNewsDetection.ipynb` to Google Colab.

### Step 3: Upload the Dataset

When prompted by the notebook, upload:

- `Fake.csv`
- `True.csv`

### Step 4: Run the Code

Run all notebook cells in order. The notebook will:

- Load and preprocess the dataset.
- Train the machine learning model.
- Evaluate model performance.
- Save the trained model.
- Launch the Gradio application.

### Step 5: Use the Application

The application provides two options:

**Text News Detection**
- Enter a news headline or article.
- Click the prediction button.
- View the REAL or FAKE result.

**Image News Detection**
- Upload a news screenshot or image.
- The system extracts text using OCR.
- The extracted text is passed to the trained model.
- View the prediction result.


## ⚠️ Limitations

- The model depends on the quality and coverage of its training dataset.
- OCR accuracy may be affected by blurry images, unusual fonts, or poor lighting.
- The prediction is a machine learning classification, not a verified fact-check.
- Model confidence scores should not be interpreted as the probability that a news story is true.

## 🔮 Future Enhancements

- Integrate fact-checking APIs.
- Support multiple languages.
- Improve image text extraction.
- Use transformer-based NLP models.
- Add source credibility analysis.



This project is created for educational and academic purposes.
