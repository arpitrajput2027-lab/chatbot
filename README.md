# AI Chatbot

A simple chatbot built with Streamlit & Sarvam LLM API(https://sarvam.ai).

---

## Folder Structure

```
CHATBOT/
├── app.py
├── requirements.txt
├── .env
```

---

## Setup & Run

### 1. Clone the repo

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Create `.env` file

```
SARVAM_API_KEY=your_api_key_here
```

> Sarvam API Key(Free): https://sarvam.ai

### 4. Run the server

```bash
streamlit run app.py
```

### 5. Open in browser

```
http://localhost:8501
```

---

## Tech Stack


- **Frontend & Backend** — streamlit
- **AI Model** — Sarvam AI (`sarvam-m`)