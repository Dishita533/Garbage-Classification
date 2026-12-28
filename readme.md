# Smart Garbage Classification Using Deep Learning

## 📌 Project Overview

Smart Garbage Classification is an AI-based waste identification system designed to classify garbage images into different categories using Convolutional Neural Networks (CNN).

The project integrates a trained deep learning model with a Flask web application, allowing users to upload garbage images and receive classification results through an interactive webpage.

## 🚀 Features

- Automatic garbage image classification
- Image upload and prediction
- Garbage category identification
- Prediction confidence percentage
- User-friendly web interface
- Integration of deep learning with Flask
- Supports multiple waste categories

## 🗑️ Garbage Categories

- Plastic
- Paper
- Cardboard
- Glass
- Metal
- Trash

## 🛠️ Technologies Used

- Python
- TensorFlow and Keras
- Convolutional Neural Network (CNN)
- Flask
- HTML
- CSS
- NumPy
- Pillow
- Jupyter Notebook

## 📂 Project Structure

```text
Garbage-Classification/
│
├── app.py
├── classify.ipynb
├── model/
│   └── garbage_classification_model.h5
├── templates/
│   ├── about.html
│   ├── index.html
│   └── classify.html
│   ├── team.html
├── static/
│   ├── css/
│   ├── Images/
│   ├── javascript/
│   └── uploads/
├── requirements.txt
├── class_names.json
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Garbage-Classification.git
```

Navigate to the project folder:

```bash
cd Smart-Garbage-Classification
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open your browser:

http://127.0.0.1:5000

## 💡 How It Works

1. The user uploads a garbage image.
2. The image is preprocessed.
3. The trained CNN model analyses the image.
4. The model predicts the garbage category.
5. The predicted category and confidence are displayed on the webpage.

## 📊 Dataset

Dataset: [Garbage Classification Dataset – Kaggle](https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification)

## 🌱 Project Objective

To promote smart waste management, recycling, environmental sustainability, and automated garbage segregation using artificial intelligence.

## 🔮 Future Enhancements

- Real-time webcam classification
- Mobile application integration
- Automatic smart dustbin integration
- Classification history
- Recycling recommendations
- Improved model accuracy

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome.