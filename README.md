# 👗 Fashion MNIST Image Classification using CNN, Streamlit & Docker

## 📌 Project Overview

This project implements a **Fashion MNIST Image Classification Model** using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

The model classifies grayscale clothing images into 10 different fashion categories. An interactive web application is developed using Streamlit, allowing users to upload images and view predicted clothing categories along with their confidence scores.

The application is containerized using Docker to ensure consistent execution across different environments.

## 🎯 Objectives

- Build a CNN-based image classification model.
- Perform image preprocessing and normalization.
- Classify clothing images into 10 categories.
- Integrate the trained model with Streamlit.
- Containerize the application using Docker.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow & Keras | Deep learning and CNN model |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Pillow (PIL) | Image processing |
| Streamlit | Interactive web application |
| Docker | Application containerization |
| Google Colab | Model development and training |

## 📂 Dataset

The project uses the **Fashion MNIST dataset**, which contains 70,000 grayscale images of clothing items.

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10

### Fashion Categories

1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

## 🧠 Model Architecture

A Convolutional Neural Network (CNN) is implemented using TensorFlow/Keras.

The architecture consists of:

- Input Layer: 28 × 28 grayscale images
- Conv2D Layer: 32 filters
- MaxPooling2D Layer
- Conv2D Layer: 64 filters
- MaxPooling2D Layer
- Conv2D Layer: 64 filters
- Flatten Layer
- Dense Layer: 64 neurons
- Output Layer: 10 neurons with Softmax activation

### Model Configuration

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 5
- Output: 10 fashion categories

## ⚙️ Project Workflow

1. Load the Fashion MNIST dataset.
2. Explore and visualize sample images.
3. Normalize pixel values between 0 and 1.
4. Reshape images for CNN input.
5. Build and train the CNN model.
6. Evaluate the model using test data.
7. Save the trained model.
8. Integrate the model with Streamlit.
9. Containerize the application using Docker.

## 🖥️ Streamlit Application

The Streamlit interface provides the following functionality:

- Upload clothing images.
- Preview uploaded images.
- Predict the clothing category.
- Display prediction confidence.
- Visualize class-wise prediction probabilities.

## 🐳 Docker Integration

Docker is used to containerize the Streamlit application along with its dependencies and trained model.

### Docker Commands

**1. Build Docker Image**

```bash
docker build -t fashion-mnist-app .
```

**2. Run Docker Container**

```bash
docker run -p 8501:8501 fashion-mnist-app
```

**3. Access Application**

Open the following URL in your browser:

```text
http://localhost:8501
```

## 🚀 Local Setup and Installation

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Fashion-MNIST
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

## 📁 Project Structure

```text
Fashion-MNIST/
│
├── app.py
├── traine_fashion_mnist_model.h5
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── README.md
```

## ⚠️ Limitations

- The model is trained on 28 × 28 grayscale Fashion MNIST images.
- Predictions on real-world clothing photographs may be less accurate because of differences in backgrounds, lighting, image positioning, and object appearance.
- The model is designed for the 10 predefined Fashion MNIST categories.

## 🔮 Future Enhancements

- Improve preprocessing for real-world clothing images.
- Add batch image prediction.
- Implement prediction history.
- Improve the user interface and visualizations.
- Explore more advanced CNN architectures.
- Deploy the Dockerized application to a cloud platform.

## 👩‍💻 Author

**Riya Gupta**

AI/ML Enthusiast | Deep Learning | Python

---

⭐ If you find this project useful, consider giving the repository a star!
