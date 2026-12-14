# Arabic Speech-to-Insight Intelligence (Voice AI · Whisper + Diarization + Escalation AI)

A production-oriented bilingual (**Arabic / English**) contact-center Voice AI pipeline combining **Faster-Whisper** speech recognition, **zero-token acoustic VAD + MFCC speaker diarization**, a **5-class bilingual escalation & churn classifier** (5-fold out-of-fold CV), **bilingual EN/AR CRM handover generation**, and containerized **FastAPI + Docker** serving.

---

## Architecture Overview

```text
16kHz Telephony Audio (.wav)
   │
   ├──► Energy VAD + MFCC Agglomerative Speaker Diarization (Customer vs. Agent)
   │
   ├──► Faster-Whisper ASR (INT8/FP16) + Arabic Domain Prompt + Alef/Ya/Ta-Marbuta Normalization
   │
   ├──► Hybrid Multimodal Triage Classifier (Multilingual MiniLM-L12-v2 + Acoustic/Turn Metadata)
   │         └─► 5 Classes: Fraud_Security_Urgent | Service_Outage_SLA | Churn_Cancellation_Risk | Billing_Dispute | Routine_Inquiry
   │
   └──► Pydantic v2 Bilingual CRM Handover Brief (EN Action + AR Summary + SLA Priority) ──► FastAPI / Docker
Quickstart (FastAPI + Docker)
Run Locally
Bash
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
Run with Docker
Bash
docker build -t arabic-speech-to-insight .
docker run -p 8000:8000 arabic-speech-to-insight
Test Transcription Endpoint
Bash
curl -X POST "http://localhost:8000/v1/transcribe" \
  -F "file=@call_audio/CALL-AR-02.wav"
Author
Uzma Akthar — Full Stack (RAG & Agentic) AI/ML Engineer
GitHub: github.com/Uzmaakhter110
LinkedIn: linkedin.com/in/uzma-akhtar-4666b35a
