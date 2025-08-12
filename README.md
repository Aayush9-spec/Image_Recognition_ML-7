# 🖼 Image Recognition using CNN & Transfer Learning

## 📌 Project Overview
This project demonstrates the complete workflow of building an **image recognition system** using **Convolutional Neural Networks (CNNs)** and **Transfer Learning** in Python.  
It includes:
- Loading and preprocessing image data.
- Training a CNN model from scratch.
- Enhancing performance with transfer learning using popular pre-trained models like **MobileNetV2**, **ResNet**, and **VGG**.
- Evaluating model performance using accuracy, confusion matrix, and classification reports.

The project is implemented in **Google Colab** and uses the **MNIST dataset** for handwritten digit recognition.

---

## 🛠 Features
- **Data Loading**: Uses `TensorFlow` to load MNIST dataset.
- **Preprocessing**: Normalization, reshaping, and visualization.
- **CNN Model**: Custom convolutional layers for digit classification.
- **Model Evaluation**: Accuracy tracking, loss curves, confusion matrix.
- **Transfer Learning**: Fine-tuning pre-trained models for improved accuracy.
- **Visualization**: Sample predictions and training graphs.

---

## 📂 Dataset
The project uses the **MNIST Handwritten Digits Dataset**:
- **60,000** training images
- **10,000** testing images
- Images are **28x28 grayscale** digits (0–9).

Dataset source: [MNIST Dataset on Kaggle](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)

---

## 📊 Results
| Model              | Accuracy |
|--------------------|----------|
| Custom CNN         | ~98%     |
| MobileNetV2 (TL)   | ~99%+    |

---

## 📦 Requirements
- Python 3.x
- TensorFlow / Keras
- Matplotlib
- OpenCV (optional for image processing)
- NumPy
- Seaborn

Install dependencies:
```bash
pip install tensorflow matplotlib opencv-python seaborn numpy
````

---

## ▶ How to Run

1. **Clone the repository**:

```bash
git clone https://github.com/yourusername/Image_Recognition.git
cd Image_Recognition
```

2. **Open in Google Colab**:

   * Click the **"Open in Colab"** badge at the top of the notebook.
3. **Run all cells** to train and evaluate the model.

---

## 📌 Future Improvements

* Experiment with different datasets (CIFAR-10, Fashion MNIST).
* Implement real-time webcam digit recognition.
* Deploy the model as a web app.

---

## 📜 License

This project is licensed under the MIT License.

---

## 📧 Contact

**Aayush Kumar Singh**
🔗 [GitHub Profile](https://github.com/Aayush9-spec)
** [LinkedIn Profile](www.linkedin.com/in/aayush-kumar-singh-929981236)
