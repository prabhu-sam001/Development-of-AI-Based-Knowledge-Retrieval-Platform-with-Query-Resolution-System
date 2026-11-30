AI-Powered Intelligent Knowledge Retrieval & Query Resolution Platform

Infosys Springboard Virtual Internship Project — Batch 4

An AI-powered, domain-agnostic knowledge retrieval platform that combines Retrieval-Augmented Generation (RAG), semantic search, multi-agent orchestration and conversational memory to deliver accurate, context-aware responses from uploaded documents.

⸻

🌐 Live Application

Component	Platform	Link
Frontend Application	Vercel	Open Application
Backend REST API	Render	Backend API
API Documentation	Swagger UI	Explore API Docs

⸻

📌 1. Project Overview

Organizations, educational institutions and businesses maintain large volumes of information across documents, policies, handbooks, reports and FAQs.

Finding accurate information from these documents manually is time-consuming and inefficient.

The AI-Powered Knowledge Retrieval Platform addresses this problem through an intelligent document processing and conversational query resolution system.

Users can upload documents, ask questions using natural language and receive context-aware answers generated from the uploaded knowledge base.

The system uses a multi-agent LangGraph architecture to understand queries, retrieve relevant information, identify ambiguous questions, maintain conversational context and generate grounded responses.

Key Objectives

* Automate document processing and knowledge extraction.
* Enable semantic search across uploaded documents.
* Provide accurate, context-aware query resolution.
* Maintain conversational memory across interactions.
* Identify unanswered questions and knowledge gaps.
* Improve response transparency through source citations.
* Support both text-based and voice-based interactions.

⸻

✨ 2. Key Features

2.1 Intelligent Document Processing

* Upload PDF, DOCX, TXT and CSV documents.
* Extract and process document contents.
* Split documents into manageable text chunks.
* Generate vector embeddings using FastEmbed.
* Store document representations in Qdrant.

2.2 Retrieval-Augmented Generation (RAG)

* Semantic similarity-based document retrieval.
* Retrieve relevant document chunks.
* Rerank retrieved results using FlashRank.
* Generate responses grounded in retrieved information.
* Provide document-level source citations.

2.3 Multi-Agent Query Resolution

* Five specialized AI agents.
* Query understanding and intent classification.
* Conversational memory and context resolution.
* Ambiguity detection and clarification.
* Intelligent retrieval and response generation.

2.4 Conversational Memory

* Maintain conversation context.
* Resolve follow-up questions.
* Convert context-dependent questions into standalone queries.
* Support continuous conversations.

2.5 Response Transparency

* Display retrieved document sources.
* Show confidence scores.
* Display relevant document chunks.
* Distinguish between reliable answers and knowledge gaps.

2.6 Knowledge Gap Analytics

* Track unanswered questions.
* Identify low-confidence queries.
* Monitor query statistics.
* Delete individual knowledge gap reports.
* Clear historical analytics reports.

2.7 Voice Interaction

* Speech-to-text using the browser Web Speech API.
* Text-to-speech response generation.
* Microphone permission handling.
* Audio playback controls.

⸻

🏗️ 3. System Architecture

The application follows a decoupled frontend-backend architecture.

                  USER
                    |
                    |
             React Frontend
              (Vite + UI)
                    |
             REST API Requests
                    |
                    v
              FastAPI Backend
                    |
          +---------+----------+
          |                    |
          v                    v
    Document Upload       Query Processing
          |                    |
          v                    v
    Document Parsing     Conversation Memory
          |                    |
          v                    v
    Text Chunking        Query Understanding
          |                    |
          v                    v
    FastEmbed            Clarification Agent
    Embeddings                 |
          |                    v
          v               Qdrant Retrieval
       Qdrant                   |
          |                    v
          |               FlashRank
          |               Reranking
          |                    |
          +--------------------+
                               |
                               v
                       Response Generation
                               |
                               v
                       Grounded Response
                               |
                               v
                      Confidence & Citations
                               |
                               v
                         User Interface

Technology Architecture

Layer	Technology
Frontend	React.js
Build Tool	Vite
Styling	Tailwind CSS
Backend	Python, FastAPI
AI Orchestration	LangGraph
LLM Integration	Groq, Google Gemini
Embeddings	FastEmbed
Vector Database	Qdrant
Reranking	FlashRank
Relational Database	PostgreSQL / SQLite
ORM	SQLAlchemy
Authentication	JWT
Voice Processing	Web Speech API
Frontend Hosting	Vercel
Backend Hosting	Render

