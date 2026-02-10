#  Speech Emotion Recognition Application

This project focuses on building a **Speech Emotion Recognition (SER)** application using audio signal processing and machine learning techniques.  
The project follows an **incremental approach**: starting with **classical machine learning models** to establish strong and energy-efficient baselines, and later extending to **deep learning approaches** based on spectrogram representations.

The final goal is to deploy the system as a **web application using React.js**, with a lightweight inference backend.

---

##  Project Philosophy

The project is designed with the following principles in mind:

- Start simple: classical ML before deep learning
- Build strong baselines before increasing complexity
- Optimize computational and energy efficiency (Green AI)
- Use industry-standard tools and architectures
- Keep the system modular and extensible

---

##  Project Structure

project/
│
├── ml/
│ ├── extract_features.py
│ ├── train_model.py
│ ├── model.joblib
│ └── scaler.joblib
│
├── backend/
│ ├── app.py
│ ├── inference.py
│ ├── requirements.txt
│ └── Dockerfile
│
├── frontend/
│ ├── public/
│ ├── src/
│ ├── package.json
│ └── Dockerfile
│
└── docker-compose.yml


---

##  Machine Learning Approach (Current)

The current implementation relies on **classical machine learning techniques**:

- Feature extraction using **MFCC (Mel-Frequency Cepstral Coefficients)**
- Temporal aggregation using statistical descriptors (mean and standard deviation)
- Supervised classifiers such as:
  - Random Forest
  - Support Vector Machines (SVM)

This approach provides:
- Fast training and inference
- Low computational cost
- Strong interpretability
- Solid baseline performance

All training and feature extraction are performed **offline**.

---

##  Deep Learning Approach (Planned)

In a later stage, the project will be extended to include **deep learning-based models**, such as:

- Mel-spectrogram and log-spectrogram representations
- Convolutional Neural Networks (CNN)
- CRNN or Transformer-based audio models

This extension will allow:
- Comparison between ML and DL approaches
- Performance vs. energy trade-off analysis
- Improved generalization on complex datasets

Deep learning models are **not implemented yet** and are part of the future roadmap.

---

##  Backend – Inference API

The backend is implemented using **FastAPI** and is responsible for:

- Receiving audio files from the frontend
- Extracting features (MFCC)
- Running inference using the trained model
- Returning the predicted emotion

The backend is containerized using Docker to ensure reproducibility and portability.

---

##  Frontend – React Application

The frontend is developed using **React.js** and allows users to:

- Upload or record short speech audio samples
- Send audio data to the backend API
- Visualize the predicted emotional state

React is built using Node.js tooling, but runs entirely in the browser in production.

---

##  Containerization & Deployment

The application can be launched using Docker Compose:

```bash
docker compose up --build


