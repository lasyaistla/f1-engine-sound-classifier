# f1-engine-sound-classifier
1. Project Overview

The goal is to demonstrate that engine states can be interpreted directly from acoustic signatures without relying on handcrafted DSP features.
The model processes raw audio, extracts high-dimensional embeddings, and classifies the engine state with low latency.

Key features:

Lightweight architecture suitable for real-time inference

Dataset augmentation for improved generalization

Cloud Run deployment with Docker

Interactive Gradio dashboard

2. Datasets

You can train this system using any clean engine audio dataset.
Recommended datasets include:

Primary Dataset

Formula 1 Engine Audio Dataset (2012–2024)
https://www.kaggle.com/datasets/govindamadhava/formula1-f1-pure-engine-audio-dataset-2012-2024

Contains categorized F1 engine recordings including acceleration, braking, idle, gear shifts, and more.

Additional Optional Datasets

These can be used to expand generalization:

F1 Car Sounds (raw trackside audio)
https://www.kaggle.com/datasets/simonesestito/formula-1-car-sounds

Motorsport Engine Audio Dataset
General racing engine sounds that can be relabeled for augmentation.
https://www.kaggle.com/datasets/andrewmvd/racing-sound-effects

YouTube-Labeled Audio Data (manual slicing required)
Various onboard and trackside recordings can be converted into training clips.

UrbanSound / ESC-50 (for noise augmentation)
Useful for injecting realistic background conditions.

3. Architecture
Audio Preprocessing

Resample all audio to 16 kHz

Normalize amplitude

Slice into short segments (1–3 seconds)

Apply augmentation for robustness:

Pitch shift

Speed change

Noise addition

Gain variation

Embedding Model

The project uses YAMNet, a pretrained model based on MobileNetV1, to extract 1024-dimensional embeddings representing:

Harmonics

Transients

Engine timbre

Mechanical patterns

Classifier Head

A lightweight dense neural network takes the embedding as input and outputs the probability of each engine state.

Structure:

Dense layer

ReLU

Dropout

Dense output (Softmax)

Designed for minimal latency.

4. Training Pipeline

Load audio files and apply preprocessing

Extract embeddings with YAMNet

Save embeddings to accelerate training

Train the classifier using:

Cross-entropy loss

Adam optimizer

Early stopping

Monitor accuracy and loss with Matplotlib

Evaluate with:

Confusion matrix

Classification report

ROC curves

Training code is provided in the notebooks folder.

5. Deployment

The model is deployed using:

Gradio Interface

Provides:

Audio upload

Real-time prediction

Mel spectrogram

Probability visualization

Docker

Containerizes the model and interface.

Google Cloud Run

Fully serverless deployment

Auto-scaling

HTTPS endpoint

Low latency for audio inference

6. Local Setup

Clone the repository:

git clone https://github.com/<your-username>/f1-engine-sound-classifier.git
cd f1-engine-sound-classifier


Install dependencies:

pip install -r requirements.txt


Run the app locally:

python app.py


Gradio will open a local development URL.

7. Cloud Deployment Instructions

Build and push:

gcloud builds submit --tag gcr.io/<project-id>/f1-dashboard


Deploy:

gcloud run deploy f1-dashboard \
  --image gcr.io/<project-id>/f1-dashboard \
  --platform managed \
  --allow-unauthenticated \
  --region us-central1

8. Repository Structure
/f1_engine_sound_classifier
│── app.py
│── model_engine.py
│── training.ipynb
│── requirements.txt
│── Dockerfile
│── README.md
│── /assets
│   ├── accuracy.png
│   ├── loss.png
│   ├── confusion_matrix.png
│   └── architecture_diagram.png
│── /dataset
│── /embeddings
└── /deployment
<img width="724" height="590" alt="download" src="https://github.com/user-attachments/assets/6b0bf17d-154b-413c-b706-22838e0d2df7" />
<img width="4200" height="1500" alt="f1_training_graphs" src="https://github.com/user-attachments/assets/bff275b6-42d2-4edc-bad5-bf56b1d3f87a" />


10. Future Work

Larger curated dataset

Improved gear shift detection

Real-time continuous audio stream inference
