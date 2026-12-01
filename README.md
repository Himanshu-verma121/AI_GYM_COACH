# AI Real-Time Gym Coach

<p align="center">
  <strong>Camera-based exercise tracking with real-time form feedback and an AI voice coach.</strong><br>
  A Streamlit fitness application built with computer vision and conversational AI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/MediaPipe-Pose%20Tracking-0097A7" alt="MediaPipe">
  <img src="https://img.shields.io/badge/Groq-LLM%20Coaching-F55036" alt="Groq">
</p>

---

## Overview

AI Real-Time Gym Coach uses webcam video to track exercise movements, count repetitions, monitor workout progress, and provide voice-based coaching feedback. The application combines pose-based exercise logic with an LLM coaching layer and text-to-speech output.

## Features

- Live camera session through Streamlit WebRTC
- Exercise selection and configurable set/rep targets
- Rep and set progress tracking
- Exercise-specific form metrics and status indicators
- Real-time pose processing for supported exercises
- AI-generated coaching feedback using Groq
- Text-to-speech voice feedback
- Local persistence for exercise records

### Supported Exercises

| Exercise | Example tracked form signals |
|---|---|
| Squats | Knee angle, back angle, depth |
| Push-ups | Elbow angle, body alignment, hip position |
| Dumbbell biceps curls | Elbow angle, shoulder stability, swing |
| Shoulder press | Elbow angle, arm extension, back arch |
| Lunges | Front knee angle, torso angle, balance |

## Workflow

```mermaid
flowchart TD
    A[Choose Exercise, Sets and Reps] --> B[Start Workout]
    B --> C[Webcam Stream]
    C --> D[Pose Detection]
    D --> E[Exercise Metrics]
    E --> F[Rep / Set Tracking]
    E --> G[Form Event]
    G --> H[Groq AI Coach]
    H --> I[Text-to-Speech]
    I --> J[Voice Feedback]
    F --> K[Workout Progress]
```

## Tech Stack

| Area | Technology |
|---|---|
| UI | Streamlit |
| Camera streaming | Streamlit WebRTC |
| Pose estimation | MediaPipe |
| Video processing | OpenCV |
| Data handling | Pandas |
| AI coaching | Groq API |
| Speech output | gTTS |
| Persistence | SQLite |

## Project Structure

```text
AI_GYM_COACH/
├── main.py
├── requirements.txt
├── packages.txt
├── core/
├── detectors/
│   ├── squat.py
│   ├── pushup.py
│   ├── biceps_curl.py
│   ├── shoulder_press.py
│   └── lunges.py
├── ml_models/
└── services/
    ├── auth/
    ├── coaching/
    ├── config/
    ├── persistence/
    ├── state/
    ├── tracking/
    ├── ui/
    └── vision/
```

## Setup

```bash
git clone https://github.com/Himanshu-verma121/AI_GYM_COACH.git
cd AI_GYM_COACH

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

### Configure Groq

Set your Groq API key as an environment variable:

```bash
# Windows PowerShell
$env:GROQ_API_KEY="your_groq_api_key"

# macOS / Linux
export GROQ_API_KEY="your_groq_api_key"
```

Alternatively, add `GROQ_API_KEY` to Streamlit secrets.

### Launch

```bash
streamlit run main.py
```

Allow camera access in your browser when prompted. The application requires a working webcam and a network connection suitable for WebRTC.

## Notes

- Form metrics are computer-vision estimates and may vary with camera angle, lighting, and body visibility.
- This project is a workout tracking and coaching aid, not a substitute for professional medical or fitness guidance.
- Keep API keys private and configure secrets through environment variables or the hosting platform's secrets manager.
- For hosted deployments, WebRTC networking and camera permissions must be configured for the deployment environment.
