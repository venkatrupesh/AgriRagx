# AgriRagx — AI-assisted agriculture platform

A full-stack agriculture decision-support prototype combining crop-yield prediction, plant disease image analysis and retrieval-augmented question answering in one React dashboard.

**Stack:** React · Vite · Flask · scikit-learn · PyTorch · FAISS · Sentence Transformers

## What to explore

| Module | Purpose |
| --- | --- |
| Crop yield | Submit agricultural input features for a model-based estimate |
| Disease detection | Upload a plant image for image-model inference |
| AI assistant | Retrieve agriculture-related documents and generate a response |
| Dashboard & history | Navigate the workflows and review recorded results |

## Architecture

```mermaid
flowchart LR
  U[React dashboard] -->|HTTP API| F[Flask service]
  F --> Y[Yield model]
  F --> D[Plant image model]
  F --> R[Document retrieval]
  R --> V[(FAISS vector index)]
  R --> L[Configured LLM]
  F --> H[History]
```

## Repository layout

| Path | Responsibility |
| --- | --- |
| `src/pages/` | Dashboard, yield, disease, assistant, history and methodology views |
| `src/api/` | Frontend API integration |
| `backend/routes/` | Flask API blueprints |
| `backend/models/` | Prediction model artifacts and related code |
| `backend/services/` | Backend service logic |
| `backend/rag/` | Document ingestion assets, embeddings and vector retrieval |
| `backend/requirements.txt` | Python dependencies |
| `.env.example` | Frontend configuration example |

## Local development

Use a Node.js version supported by the installed Vite release (Node 22.12+ is a good starting point) and a Python environment compatible with PyTorch.

**Backend — terminal 1**

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

**Frontend — terminal 2, repository root**

```powershell
npm ci
Copy-Item .env.example .env
npm run dev
```

Open the local URL shown by Vite. The API health endpoint is `http://localhost:5000/api/health`. Set the frontend `VITE_API_BASE_URL` as needed. Configure backend environment variables per [config.py](backend/config.py), including `LLM_API_KEY`, `LLM_MODEL` and `LLM_API_URL` for the assistant. Keep secrets server-side and never commit real environment files. On Linux/macOS, activate `.venv/bin/activate` instead.

## Validation and limitations

- Frontend checks: `npm run lint`, `npm run build`.
- Backend model check: review [test_model.py](backend/test_model.py) for its expected model artifacts and input data.
- Inference depends on compatible model artifacts and training coverage. The repository does not establish independent field validation, universal disease coverage or a guaranteed accuracy level.
- RAG responses depend on the indexed documents, retrieval quality and configured LLM. Treat the results as decision-support, not authoritative agronomic recommendations.
- External service credentials and production deployment configuration are not included in this quick start.

## Project status

Development prototype for demonstrating full-stack AI integration. See the code and methodology view for implementation details.
