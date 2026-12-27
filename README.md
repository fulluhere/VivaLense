# VivaLens - AI-Powered Interview Preparation Platform

**Practice smarter. Perform better. See beyond answers.**

VivaLens is an AI-powered interview preparation platform that helps developers prepare for technical interviews through adaptive questioning, coding challenges, speech-based responses, and AI-driven evaluation.

It also supports knowledge-based interviews using uploaded PDF documents and Retrieval-Augmented Generation (RAG), allowing candidates to practice questions grounded in their own study material.

**Live Demo:** [VivaLens](https://ai-interviewer-one-alpha.vercel.app/)

---

## Key Features

### 1. Interview Preparation
- **General Interviews:** Generate technical interview questions based on selected interview configurations.
- **Adaptive Interviews:** Receive dynamic follow-up questions based on previous responses.
- **Coding Interviews:** Solve programming questions using an integrated Monaco code editor.
- **Knowledge-Based Interviews:** Upload PDF documents and practice questions generated from their content.

### 2. AI-Powered Evaluation
- Evaluate technical and conceptual answers.
- Generate scores and detailed feedback.
- Identify strengths and areas for improvement.
- Support coding-answer evaluation.

### 3. Speech-Based Interviews
- Submit audio responses.
- Convert speech into text using Whisper.
- Support oral interview evaluation.

### 4. Personalized Feedback
- Review completed interview sessions.
- Analyze scores and AI-generated feedback.
- Identify areas that need improvement.

### 5. Authentication and Real-Time Communication
- JWT-based authentication.
- Google OAuth integration.
- Real-time interview session updates using Socket.IO.

---

## System Architecture

VivaLens consists of three main services:

| Service | Technologies | Default Port |
|---|---|---:|
| Frontend | React, Vite, Redux Toolkit | 5173 |
| Backend | Node.js, Express, MongoDB, Socket.IO | 5000 |
| AI Service | Python, FastAPI, LangChain, Ollama | 8000 |

### Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Node.js / Express Backend]
    C --> D[(MongoDB)]
    C --> E[FastAPI AI Service]
    E --> F[LangChain]
    F --> G[Ollama LLM]
    F --> H[ChromaDB Vector Store]
    E --> I[Whisper Audio Transcription]
    C --> J[Socket.IO]
    J --> B
```

### Request Flow

1. The React frontend communicates with the Express backend.
2. The backend manages authentication, interview sessions, and database operations.
3. The backend communicates with the FastAPI AI service.
4. The AI service handles question generation, evaluation, transcription, and RAG operations.
5. LangChain integrates the language model and vector database.
6. Socket.IO provides real-time session updates to the frontend.

---

## Technology Stack

**Frontend**
- React 19
- Vite
- Redux Toolkit
- React Router
- Tailwind CSS
- Monaco Editor
- Chart.js
- Socket.IO Client

**Backend**
- Node.js
- Express 5
- MongoDB
- Mongoose
- JWT Authentication
- Google OAuth
- Socket.IO

**AI Service**
- Python
- FastAPI
- LangChain
- LangChain Chroma
- LangChain Ollama
- ChromaDB
- Ollama
- Whisper
- PyPDF

---

## RAG-Based Knowledge Interviews

VivaLens uses Retrieval-Augmented Generation (RAG) to generate interview questions grounded in uploaded PDF documents.

### Workflow

1. The user uploads a PDF document.
2. The AI service extracts text from the document.
3. Extracted text is divided into smaller chunks.
4. LangChain generates embeddings using `nomic-embed-text`.
5. ChromaDB stores document embeddings and metadata.
6. Relevant chunks are retrieved during question generation and evaluation.
7. Ollama uses the retrieved context to generate grounded responses.

### RAG Configuration

| Parameter | Configuration |
|---|---|
| Embedding Model | `nomic-embed-text` |
| Language Model | `qwen2.5:3b` |
| Chunk Size | 1000 |
| Chunk Overlap | 150 |
| Vector Database | ChromaDB |

---

## Getting Started

### Prerequisites

Install the following before running the application:

- Node.js and npm
- Python
- MongoDB Atlas account or local MongoDB instance
- Ollama
- FFmpeg
- Git

### 1. Clone the Repository

```powershell
git clone https://github.com/fulluhere/AI-interviewer.git
cd AI-interviewer
```

### 2. Backend Setup

```powershell
cd backend
npm install
```

Create a `.env` file inside the `backend` directory.

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
NODE_ENV=development
JWT_SECRET=your_secure_jwt_secret
GOOGLE_CLIENT_ID=your_google_oauth_client_id
AI_SERVICE_API_KEY=your_shared_ai_service_key
```

Start the backend:

```powershell
npm run dev
```

Backend URL:

`http://localhost:5000`

### 3. AI Service Setup

Open another terminal from the project root:

```powershell
cd ai-service
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a `.env` file inside `ai-service`:

```env
AI_SERVICE_PORT=8000
OLLAMA_MODEL_NAME=qwen2.5:3b
AI_SERVICE_API_KEY=your_shared_ai_service_key
```

Use the same `AI_SERVICE_API_KEY` in both the backend and AI service.

Download the required Ollama models:

```powershell
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Make sure Ollama is running.

Install FFmpeg and ensure `ffmpeg` and `ffprobe` are accessible through your system PATH.

Start the AI service:

```powershell
python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

FastAPI documentation:

`http://127.0.0.1:8000/docs`

### 4. Frontend Setup

Open another terminal from the project root:

```powershell
cd frontend
npm install
```

Create a `.env` file inside `frontend`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Start the frontend:

```powershell
npm run dev
```

Open:

`http://localhost:5173`

---

## Running the Application

Start the services in this order:

1. Make sure MongoDB is accessible.
2. Start Ollama with the required models.
3. Start the Node.js backend.
4. Start the FastAPI AI service.
5. Start the React frontend.

Keep each service running in its own terminal.

---

## API Services

### Node.js Backend

| Endpoint | Description |
|---|---|
| `GET /` | Backend health response |
| `/api/users` | Authentication and user-related routes |
| `/api/sessions` | Interview session routes |

### FastAPI AI Service

| Endpoint | Method | Description |
|---|---|---|
| `/generate-questions` | POST | Generate interview questions |
| `/transcribe` | POST | Transcribe audio responses |
| `/evaluate` | POST | Evaluate interview responses |
| `/generate-followup` | POST | Generate adaptive follow-up questions |
| `/ingest-pdf` | POST | Ingest PDF documents into the RAG knowledge base |

For detailed request schemas, visit the FastAPI interactive documentation at `/docs`.

---

## Development Commands

**Frontend**

```powershell
npm run dev
npm run build
npm run preview
npm run lint
```

**Backend**

```powershell
npm run dev
npm start
```

**AI Service**

```powershell
python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

---

## Troubleshooting

| Problem | Possible Solution |
|---|---|
| Backend cannot connect to MongoDB | Verify `MONGO_URI`, database credentials, and Atlas network access. |
| AI service cannot connect to Ollama | Ensure Ollama is running and the configured model is downloaded. |
| AI service authentication fails | Verify that the shared API key matches in both services. |
| Audio transcription fails | Check FFmpeg, FFprobe, and supported audio formats. |
| Frontend cannot communicate with backend | Verify `VITE_API_URL`, backend availability, and CORS configuration. |
| PDF ingestion fails | Check the AI service logs, PDF validity, and embedding model availability. |

---

## Security Considerations

- Never commit `.env` files, API keys, database credentials, or OAuth secrets.
- Use strong JWT secrets.
- Keep backend and AI service credentials synchronized.
- Configure CORS to allow only trusted frontend origins.
- Validate uploaded files and restrict upload sizes.
- Protect sensitive API endpoints with appropriate authentication.

---

## Current Limitations

- AI response quality depends on the selected language model.
- AI inference latency depends on available hardware and model configuration.
- ChromaDB uses persistent vector storage.
- Production deployments require separate configuration for the frontend, backend, AI service, database, and model infrastructure.

---

## Future Improvements

- More language-model options.
- Improved evaluation consistency and benchmarking.
- Expanded interview analytics and performance tracking.
- Additional interview customization.
- Scalable AI inference infrastructure.
- More programming languages and coding challenges.

---

## License

No license has been specified yet. Please add an appropriate open-source license before distributing the project under an open-source license.

---

**Built with React, Node.js, Python, and AI.**
