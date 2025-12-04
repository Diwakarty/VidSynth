# 🎬 VidSynth AI — YouTube Transcript Intelligence (RAG + Gemini)

VidSynth AI is an end-to-end **YouTube-to-Insights** system that transforms any YouTube video into:

* 📌 **Structured Notes**
* 🎯 **Key Topic Extraction**
* 🤖 **A Chatbot that answers questions based only on the video content (RAG)**

Powered by:

* **Google Gemini Flash-Lite (free-tier model)**
* **LangChain (RAG orchestration)**
* **ChromaDB (vector store)**
* **Sentence Transformers (MiniLM embeddings)**
* **Streamlit (frontend UI)**

This project is part of my **AI/ML portfolio**, suitable for:

* 🎓 MSc Artificial Intelligence applications
* 💼 AI/ML Engineer job applications
* 🔬 Demonstrating practical LLM + RAG + embeddings expertise

---

## 🚀 Demo Overview

VidSynth AI processes a YouTube URL in several steps:

1️⃣ Fetches transcript (any supported language)
2️⃣ Optional English translation using Gemini
3️⃣ Splits transcript into semantic chunks
4️⃣ Creates embeddings + vector DB
5️⃣ Provides **high-accuracy, context-grounded Q&A**

All chatbot answers come **strictly from the video content**, reducing hallucination.

---

## ✨ Features

### 🔹 **1. Transcript Extraction**

Fetches YouTube subtitles instantly.

### 🔹 **2. Auto-Translate (Gemini)**

Converts any language transcript into English.

### 🔹 **3. Topic Extraction**

Extracts the **top 5 important topics** from the video.

### 🔹 **4. Structured Notes**

Generates clean, section-based, study-ready notes.

### 🔹 **5. Chat With Video (RAG)**

Ask anything about the video — the chatbot uses embeddings + retrieval to answer factually.

---

## ⚠️ Model Accuracy Disclaimer (Free-Tier LLM)

VidSynth AI uses **Google Gemini Flash-Lite (free tier)** to keep the project completely free.

Because this is a lightweight, free model, it may occasionally:

* hallucinate or give imperfect answers
* repeat phrases
* miss subtle details in long transcripts

This is expected behavior for free-tier LLMs.

### 🔼 Upgrading for Higher Accuracy

You can upgrade to paid Gemini models:

* **Gemini Flash**
* **Gemini Flash 2.0**
* **Gemini Pro**

These provide:

* stronger reasoning
* significantly reduced hallucinations
* more accurate context grounding
* better transcript comprehension

Upgrading requires **changing only one line in the configuration**.

### ⭐ Why the Free Version Is Still Valuable

Even with a free LLM, VidSynth AI showcases:

* Complete RAG pipeline
* Professional embeddings workflow
* Real semantic search
* Production-style architecture
* Practical LLM engineering

Universities and employers value this heavily.

---

## 🧠 Architecture

```
YouTube URL
      ↓
Transcript Extraction
      ↓
Translation (Gemini)
      ↓
Chunking (LangChain)
      ↓
Embeddings (MiniLM-L6-v2)
      ↓
Vector Store (ChromaDB)
      ↓
User Query → Similarity Search
      ↓
Gemini Flash-Lite → Final Answer
```

---

## 🛠️ Tech Stack

| Component      | Technology                               |
| -------------- | ---------------------------------------- |
| LLM            | Google Gemini 2.5 Flash-Lite             |
| Embeddings     | all-MiniLM-L6-v2 (Sentence Transformers) |
| Vector DB      | ChromaDB                                 |
| RAG Framework  | LangChain                                |
| Frontend       | Streamlit                                |
| Transcript API | youtube-transcript-api                   |
| Language       | Python                                   |

---

## 📦 Installation

### 1️⃣ Clone repository

```bash
git clone https://github.com/<your-username>/VidSynth-AI.git
cd VidSynth-AI
```

### 2️⃣ Create virtual environment

```bash
python3 -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Add your API key (required)

Create a file named `.env`:

```
GOOGLE_API_KEY=YOUR_API_KEY_HERE
```

⚠️ **Do NOT upload `.env` to GitHub.**

---

## ▶️ Run the App

```bash
streamlit run app.py
```

Your app opens at:

```
http://localhost:8501
```

---

## 📁 Project Structure

```
VidSynth-AI/
│── app.py                     # Streamlit UI
│── supporting_functions.py    # Gemini + RAG backend logic
│── requirements.txt           # Dependencies
│── README.md                  # Documentation
│── .env                       # API key (ignored by GitHub)
```

---

## 🧪 Example Queries

After loading a video, try asking:

* “Who is the guest in this podcast?”
* “Summarize the speaker’s main argument.”
* “What example did the speaker give about AI safety?”
* “List the steps mentioned in the process.”

All answers come strictly from the transcript (RAG-based).
