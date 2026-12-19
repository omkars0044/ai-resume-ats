# AI Resume ATS

A Streamlit application that extracts text from PDF and DOCX resumes, asks a Groq-hosted language model to compare each resume with a job description, validates the response with Pydantic, and presents a score-ranked review with a downloadable JSON report.

## Problem

Reviewing a batch of resumes against one role takes time. This project demonstrates a human-in-the-loop way to organize job-related evidence and surface candidates for further review. It is a portfolio prototype, not an automated hiring decision system.

## Features

- Batch PDF and DOCX text extraction in memory.
- Structured candidate details, matching and missing skills, score, strengths, improvement areas, recommendation, and explanation.
- Pydantic validation of model output and per-file error reporting.
- Configurable minimum score and top-N shortlist in the Streamlit sidebar.
- Downloadable JSON report containing evaluation results and failed-file diagnostics.

## Architecture

```mermaid
flowchart LR
    U[User: job description and resumes] --> S[Streamlit interface]
    S --> E[PDF or DOCX text extraction]
    E --> G[Groq chat completion]
    G --> V[JSON parsing and Pydantic validation]
    V --> R[Score filter and ranking]
    R --> D[Results and JSON download]
```

## Workflow

1. Add a job description and upload one or more PDF/DOCX files.
2. The app extracts text locally and sends the job description and resume text to Groq.
3. The model returns a JSON object; the app normalizes misplaced candidate fields and validates the result with `ATSResult`.
4. The app ranks candidates by score, applies the threshold and top-N limit, and reports files that could not be processed.
5. Download the JSON report for review.

## Project structure

```text
.
├── resume.py          # Streamlit UI, document extraction, model call and ranking
├── requirements.txt   # Runtime dependencies
├── .env.example       # Environment variable names; no credentials
└── README.md
```

## Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/omkars0044/ai-resume-ats.git
cd ai-resume-ats
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
```

Set `GROQ_API_KEY` in `.env` to a key you control. Optionally set `GROQ_MODEL`; the default is `openai/gpt-oss-20b`.

```bash
streamlit run resume.py
```

## Synthetic usage example

Use a fictional job description such as “Junior AI Engineer: Python, SQL, and RAG; 0–2 years” and a synthetic resume containing a made-up candidate name and fictional project experience. Upload the resulting PDF or DOCX, set a threshold (for example, 65), and inspect the candidate details before downloading the report.

## Structured output

The model response is validated as an `ATSResult`:

| Field | Shape |
| --- | --- |
| `candidate` | Name, contact fields, education, years of experience, and technical/soft skills |
| `matching_skills`, `missing_skills` | Lists of strings |
| `match_score` | Integer from 0 to 100 |
| `strengths`, `improvement_areas` | Lists of strings |
| `recommendation` | `Shortlist`, `Review`, or `Reject` |
| `explanation` | Short text explanation |

When the recommendation is missing or invalid, the app derives it from score bands (80+, 60–79, below 60). Invalid JSON, invalid candidate objects, API errors, and unreadable files are reported as per-file failures rather than accepted as valid results.

## Error handling and security

- Scanned/image-only PDFs and empty documents are reported because OCR is not implemented.
- Resume text and job descriptions are sent to the configured Groq API. Use synthetic data for demonstrations; do not upload personal or confidential candidate data without appropriate authorization and privacy review.
- The report includes candidate data and should be handled as sensitive. Do not commit generated reports or `.env`.
- Prompt instructions ask the model to treat resume text as untrusted and to focus on job-related evidence. This does not guarantee fairness or prevent model error; a human must review every result.
- Scores are model-generated estimates, not validated hiring criteria. Do not use the output as the sole basis for employment decisions.

## Testing and evaluation

The repository does not currently include an automated test suite. Before relying on changes, manually test a readable PDF, a DOCX, an unreadable/scanned file, malformed model output, and a batch containing both successful and failing files. Validate output fields and rankings against human-reviewed synthetic examples.

## Limitations and future work

- No OCR, deterministic scoring rubric, persistent database, authentication, or audit trail.
- Candidate data is evaluated by an external model provider.
- Add unit tests for extraction, schema normalization, score bands, and report generation; add fairness and robustness evaluation before any real-world use.
- Consider separating extraction/evaluation logic from the Streamlit UI and adding explicit data-retention controls.

## License

No license file is present. All rights are reserved unless the repository owner adds a license.
