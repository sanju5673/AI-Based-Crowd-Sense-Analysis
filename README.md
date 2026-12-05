# Crowd Sense Analysis

An AI-powered crowd monitoring and analysis system that uses Computer Vision and Deep Learning to analyze crowd activity, detect people, and support crowd management.

## 📌 Project Overview

Crowd Sense Analysis is an AI-based system designed to monitor and analyze crowd activity from video input. It uses YOLO (You Only Look Once) object detection models to identify people in video streams and provide insights into crowd conditions.

The system aims to support safer public spaces by helping identify crowd patterns and potential overcrowding situations.

## 🚀 Key Features

- **Person Detection:** Detects people in video footage using YOLO models.
- **Crowd Monitoring:** Analyzes crowd activity from uploaded videos.
- **Video Analysis:** Processes video input to identify and monitor people.
- **AI-Based Detection:** Uses deep learning and computer vision techniques.
- **Web Interface:** Provides a user-friendly interface for interacting with the system.
- **Backend Integration:** Connects the frontend with the Python-based AI processing backend.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| AI & Computer Vision | YOLO, OpenCV |
| Deep Learning | PyTorch |
| Backend | Python, Flask |
| Frontend | React, Vite |
| Styling | CSS |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
crowd-sense-analysis/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── yolov8n.pt
│   └── yolov8s.pt
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Navigate to the Project Directory

```bash
cd crowd-sense-analysis
```

### 2. Backend Setup

Open a terminal and navigate to the backend folder:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the backend:

```bash
python app.py
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🧠 How It Works

1. The user provides video input through the web interface.
2. The frontend sends the video to the backend for processing.
3. The backend uses YOLO-based object detection to identify people.
4. Computer vision techniques process the video and analyze crowd activity.
5. The results are made available through the web interface.

## 🎯 Applications

- Public event monitoring
- Railway stations and bus terminals
- Shopping malls
- Educational institutions
- Stadiums and public gatherings
- Crowd safety and management

## 🔮 Future Scope

- Real-time CCTV camera integration
- Crowd density estimation
- Crowd movement and behavior analysis
- Overcrowding alerts and notifications
- Multi-camera crowd monitoring
- AI-based crowd risk prediction


