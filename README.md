# 🩺 Diabetes Prediction Web App using Streamlit

> A beginner-friendly Machine Learning web application that predicts whether a person is diabetic or not using health-related medical inputs.

---

# 🚀 Project Overview

This project is a Machine Learning deployment application built using:

- Python
- Streamlit
- Scikit-learn
- NumPy

The web app takes medical input data from users and predicts whether the person is diabetic.

This project demonstrates:

✅ Machine Learning Model Deployment  
✅ Streamlit Web App Development  
✅ Loading Trained Models using Pickle  
✅ Real-Time Predictions  
✅ Interactive User Interface  

---

# 🧠 Machine Learning Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Train ML Model (SVM)
   ↓
Save Model using Pickle
   ↓
Build Streamlit Web App
   ↓
User Input → Prediction
```

---

# ⚡ Features

✅ Predicts diabetes based on medical data  
✅ Interactive Streamlit UI  
✅ Fast and lightweight application  
✅ Beginner-friendly project structure  
✅ Trained ML model integration  
✅ Real-time prediction system  

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Core Programming |
| Streamlit | Web App Framework |
| NumPy | Numerical Operations |
| Scikit-learn | Machine Learning |
| Pickle | Model Serialization |

---

# 📂 Project Structure

```bash
diabetes-prediction-streamlit-app/
│
├── Diabetes_Prediction_Web_App.py
├── predictive_system.py
├── trained_model.sav
├── diabetes.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 📊 Input Features

The model uses the following medical parameters:

| Feature | Description |
|---------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Glucose level |
| BloodPressure | Blood pressure value |
| SkinThickness | Skin thickness |
| Insulin | Insulin level |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age of person |

---

# ⚙️ Installation Guide

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/asishmohantychandan/diabetes-prediction-streamlit-app.git
```

---

## 2️⃣ Navigate to Project Folder

```bash
cd diabetes-prediction-streamlit-app
```

---

## 3️⃣ Create Virtual Environment

```bash
python -m venv venv
```

---

## 4️⃣ Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Mac/Linux

```bash
source venv/bin/activate
```

---

## 5️⃣ Install Required Libraries

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Streamlit App

```bash
streamlit run Diabetes_Prediction_Web_App.py
```

---

# 🌐 Open in Browser

After running the above command, Streamlit automatically opens:

```text
http://localhost:8501
```

---

# 🧪 Example Prediction

## Input

```text
Pregnancies: 2
Glucose: 120
BloodPressure: 70
SkinThickness: 20
Insulin: 79
BMI: 25.0
DiabetesPedigreeFunction: 0.5
Age: 33
```

## Output

```text
The person is not diabetic
```

---

# 🧩 Key Concepts Learned

This project helps beginners understand:

- Machine Learning Deployment
- Streamlit Basics
- Model Serialization using Pickle
- User Input Handling
- Prediction Systems
- Virtual Environments
- Git & GitHub Workflow

---

# 🚀 Future Improvements

Planned improvements for this project:

- Better UI Design
- Input Validation
- Model Accuracy Improvement
- Deployment on Streamlit Cloud
- Docker Support
- User Authentication
- Dark Mode UI
- Multiple ML Models Comparison

---

# 📦 Requirements

```txt
numpy
streamlit
scikit-learn
```

---

# 🖥️ Main Streamlit App Code

```python
import numpy as np
import pickle
import streamlit as st

# loading the saved model
loaded_model = pickle.load(open('trained_model.sav', 'rb'))

# creating a function for Prediction
def diabetes_prediction(input_data):

    # changing the input_data to numpy array
    input_data_as_numpy_array = np.asarray(input_data)

    # reshape the array as we are predicting for one instance
    input_data_reshaped = input_data_as_numpy_array.reshape(1,-1)

    prediction = loaded_model.predict(input_data_reshaped)

    if (prediction[0] == 0):
        return 'The person is not diabetic'
    else:
        return 'The person is diabetic'


def main():

    # giving a title
    st.title('🩺 Diabetes Prediction Web App')

    # getting the input data from the user
    Pregnancies = st.text_input('Number of Pregnancies')
    Glucose = st.text_input('Glucose Level')
    BloodPressure = st.text_input('Blood Pressure value')
    SkinThickness = st.text_input('Skin Thickness value')
    Insulin = st.text_input('Insulin Level')
    BMI = st.text_input('BMI value')
    DiabetesPedigreeFunction = st.text_input('Diabetes Pedigree Function value')
    Age = st.text_input('Age of the Person')

    # code for Prediction
    diagnosis = ''

    # creating a button for Prediction
    if st.button('Diabetes Test Result'):

        diagnosis = diabetes_prediction([
            Pregnancies,
            Glucose,
            BloodPressure,
            SkinThickness,
            Insulin,
            BMI,
            DiabetesPedigreeFunction,
            Age
        ])

    st.success(diagnosis)


if __name__ == '__main__':
    main()
```

---

# 🤝 Contributing

Contributions are welcome.

Feel free to:

- Fork the repository
- Improve the UI
- Add new features
- Optimize the ML model
- Submit pull requests

---

# 👨‍💻 Author

## Asish Mohanty

Passionate about:

- Machine Learning
- Artificial Intelligence
- Data Science
- Generative AI
- AI Applications

---

# 🔗 Connect With Me

### LinkedIn
https://www.linkedin.com/in/asish-mohanty44

### GitHub
https://github.com/asishmohantychandan

### Medium
https://medium.com/@asishmohantychandan

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others  

---

# 📜 License

This project is open-source and available under the MIT License.

---

> “Machine Learning becomes powerful when real users can interact with it through applications.” 🚀