⸻

🤖 4. Five-Agent Architecture

The platform implements five specialized agents using LangGraph.

Agent 1: Conversation Memory Agent

Purpose: Maintains conversational context.

Responsibilities:

* Access previous conversation history.
* Understand follow-up questions.
* Resolve pronouns and contextual references.
* Convert incomplete questions into standalone queries.

Example:

Previous question:
“What is the eligibility criteria?”

Follow-up:
“What about the minimum CGPA?”

The agent uses conversation context to understand the follow-up question.

Agent 2: Query Understanding Agent

Purpose: Understands the user’s query and identifies its intent.

Responsibilities:

* Analyze natural language queries.
* Classify query intent.
* Identify factual, procedural, comparative and ambiguous queries.
* Determine the appropriate processing route.

Agent 3: Clarification Agent

Purpose: Handles ambiguous queries.

Responsibilities:

* Identify incomplete or unclear questions.
* Generate clarification prompts.
* Request additional information when necessary.
* Prevent speculative retrieval.

Agent 4: Retrieval and Reranking Agent

Purpose: Finds the most relevant information from the knowledge base.

Responsibilities:

* Perform semantic retrieval using Qdrant.
* Retrieve the top 15 candidate chunks.
* Rerank candidates using FlashRank.
* Select the top 4 relevant chunks.
* Apply confidence threshold filtering.
* Identify potential knowledge gaps.

Agent 5: Response Generation Agent

Purpose: Generates the final answer.

Responsibilities:

* Process retrieved document context.
* Generate natural language responses.
* Ground responses in retrieved information.
* Include document references and citations.
* Avoid unsupported answers.

Agent Workflow

User Query
    |
    v
Conversation Memory Agent
    |
    v
Query Understanding Agent
    |
    +------ Ambiguous? ------ Yes
    |                           |
    |                           v
    |                   Clarification Agent
    |                           |
    |                           v
    |                    User Clarification
    |
    No
    |
    v
Retrieval & Reranking Agent
    |
    v
Confidence Evaluation
    |
    +------ Low Confidence ------+
    |                            |
    v                            v
Knowledge Gap               Response Generation
Detection                        Agent
                                 |
                                 v
                           Final Response

⸻

🔍 5. Retrieval-Augmented Generation (RAG)

The platform implements a document-grounded RAG pipeline.

Step 1: Document Ingestion

Users upload supported documents through the frontend.

Supported formats:

* PDF
* DOCX
* TXT
* CSV

Step 2: Document Processing

The backend extracts text and processes the document contents.

Step 3: Text Chunking

Documents are divided into smaller text segments.

Default configuration:

Parameter	Value
Chunk Size	800
Chunk Overlap	120

Step 4: Embedding Generation

FastEmbed generates 384-dimensional dense vector representations using:

BAAI/bge-small-en-v1.5

Step 5: Vector Storage

Generated embeddings are stored in Qdrant.

Step 6: Semantic Retrieval

When a user submits a query, the system generates its embedding and searches for semantically relevant document chunks.

Step 7: Reranking

FlashRank reranks the retrieved candidates using:

ms-marco-MiniLM-L-6-v2

Step 8: Response Generation

The selected document chunks are passed to the response generation agent to produce a context-aware answer.

⸻

📊 6. Confidence Scoring and Knowledge Gap Detection

The system evaluates retrieved information using confidence scoring.

The original implementation uses a sigmoid-based confidence transformation:

[
C = \frac{1}{1+e^{-z}}
]

Where:

* C = Confidence score.
* z = Input score.

Confidence Threshold

Confidence	Classification
≥ 75%	High Confidence
40%–74%	Medium Confidence
< 40%	Knowledge Gap

When retrieved information falls below the configured confidence threshold of 0.40, the system identifies a potential knowledge gap and records it in the analytics database.

⸻

🎙️ 7. Voice Interaction

The application supports voice-based interaction through browser-native speech capabilities.

Speech-to-Text

Uses:

* SpeechRecognition
* webkitSpeechRecognition

Features:

* Microphone access verification.
* Speech recognition.
* Interim speech transcription.
* Voice-based query submission.

Text-to-Speech

Uses:

window.speechSynthesis

Features:

* Converts generated responses into speech.
* Supports playback controls.
* Cleans markdown formatting before speech generation.

⸻

🛠️ 8. Technology Stack

