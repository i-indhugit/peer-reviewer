
# Peer Review Transparency Assistant

A Model-Centric Pipeline (MCP) for structuring, verifying, and analyzing academic peer reviews.

## 1. System Architecture

```mermaid
graph TD
    User[User] -->|Upload PDF| Frontend[React Frontend]
    Frontend -->|POST /api/papers| Backend[FastAPI/Node Backend]
    
    subgraph "MCP Pipeline"
        Backend -->|Ingest| Ingestion[PDF Parser]
        Ingestion -->|Text| Chunking[Text Splitter]
        Chunking -->|Chunks| VectorStore[FAISS/Memory Vector Store]
        
        Backend -->|Analyze| Extractor[LLM Extractor (Ollama/Mock)]
        Extractor -->|Structured Critiques| Verifier[LLM Verifier]
        Verifier -->|Check Evidence| VectorStore
        
        Verifier -->|Verified Critiques| DB[(PostgreSQL)]
        Backend -->|Conflict Detection| Intelligence[Conflict Service]
        Intelligence -->|Conflicts| DB
    end
    
    Backend -->|Serve Data| Frontend
```

## 2. Folder Structure

```
.
├── client/                 # React Frontend (Vite)
│   ├── src/
│   │   ├── components/     # UI Components (CritiqueCard, Sidebar, etc.)
│   │   ├── pages/          # Pages (Dashboard, Upload, Conflicts)
│   │   ├── hooks/          # Data fetching hooks
│   │   └── lib/            # Utilities
├── server/                 # Node.js Backend
│   ├── services/           # MCP Services
│   │   ├── pipeline.ts     # Orchestrator
│   │   ├── rag.ts          # Retrieval Augmented Generation
│   │   └── prompts.ts      # LLM Prompts (Extractor/Verifier)
│   ├── routes.ts           # API Endpoints
│   ├── db.ts               # Database Connection
│   └── storage.ts          # Data Access Layer
├── shared/                 # Shared Types & Schema
│   ├── schema.ts           # Drizzle ORM Models
│   └── routes.ts           # API Contract
├── Dockerfile.backend      # Backend Deployment
├── Dockerfile.frontend     # Frontend Deployment
└── docker-compose.yml      # Local Orchestration
```

## 3. Deployment Instructions

### Prerequisites
- Docker & Docker Compose
- Ollama (running locally on port 11434)
- Pull Llama 3 model: `ollama pull llama3`

### Running Locally (Docker)

1. Build and start services:
   ```bash
   docker-compose up --build
   ```

2. Access the application:
   - Frontend: `http://localhost:80`
   - Backend: `http://localhost:5000`

3. The system connects to your local Ollama instance via `host.docker.internal`.

### Running on Replit
- The application is pre-configured to run in "Mock Mode" for demonstration if a local Ollama instance is not reachable.
- To enable real LLM inference, ensure the backend can reach an Ollama instance (set `OLLAMA_BASE_URL`).

## 4. MCP Prompt Templates
Found in `server/services/prompts.ts`.

- **Extractor**: Extracts claims, polarity, and evidence status.
- **Verifier**: Checks if quotes exist in the source text.
- **Conflict**: Detects contradictions between reviewers.

## 5. Explaining MCP to Judges
"This system transforms unstructured peer review text into structured, actionable data. Unlike standard RAG which just retrieves text, our **Model-Centric Pipeline** acts as an intelligent agent: it *extracts* specific claims, *verifies* them against the paper's actual content to detect hallucinations, and *cross-references* multiple reviewers to find contradictions. It's not just a chat bot; it's a structured reasoning engine for academic integrity."
