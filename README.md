# 🩺 DIS-EASIFY — AI-Powered Disease Prediction Web App

## 📘 Overview
**DIS-EASIFY** is a full-stack, AI-driven **web application** that predicts multiple human diseases — including **Heart Disease**, **Diabetes**, **Pneumonia**, **Breast Cancer**, and **General Illnesses** — based on user-provided symptoms.  
The platform also recommends **specialized doctors** to help patients get faster and more accurate treatment.

Built using **Django**, **Machine Learning**, and a **clean interactive UI**, DIS-EASIFY bridges the gap between AI and healthcare accessibility for patients and doctors alike.

---

## 🌐 Live Features
- 🔍 **Multi-Disease Prediction** — Accurate predictions using trained ML models  
- 👨‍⚕️ **Doctor Recommendation System** — Suggests specialists based on results  
- 📊 **Interactive Dashboard** — Visualizes health metrics and prediction confidence  
- 🧠 **AI-Powered Intelligence** — Uses CNN, SVM, and Ensemble models for accuracy  
- 📱 **User-Friendly Interface** — Responsive, easy to navigate for all users  
- ☁️ **Deployed on Microsoft Azure** — Django front end on App Service, ML models served from a container  

---

## ⚙️ Tech Stack

| Layer | Tools / Technologies |
|-------|----------------------|
| **Frontend** | HTML, CSS, JavaScript, Figma |
| **Backend** | Django (Python) |
| **Machine Learning** | TensorFlow, Keras, Scikit-Learn |
| **Data Handling** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Database** | SQLite / PostgreSQL |
| **ML Service** | FastAPI (separate container) |
| **Cloud / DevOps** | Azure App Service, Azure Container Registry, Azure Container Instances, Docker, GitHub Actions, Gunicorn |

---

## ☁️ Azure Deployment Architecture

This repo is the **Azure-hosted version** of Dis-Easify. (The original version that runs locally is in [Dis-Easify-Local](https://github.com/Shazid08/Dis-Easify-Local).) The app is split into two parts:

```
 Browser ──► Django web app (Azure App Service)
                 │  POST /predict, /predict_image  (requests)
                 ▼
             ML service — FastAPI + scikit-learn/TensorFlow models
             (Docker image in Azure Container Registry, run on Azure Container Instances)
```

| Piece | Where it lives in the repo |
|---|---|
| Django web app (forms, results, doctor suggestions) | `mini_project/`, `mini_app1/`, `templates/`, `static/` |
| ML microservice with `/predict`, `/predict_image`, `/health`, `/models` endpoints | `ml_service.py` |
| Container image for the ML service | `Dockerfile` |
| CI/CD: deploy the web app to App Service | `.github/workflows/main_dis-easify.yml` |
| CI/CD: build and push the ML image to ACR | `.github/workflows/docker-build.yml` |
| Azure CLI commands used for setup | `commands_clouddeployment.txt` |

**Configuration:** `DJANGO_SECRET_KEY` is read from an environment variable, and the ML service address is set by `ML_SERVICE_URL` in `mini_project/settings.py`. The GitHub Actions workflows need the `ACR_USERNAME` / `ACR_PASSWORD` secrets and the Azure login secrets.

### Running locally
```bash
pip install -r requirements.txt
uvicorn ml_service:app --port 8080          # start the ML service
# point ML_SERVICE_URL in mini_project/settings.py to http://localhost:8080
python manage.py runserver                   # start the web app
```

---

## 🧠 Machine Learning Models
| Disease | Model Used |
|----------|-------------|
| Heart Disease | Random Forest / Logistic Regression |
| Diabetes | Support Vector Machine (SVM) |
| Breast Cancer | Decision Tree / Gradient Boosting |
| Pneumonia | CNN using TensorFlow & Keras |
| General Diseases | Ensemble Classifier |

Each model is trained on open medical datasets and fine-tuned for prediction accuracy and performance.

---

## 🚀 How It Works
1. The user enters symptoms or uploads an image (e.g., X-ray for Pneumonia).  
2. Data is preprocessed and passed to the relevant ML model.  
3. The system predicts the disease and displays results with confidence levels.  
4. The app recommends doctors based on the predicted disease type.  
5. A summary dashboard visualizes all predictions and insights.  

---

The app follows Django’s **Model-View-Template (MVT)** architecture for clear separation of logic, data, and presentation.

---

## 🧰 Skills Used
- **Machine Learning** — TensorFlow, Keras, Scikit-Learn  
- **Web Development** — Django, HTML, CSS, JavaScript  
- **Data Visualization** — Seaborn, Matplotlib  
- **Data Analysis** — Pandas, NumPy  
- **UI/UX** — Figma for design prototyping  
- **AI Integration** — Model deployment with Flask/Django APIs  

---

## 🩹 Example Use Case
> A user enters symptoms such as “shortness of breath, chest pain, fatigue” → the app predicts **Heart Disease (91% confidence)** → recommends a **Cardiologist** → provides a visual health risk analysis using Matplotlib.

---

## 💡 Future Enhancements
- 🗣️ Voice-based symptom input using Speech-to-Text  
- 📱 Mobile responsive PWA (Progressive Web App)  
- 🧬 Integration with real EHR (Electronic Health Records)  
- 🤖 AI chatbot for health Q&A assistance  
- 🧾 Personalized health reports downloadable as PDFs  

---

## 🧑‍💻 Author
**Shazid Shaik**  
Full Stack & AI Developer  
📍 Jain (Deemed-to-be University), Bengaluru, India  
🔗 [GitHub](https://github.com/Shazid08) | [LinkedIn](https://www.linkedin.com/in/shazid-shaik-11065122b/) | [Portfolio](https://www.playbook.com/s/shazzz08)

---

> 💬 *“Making healthcare smarter, one prediction at a time.”*