Category	Technologies
Programming Languages	Python, JavaScript
Frontend	React.js, Vite
Styling	Tailwind CSS
Backend	FastAPI
AI Framework	LangChain, LangGraph
Language Models	Groq LLMs, Google Gemini
Embedding Model	FastEmbed
Vector Database	Qdrant
Reranking	FlashRank
Database	PostgreSQL, SQLite
ORM	SQLAlchemy
Authentication	JWT
Testing	Pytest
Deployment	Vercel, Render

⸻

📡 9. REST API Reference

The backend exposes RESTful endpoints through FastAPI.

Method	Endpoint	Description
GET	/	System status
GET	/api/health	System health check
POST	/api/register	User registration
POST	/api/login	User authentication
POST	/api/upload	Upload and process documents
GET	/api/documents	Retrieve indexed documents
DELETE	/api/documents/{id}	Delete a document
POST	/api/query	Process natural language queries
GET	/api/analytics	Retrieve analytics
DELETE	/api/analytics/{gap_id}	Delete individual knowledge gap
DELETE	/api/analytics	Clear analytics reports
POST	/api/seed-samples	Load sample knowledge data
GET	/api/chat/history/{session_id}	Retrieve conversation history

Interactive API Documentation

The FastAPI Swagger interface provides interactive API testing.

Open API Documentation

⸻

📁 10. Project Directory Structure

AI-Knowledge-Platform/
│
├── backend/
│   ├── .env.example
│   ├── requirements.txt
│   ├── Procfile
│   │
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── ingestion.py
│   ├── reranker.py
│   ├── agents.py
│   ├── security.py
│   │
│   ├── sample_data/
│   │
│   └── tests/
│
├── frontend/
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── vercel.json
│   │
│   ├── public/
│   │
│   └── src/
│       ├── components/
│       ├── utils/
│       ├── App.jsx
│       ├── main.jsx
│       └── index.css
│
├── .gitignore
├── LICENSE
└── README.md

⸻

🚀 11. Installation and Local Setup

Follow these instructions to run the project locally.

Prerequisites

Install the following:

* Python 3.10 or later.
* Node.js and npm.
* Git.
* VS Code (recommended).
* API keys for the configured LLM providers.

Step 1: Clone the Repository

git clone https://github.com/prabhu-sam001/Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System.git
cd Development-of-AI-Based-Knowledge-Retrieval-Platform-with-Query-Resolution-System

Step 2: Backend Setup

Navigate to the backend directory:

cd backend

Create a virtual environment:

python -m venv .venv

Activate it on macOS/Linux:

source .venv/bin/activate

On Windows:

.venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Step 3: Configure Backend Environment Variables

Create a .env file:

cp .env.example .env

Configure the required environment variables.

Important variables include:

GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
QDRANT_URL=
QDRANT_API_KEY=
DATABASE_URL=sqlite:///./query_system.db
JWT_SECRET_KEY=your_secure_random_secret
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=480

Generate a secure JWT secret:

python -c "import secrets; print(secrets.token_hex(32))"

For local execution, Qdrant can use local storage when configured appropriately.

Step 4: Start Backend Server

uvicorn main:app --host 127.0.0.1 --port 8000 --reload

Backend URL:

http://localhost:8000

Swagger documentation:

http://localhost:8000/docs

Step 5: Frontend Setup

Open another terminal.

Navigate to the frontend directory:

cd frontend

Install dependencies:

npm install

Create a frontend environment file:

cp .env.example .env

For local development, configure:

VITE_API_URL=http://localhost:8000

Step 6: Start Frontend

npm run dev

Frontend URL:

http://localhost:5173

The frontend will communicate with the locally running FastAPI backend.

⸻

☁️ 12. Deployment Guide

The project uses separate cloud deployments for the frontend and backend.

Component	Deployment Platform
Frontend	Vercel
Backend	Render
Vector Database	Qdrant Cloud or local storage
Relational Database	Neon PostgreSQL or SQLite

A. Backend Deployment Using Render

Prerequisites

* GitHub account.
* Render account.
* Groq API key.
* Optional Google Gemini API key.
* Qdrant Cloud credentials if using a cloud vector database.

Step 1: Create a Render Service

1. Open Render.
2. Sign in to your account.
3. Select New → Web Service.
4. Connect your GitHub account.
5. Select this repository.

Step 2: Configure Deployment

Use the following settings:

Setting	Configuration
Runtime	Python
Root Directory	backend
Build Command	pip install -r requirements.txt
Start Command	uvicorn main:app --host 0.0.0.0 --port $PORT --workers 1

The project also contains a Procfile with the backend startup command.

Step 3: Configure Environment Variables

Add the required variables through Render’s Environment settings.

