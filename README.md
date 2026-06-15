<div align="center">

# 🛡️ Cyber Safety AI Moderation System

**A multi-modal AI-powered content moderation system for safer digital platforms.**  
Detects toxic text, NSFW images, and violent video content using state-of-the-art deep learning models.


</div>

---

## 📌 Overview

Cyber Safety AI Moderation System is a full-stack, production-ready moderation pipeline that combines **NLP**, **computer vision**, and **explainable AI** to analyze and flag harmful content across three modalities — text, images, and videos.

It is designed for platforms that require real-time content safety enforcement with detailed logging, risk scoring, and audit exports.

---

## ✨ Features

### 🔤 Text Moderation
- Detects toxic and abusive language
- Supports **English** and **Tanglish** (Tamil-English code-mix)
- Powered by **Toxic-BERT** with custom rule-based filtering

### 🖼️ Image Moderation
- **NSFW detection** for adult content
- **Violence detection** using CLIP embeddings
- **Caption-based explainability** via BLIP for human-readable reasons

### 🎬 Video Moderation
- Frame-by-frame analysis (every 30th frame)
- Applies image models to sampled frames
- Aggregated confidence-based risk scoring

### 📊 Dashboard & Logging
- MongoDB-backed log persistence
- Risk score calculation per request
- CSV export for audit and reporting

---

## 🏗️ System Architecture

```
            User Input
                │
    ┌───────────┼───────────┐
    │           │           │
  Text        Image       Video
    │           │           │
predict_text  analyze_image  analyze_video
    │           │           │
    │     ┌─────┼─────┐     │
    │     │           │     │
    │   NSFW       Violence  │
    │     │           │     │
    │     └─────┬─────┘     │
    │           │           │
    │     Caption (BLIP)    │
    │           │           │
    │     Reason Generator  │
    │           │           │
    └───────────┴───────────┘
                │
         Decision Layer
                │
        Risk Calculation
                │
           MongoDB Logs
                │
          API Response
```

---

## 📁 Project Structure

```
cyber-safety-ai-moderation/
│
├── backend/
│   ├── routes/
│   │   ├── text.py           # Text moderation route
│   │   └── image.py          # Image moderation route
│   ├── schemas/
│   │   └── text_input.py     # Pydantic input schemas
│   ├── db.py                 # MongoDB connection
│   └── moderation.py         # Core moderation logic
│
├── models/
│   ├── text/
│   │   └── inference.py      # Toxic-BERT inference
│   ├── image/
│   │   ├── inference.py      # Image pipeline coordinator
│   │   ├── nsfw_model.py     # NSFW detection
│   │   ├── violence_model.py # CLIP-based violence detection
│   │   └── caption.py        # BLIP captioning
│   ├── video/
│   │   └── inference.py      # Frame extraction & analysis
│   └── utils/
│       └── reason_generator.py  # Human-readable reason generation
│
├── frontend/
│   ├── index.html            # Upload & chat interface
│   └── dashboard.html        # Logs & analytics dashboard
│
├── uploads/                  # Temporary file storage
├── main.py                   # FastAPI app entry point
└── README.md
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | FastAPI |
| **Text AI** | Toxic-BERT (Hugging Face Transformers) |
| **Image AI** | CLIP (violence), NSFW Model, BLIP (captioning) |
| **Video AI** | OpenCV + Image Models |
| **Database** | MongoDB |
| **ML Framework** | PyTorch |
| **Image Processing** | Pillow (PIL), OpenCV |

---

## 🔄 Workflow

### Text Flow
1. User submits text via `POST /chat`
2. `predict_text()` runs Toxic-BERT inference
3. Rule-based filter applied as a second pass
4. Status determined: `allowed` or `blocked`
5. Result logged to MongoDB

### Image Flow
1. Image uploaded via `POST /upload-image`
2. NSFW and Violence models run in parallel
3. BLIP generates a natural-language caption
4. Reason generator produces explainability output
5. Decision + risk score logged

### Video Flow
1. Video uploaded via `POST /upload-video`
2. Frames extracted (every 30th frame using OpenCV)
3. Each frame passed through image models
4. Confidence scores aggregated across all frames
5. Final decision returned with overall risk score

---

## 📐 Risk Score Logic

| Content Status | Risk Score Formula |
|----------------|-------------------|
| **Blocked** | `risk = confidence` |
| **Safe** | `risk = 1 - confidence` |

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/chat` | Analyze text for toxic content |
| `POST` | `/upload-image` | Analyze an image (NSFW / violence) |
| `POST` | `/upload-video` | Analyze a video file |
| `GET` | `/logs` | Retrieve all moderation logs |
| `GET` | `/export-report` | Download logs as CSV |

### Example Response

```json
{
  "status": "blocked",
  "category": "violence",
  "confidence": 0.82,
  "reason": "Detected harmful content"
}
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- MongoDB (local or Atlas)
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/cyber-safety-ai-moderation.git
cd cyber-safety-ai-moderation

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.  
Interactive docs (Swagger UI) at `http://localhost:8000/docs`.

---

## 🔮 Future Improvements

- [1] Real-time WebSocket moderation stream
- [2] Multilingual support beyond English and Tanglish
- [3] Advanced dashboard analytics with charts
- [4] Model optimization for lower-latency inference
- [5] Docker containerization for easy deployment

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change, then submit a pull request.


<div align="center">
  Built with ❤️ to make digital spaces safer.
</div>
