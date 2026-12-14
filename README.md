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