Refer to:

backend/.env.example

Configure:

Variable	Purpose
GROQ_API_KEY	Groq API authentication
GOOGLE_API_KEY	Gemini fallback authentication
QDRANT_URL	Qdrant Cloud endpoint
QDRANT_API_KEY	Qdrant authentication
QDRANT_COLLECTION_NAME	Vector collection name
DATABASE_URL	Relational database connection
JWT_SECRET_KEY	Authentication secret
JWT_ALGORITHM	JWT signing algorithm
JWT_ACCESS_TOKEN_EXPIRE_MINUTES	Token expiry

Also configure the model names, embedding settings and retrieval thresholds from the example environment file.

Important: Generate your own JWT secret and use your own API credentials. Never upload real credentials to GitHub.

Step 4: Deploy

Click Create Web Service.

Wait for the build and deployment to complete.

Verify the backend using:

https://YOUR-BACKEND-URL.onrender.com/docs

B. Frontend Deployment Using Vercel

Step 1: Create a Vercel Project

1. Open Vercel.
2. Sign in using GitHub.
3. Select Add New → Project.
4. Import your GitHub repository.

Step 2: Configure Build Settings

Setting	Configuration
Framework Preset	Vite
Root Directory	frontend
Build Command	npm run build
Output Directory	dist
Install Command	npm install

Step 3: Configure Environment Variables

Add:

VITE_API_URL=https://YOUR-BACKEND-URL.onrender.com

Replace the placeholder with your actual deployed Render backend URL.

Step 4: Deploy

Click Deploy.

After successful deployment, open the generated Vercel URL.

Step 5: Verify Integration

Test the following:

* Frontend loads successfully.
* Backend connectivity works.
* User registration and login work.
* Document uploads work.
* Queries return responses.
* Conversation history is maintained.
* Analytics are accessible.

⸻

13. Important Deployment Considerations

Environment Variables

* Never commit .env files.
* Use .env.example to document required configuration.
* Configure secrets directly in Render and Vercel.
* Vite environment variables are embedded during the frontend build.

Database Persistence

For production deployments:

* Prefer managed PostgreSQL for relational storage.
* Use persistent or managed Qdrant storage for vector data.
* Do not rely on temporary filesystem storage for important uploaded documents or database records.

Free-Tier Hosting

Render and other free-tier hosting services may have:

* Cold starts.
* Limited CPU and memory.
* Execution time restrictions.
* Storage limitations.

For reliable long-term operation, use persistent database services and appropriate hosting resources.

Frontend and Backend Connectivity

Ensure that:

VITE_API_URL

points to the correct deployed backend.

If the backend URL changes, update the Vercel environment variable and redeploy the frontend.

⸻

🧪 14. Automated Testing

The backend includes a pytest test suite.

Navigate to the backend:

cd backend

Run:

python -m pytest tests -o pythonpath=. -v

The original test suite covers areas including:

* Agent schemas and query classification.
* LangGraph clarification routing.
* Confidence scoring.
* Retrieval and reranking.
* Document parsing.
* Text chunking.
* PDF and CSV ingestion.
* API query workflows.

⸻

📈 15. Project Milestones

Milestone	Deliverables	Status
Milestone 1	Document ingestion, parsing, chunking and embedding generation	Completed
Milestone 2	Query understanding, retrieval and response generation agents	Completed
Milestone 3	Conversation memory, clarification, voice interaction and transparency panel	Completed
Milestone 4	Knowledge gap analytics, automated tests and cloud deployment	Completed

⸻

🔮 16. Future Enhancements

Potential improvements include:

* Support for additional document formats.
* Improved multilingual query understanding.
* Advanced retrieval and reranking strategies.
* Expanded document-level access controls.
* Improved evaluation of answer accuracy.
* More comprehensive monitoring and analytics.
* Scalable document storage and processing.

⸻

👨‍💻 17. Project Information

Project: Development of AI-Based Knowledge Retrieval Platform with Query Resolution System

Program: Infosys Springboard Virtual Internship Program 7.0

Batch: Batch 4

Domain: Artificial Intelligence and Machine Learning

Repository: GitHub Repository

Live Application: Launch Platform

⸻

📄 License

This repository retains the project’s original LICENSE file.

Refer to LICENSE for applicable licensing terms.

⸻

🙏 Acknowledgements

Developed as part of the Infosys Springboard Virtual Internship Program 7.0.

The project builds upon the original implementation and contributions of the project collaborators. Original project attribution is retained in the repository history and project materials.