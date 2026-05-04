# 🫁 Pneumonia Detection from Chest X-ray

A deep learning web application that detects **Pneumonia** from chest X-ray images using a fine-tuned **ResNet18** model.

This project demonstrates a complete **end-to-end machine learning pipeline**, from data preprocessing to deployment.

---

## 🚀 Features

* Upload chest X-ray images for analysis
* Predicts **Normal** or **Pneumonia**
* Real-time inference using a trained deep learning model
* Clean and interactive UI built with Streamlit

---

## 🧠 Model Details

* **Model:** ResNet18 (pretrained on ImageNet)
* **Technique:** Transfer Learning
* **Modification:** Final fully connected layer adapted for binary classification
* **Loss Function:** CrossEntropyLoss
* **Optimizer:** Adam

---

## 📊 Performance

| Metric           | Value |
| ---------------- | ----- |
| Accuracy         | ~95%  |
| Pneumonia Recall | ~96%  |
| False Negatives  | 32    |

> ⚠️ In medical AI, minimizing false negatives is critical.
> This model achieves ~96% recall on Pneumonia cases, helping reduce missed diagnoses.

---



## ⚙️ Installation & Usage

```bash
git clone https://github.com/saadhussain01/Pneumonia-Detection
cd pneumonia-detection
pip install -r requirements.txt
streamlit run app.py
```

---

## 📁 Project Structure

```
pneumonia-detection/
│
├── app.py              # Streamlit app
├── train.py            # Model training script
├── src/                # Source code (model, utils, etc.)
├── requirements.txt
├── README.md
```

---

## 📂 Dataset

This project uses the **Chest X-ray dataset from Kaggle**.

> ⚠️ Dataset is not included due to size limitations.

Download it from Kaggle and place it in the appropriate directory before training.

---

## 🧠 Model File

> ⚠️ The trained model file (`.pth`) is not included due to size constraints.

To train the model locally:

```bash
python train.py
```

---

## 🌐 Live Demo

🚧 Coming soon — deployment in progress

---

## 🚀 Future Improvements

* Further reduce false negatives
* Add prediction confidence scores
* Deploy the app online (Streamlit Cloud / Hugging Face Spaces)
* Improve model generalization with more diverse data

---

## 🧠 Key Learnings

* Built a complete ML pipeline from data preprocessing to deployment
* Gained hands-on experience with **transfer learning (ResNet18)**
* Understood the importance of **recall in medical AI systems**
* Developed and deployed a real-time ML application using Streamlit

---

## 👨‍💻 About Me

I’m a Computer Science student and aspiring **AI/ML Engineer** with a strong interest in building real-world intelligent systems.

* 💡 Interested in Machine Learning, Deep Learning, and NLP
* 🛠️ Experience in Python, TensorFlow/PyTorch, and Web Development
* 🚀 Currently building projects to break into the AI industry
* 🌍 Goal: Become a high-impact AI/Software Engineer and work internationally

---

## 📬 Connect With Me

* GitHub: *(https://github.com/saadhussain01)*

---

⭐ If you found this project useful, consider giving it a star!
