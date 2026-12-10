# 📄 AI Resume ATS & Candidate Ranking System

An AI-powered Applicant Tracking System (ATS) built with **Python**, **Streamlit**, **Groq LLM APIs**, and **Pydantic**. It automates multi-resume screening against dynamic job descriptions, enforces strict structured outputs with schema fallback recovery, and generates ranked candidate shortlists alongside downloadable JSON audit reports.

---

## 🚀 Key Features

- **Multi-Format Batch Resume Extraction:** Parses `.pdf` and `.docx` resumes directly in-memory using `pypdf` and `python-docx`, safely flagging scanned or empty files without interrupting batch runs.
- **Schema-Enforced LLM Evaluation:** Uses `Pydantic` v2 (`ATSResult` & `Candidate`) combined with custom JSON recovery and normalization logic to handle nested-key edge cases and guarantee deterministic outputs.
- **Prompt-Injection & Anti-Gaming Guardrails:** Treats untrusted resume content as sandboxed data to prevent prompt injection and evaluates concrete work/project evidence over keyword stuffing.
- **Interactive HR Dashboard:** Configure minimum match score thresholds (`0–100%`) and Top-N shortlist limits in the sidebar, review skill gaps and explanations per candidate, and keep API credentials securely hidden in the backend.
- **Downloadable JSON Audit Reports:** Exports a structured `ats_final_report.json` containing summary metrics, ranked top candidates, non-shortlisted breakdowns, and failed file diagnostics.

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit
- **LLM Inference:** Groq API (`openai/gpt-oss-20b`)
- **Data Validation:** Pydantic v2
- **Document Parsing:** PyPDF, python-docx
- **Environment Config:** python-dotenv

---

## ⚙️ Local Setup & Usage

### 1. Clone the Repository
```bash
git clone [https://github.com/omkars0044/ai-resume-ats.git](https://github.com/omkars0044/ai-resume-ats.git)
cd ai-resume-ats
