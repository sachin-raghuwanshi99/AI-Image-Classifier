# 🖼️ AI Image Classifier

An AI-powered image classification web application built using **Python, TensorFlow, and Streamlit**. Upload an image and let a pre-trained MobileNetV2 deep learning model identify its contents.

## 🚀 Features

- Upload images in JPG and PNG formats.
- Classify images using the pre-trained MobileNetV2 model.
- Display the top 3 predicted categories.
- Show prediction confidence scores in percentage.
- Real-time image analysis through a simple interface.
- Cached model loading for improved performance.

## 🛠️ Technologies Used

- **Python** – Application development.
- **TensorFlow / Keras** – Deep learning and image classification.
- **MobileNetV2** – Pre-trained ImageNet classification model.
- **OpenCV** – Image resizing and processing.
- **NumPy** – Numerical operations and array manipulation.
- **Streamlit** – Interactive web application.
- **Pillow** – Image loading and processing.

## 📂 Project Structure

```text
Image-Classifier/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/sachin-raghuwanshi99/AI-Image-Classifier
```

### 2. Navigate to the project directory

```bash
cd Image-Classifier
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
uv run streamlit run main.py
```

The application will open in your browser.

## 🧠 How It Works

1. The user uploads an image through the Streamlit interface.
2. The image is loaded using Pillow.
3. OpenCV resizes the image to 224 × 224 pixels.
4. MobileNetV2 preprocessing prepares the image for the model.
5. The pre-trained MobileNetV2 model analyzes the image.
6. The `decode_predictions()` function identifies the top three predicted categories.
7. The application displays the predictions along with their confidence scores.

## 📚 Model Information

This project uses **MobileNetV2**, a lightweight convolutional neural network pre-trained on the ImageNet dataset.

It supports classification across 1,000 ImageNet categories.

## 🔮 Future Improvements

- Support additional image formats.
- Display prediction results with visual charts.
- Improve the user interface and experience.
- Add image history and download functionality.
- Deploy the application online.

## 👨‍💻 Author

**Sachin Raghuwanshi**

- GitHub: [sachin-raghuwanshi99](https://github.com/sachin-raghuwanshi99)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/sachin-raghuwanshi-ba2709361/)

---

If you find this project useful, consider giving it a ⭐ on GitHub!