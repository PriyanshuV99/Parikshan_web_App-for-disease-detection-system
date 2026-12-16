# 🌱 Parikshan – Crop Disease Detection System

## 📌 Project Overview

**Parikshan** is an AI-powered Crop Disease Detection System developed using Machine Learning and Deep Learning techniques. The primary objective of this project is to help identify plant diseases at an early stage by analyzing images of plant leaves.

The system uses deep learning-based image classification models to detect crop diseases from uploaded leaf images and provides predictions to help users understand the health condition of their crops.

## 🎯 Objectives

- To develop an automated system for detecting crop diseases using leaf images.
- To apply Machine Learning and Deep Learning techniques to agricultural problems.
- To classify healthy and diseased plant leaves using CNN-based architectures.
- To support early disease detection and improve agricultural decision-making.
- To provide a user-friendly web interface for uploading images and viewing predictions.

## 🚀 Key Features

- **Image-Based Disease Detection:** Upload plant leaf images to identify potential diseases.
- **Deep Learning Models:** Utilizes CNN-based architectures for image classification.
- **Image Preprocessing:** Performs image resizing, normalization, and augmentation.
- **Automated Prediction:** Generates disease predictions based on the uploaded image.
- **Web Application:** Provides an interactive interface using Flask.
- **Agricultural Support:** Helps users identify crop health issues at an early stage.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Deep Learning | CNN |
| Deep Learning Framework | TensorFlow, Keras |
| Models | VGG16, VGG19, ResNet50 |
| Image Processing | OpenCV, PIL |
| Web Framework | Flask |
| Frontend | HTML, CSS |
| Development Tools | Jupyter Notebook, VS Code |

## 🧠 Model Architecture

The project explores deep learning architectures for image classification:

- **CNN:** Used for extracting important visual features from plant leaf images.
- **VGG16:** A convolutional neural network architecture used for image classification.
- **VGG19:** A deeper CNN architecture explored for disease classification.
- **ResNet50:** Uses residual connections to learn deeper image representations.

## ⚙️ Project Workflow

1. **Dataset Collection:** Collect plant leaf images containing healthy and diseased samples.
2. **Data Preprocessing:** Resize images, normalize pixel values, and prepare the dataset.
3. **Data Augmentation:** Apply transformations to improve model generalization.
4. **Model Training:** Train deep learning models using the prepared dataset.
5. **Model Evaluation:** Evaluate model performance using suitable classification metrics.
6. **Model Integration:** Integrate the trained model into a Flask web application.
7. **Disease Prediction:** Upload a leaf image and generate the predicted disease class.

## 📂 Project Structure

```text
Parikshan/
│
├── dataset/
│   ├── train/
│   └── test/
│
├── models/
│   └── trained_model
│
├── static/
│   ├── css/
│   └── images/
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── app.py
├── requirements.txt
└── README.md
```

*Note: Update the folder structure according to your actual repository.*

## 💻 Installation and Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Parikshan
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the application**

```bash
python app.py
```

**7. Open the application**

```text
http://127.0.0.1:5000/
```

## 🔍 Expected Outcome

The application allows users to upload plant leaf images and receive disease classification predictions through a web interface. It demonstrates how AI and Deep Learning can be applied to agricultural challenges.

## 🔮 Future Enhancements

- Integrate more crop varieties and disease categories.
- Improve prediction accuracy through advanced deep learning models.
- Add multilingual support for farmers.
- Provide disease prevention and treatment recommendations.
- Deploy the application on a cloud platform.

## 👨‍💻 Author

**Priyanshu Verma**

- GitHub: https://github.com/PriyanshuV99
- LinkedIn: https://linkedin.com/in/priyanshu-verma567095268

## ⭐ Acknowledgements

This project was developed as an initiative to explore the application of Artificial Intelligence, Machine Learning, and Deep Learning in the agricultural domain.

