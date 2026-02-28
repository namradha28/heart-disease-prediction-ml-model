# CardiAI | Precision Heart Risk Assessment

CardiAI is a premium, AI-powered web application designed to assess cardiovascular risk using patient biometrics. Built with a modern tech stack and focusing on visual excellence, it provides instant analysis using a trained machine learning model.

## ✨ Key Features

- **💎 Premium Interactive UI**: A stunning, glassmorphic interface with micro-animations and responsive design.
- **🤖 High-Performance AI**: Powered by a Scikit-learn `DecisionTreeClassifier` trained on clinical health datasets.
- **📊 Comprehensive Analysis**: Processes 13 clinical features for high-precision risk assessment.
- **🐳 Dockerized Infrastructure**: Fully containerized and optimized for high-performance deployment.
- **☁️ Cloud Ready**: Tailor-made for instant deployment to Hugging Face Spaces.

## 🛠️ Tech Stack

- **Backend**: FastAPI (Python 3.10)
- **Frontend**: HTML5, Vanilla CSS3 (Custom Design System), JavaScript (ES6+)
- **Machine Learning**: Scikit-Learn, Pandas, NumPy, Joblib
- **DevOps**: Docker, Uvicorn

## 🚀 Quick Start

### Local Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/heart-disease-ml.git
   cd heart-disease-ml
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
   Open `http://127.0.0.1:8000` in your browser.

### Using Docker

```bash
docker build -t cardiai .
docker run -p 7860:7860 cardiai
```

## ☁️ Hugging Face Spaces Deployment

1. Create a new **Docker SDK** Space on Hugging Face.
2. Push the contents of this repository.
3. Hugging Face will automatically build and serve the application on port `7860`.

## 📁 Project Structure

```text
├── app/
│   ├── main.py          # FastAPI application & prediction logic
│   └── model/           # Serialized ML models and scalers
├── static/
│   └── style.css        # Premium UI design system
├── templates/
│   └── index.html       # Main interactive dashboard
├── train_model.py       # ML Model training script
├── Dockerfile           # Optimized container configuration
└── requirements.txt     # Python dependencies
```

## ⚖️ Disclaimer
*This tool is for educational purposes only and provides AI-generated predictions. It should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult with a qualified healthcare provider.*
