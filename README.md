# 📧 Spam Email Detection using TensorFlow

This project builds a deep learning model to classify emails as **Spam** or **Ham (Not Spam)** using **TensorFlow**.

---

## 🚀 Steps Involved
- Data loading & preprocessing  
- Text cleaning (stopwords, punctuation removal, tokenization)  
- Train-Test split  
- Vectorization using `Tokenizer`  
- Deep Learning model with TensorFlow/Keras  
- Model training & evaluation  

---

## 📂 Dataset
Dataset used: [Spam/Ham Dataset](https://raw.githubusercontent.com/justmarkham/DAT8/master/data/sms.csv)  

---

## 🛠️ Tech Stack
- Python 🐍  
- TensorFlow / Keras  
- NumPy, Pandas  
- Matplotlib / Seaborn  

---

## ⚡ How to Run
```bash
# Clone this repository
git clone https://github.com/your-username/spam-detection-tensorflow.git

# Navigate to project
cd spam-detection-tensorflow

# Install dependencies
pip install -r requirements.txt

# Run the script
python spam_detection.py
📊 Model Accuracy
✔️ Achieved ~97% accuracy on test data

📸 Sample Output
vbnet
Copy code
Input: "Congratulations! You have won a free ticket."
Prediction: Spam ✅

Input: "Hey, are we still meeting tomorrow?"
Prediction: Ham ✅
🙌 Contribution
Pull requests are welcome! For major changes, please open an issue first.
