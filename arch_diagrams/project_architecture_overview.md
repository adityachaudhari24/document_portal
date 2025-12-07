# Document Portal - Project Architecture Overview

## 📋 Table of Contents
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Layer Breakdown](#layer-breakdown)
- [Technology Stack](#technology-stack)

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          DOCUMENT PORTAL APPLICATION                          │
│                         FastAPI-based RAG System                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              PRESENTATION LAYER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   HTML UI    │  │  Static CSS  │  │   FastAPI    │  │     CORS     │   │
│  │ (Jinja2)     │  │   Styling    │  │   Routes     │  │  Middleware  │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                               │
│  Entry Point: api/main.py                                                    │
│  Endpoints: /, /health, /analyze, /compare, /chat/index, /chat/query        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                             BUSINESS LOGIC LAYER                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                    src/ - Core Modules                              │    │
│  │                                                                      │    │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐  │    │
│  │  │ document_       │  │ document_       │  │  document_       │  │    │
│  │  │ ingestion/      │  │ analyzer/       │  │  compare/        │  │    │
│  │  │                 │  │                 │  │                  │  │    │
│  │  │ • DocHandler    │  │ • Document      │  │ • Document       │  │    │
│  │  │ • ChatIngestor  │  │   Analyzer      │  │   Comparator     │  │    │
│  │  │ • Document      │  │                 │  │   (File Handler) │  │    │
│  │  │   Comparator    │  │ LLM-based       │  │ • Document       │  │    │
│  │  │ • FaissManager  │  │ extraction      │  │   ComparatorLLM  │  │    │
│  │  │                 │  │                 │  │                  │  │    │
│  │  │ PDF handling,   │  │ Extract:        │  │ LLM-based        │  │    │
│  │  │ session mgmt,   │  │ • Title         │  │ side-by-side     │  │    │
│  │  │ vector indexing │  │ • Author        │  │ comparison       │  │    │
│  │  └─────────────────┘  │ • Summary       │  └──────────────────┘  │    │
│  │                        │ • Metadata      │                        │    │
│  │  ┌─────────────────┐  └─────────────────┘                        │    │
│  │  │ document_chat/  │                                              │    │
│  │  │                 │                                              │    │
│  │  │ • Conversational│                                              │    │
│  │  │   RAG           │                                              │    │
│  │  │                 │                                              │    │
│  │  │ LCEL-based RAG  │                                              │    │
│  │  │ • Context       │                                              │    │
│  │  │   retrieval     │                                              │    │
│  │  │ • Question      │                                              │    │
│  │  │   rewriting     │                                              │    │
│  │  │ • History-aware │                                              │    │
│  │  └─────────────────┘                                              │    │
│  └────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            INFRASTRUCTURE LAYER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   utils/     │  │   model/     │  │   prompt/    │  │   logger/    │   │
│  │              │  │              │  │              │  │              │   │
│  │ • config_    │  │ • models.py  │  │ • prompt_    │  │ • custom_    │   │
│  │   loader     │  │              │  │   library    │  │   logger     │   │
│  │ • model_     │  │ Pydantic     │  │              │  │              │   │
│  │   loader     │  │ schemas:     │  │ Prompt       │  │ Structured   │   │
│  │ • document_  │  │ • Metadata   │  │ templates:   │  │ logging with │   │
│  │   ops        │  │ • Change     │  │ • Analysis   │  │ context      │   │
│  │ • file_io    │  │   Format     │  │ • Comparison │  │              │   │
│  │              │  │ • Summary    │  │ • RAG Q&A    │  │              │   │
│  │ Session mgmt │  │   Response   │  │ • Context    │  │              │   │
│  │ File adapters│  │              │  │   rewrite    │  │              │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                               │
│  ┌──────────────┐                                                            │
│  │ exception/   │                                                            │
│  │              │                                                            │
│  │ • custom_    │                                                            │
│  │   exception  │                                                            │
│  │              │                                                            │
│  │ Centralized  │                                                            │
│  │ error        │                                                            │
│  │ handling     │                                                            │
│  └──────────────┘                                                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EXTERNAL SERVICES LAYER                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│  │  LLM Providers   │  │   Embeddings     │  │  Vector Store    │          │
│  │                  │  │                  │  │                  │          │
│  │ • Google Gemini  │  │ • Google         │  │ • FAISS          │          │
│  │ • Groq (Llama)   │  │   Generative AI  │  │                  │          │
│  │                  │  │   Embeddings     │  │ Local disk-based │          │
│  │ via LangChain    │  │                  │  │ vector search    │          │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘          │
│                                                                               │
│  Configuration: config/config.yaml + Environment Variables                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              DATA STORAGE LAYER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│  │   File Storage   │  │  Vector Indices  │  │    Log Files     │          │
│  │                  │  │                  │  │                  │          │
│  │ data/            │  │ faiss_index/     │  │ logs/            │          │
│  │ ├─ document_     │  │ ├─ {session_id}/ │  │ ├─ {date}.log   │          │
│  │ │  analysis/     │  │ │  ├─ index.faiss│  │                  │          │
│  │ │  └─ {session}/ │  │ │  ├─ index.pkl  │  │ Timestamped logs │          │
│  │ ├─ document_     │  │ │  └─ ingested_  │  │ with structured  │          │
│  │ │  compare/      │  │ │     meta.json  │  │ data             │          │
│  │ │  └─ {session}/ │  │                  │  │                  │          │
│  │ └─ uploads/      │  │ Session-based or │  │                  │          │
│  │    └─ {session}/ │  │ shared indices   │  │                  │          │
│  │                  │  │                  │  │                  │          │
│  │ Session-isolated │  │ Idempotent adds  │  │                  │          │
│  │ PDF storage      │  │ Fingerprinting   │  │                  │          │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
document_portal/
│
├── api/                          # 🌐 API Layer
│   └── main.py                   # FastAPI application entry point
│                                 # Routes: analyze, compare, chat/index, chat/query
│
├── src/                          # 🧠 Core Business Logic
│   ├── document_ingestion/       # 📥 Document Processing
│   │   └── data_ingestion.py    # DocHandler, ChatIngestor, FaissManager
│   │                             # PDF reading, session management, vector indexing
│   │
│   ├── document_analyzer/        # 🔍 Document Analysis
│   │   └── data_analysis.py     # DocumentAnalyzer
│   │                             # LLM-based metadata extraction
│   │
│   ├── document_compare/         # ⚖️ Document Comparison
│   │   └── document_comparator.py # DocumentComparatorLLM
│   │                             # Side-by-side comparison with LLM
│   │
│   └── document_chat/            # 💬 RAG Chat System
│       └── retrieval.py          # ConversationalRAG
│                                 # LCEL-based retrieval-augmented generation
│
├── utils/                        # 🛠️ Utility Functions
│   ├── config_loader.py          # YAML configuration loader
│   ├── model_loader.py           # LLM & Embedding model initialization
│   ├── document_ops.py           # File adapters, document loaders
│   ├── file_io.py                # Session ID generation, file operations
│   └── test_utils.py             # Testing utilities
│
├── model/                        # 📝 Data Models
│   └── models.py                 # Pydantic schemas (Metadata, SummaryResponse)
│
├── prompt/                       # 📋 Prompt Templates
│   └── prompt_library.py         # Centralized prompt registry
│
├── logger/                       # 📊 Logging
│   └── custom_logger.py          # Structured logging with context
│
├── exception/                    # ⚠️ Error Handling
│   └── custom_exception.py       # Custom exceptions
│
├── config/                       # ⚙️ Configuration
│   └── config.yaml               # Model configs, parameters
│
├── templates/                    # 🎨 UI Templates
│   └── index.html                # Web interface
│
├── static/                       # 💅 Static Assets
│   └── style.css                 # Styling
│
├── data/                         # 💾 Data Storage
│   ├── document_analysis/        # Analyzed document storage
│   └── document_compare/         # Comparison document storage
│
├── faiss_index/                  # 🗄️ Vector Store
│   └── {session_id}/             # Session-based FAISS indices
│
├── logs/                         # 📋 Application Logs
│
├── tests/                        # 🧪 Testing
│   ├── test_routes.py            # API endpoint tests
│   └── test_unit_cases.py        # Unit tests
│
├── arch_diagrams/                # 📐 Architecture Documentation
│
├── infrastructure/               # ☁️ Cloud Infrastructure
│   └── document-portal-cf.yaml   # CloudFormation template
│
├── requirements.txt              # 📦 Python dependencies
├── Dockerfile                    # 🐳 Container configuration
└── README.md                     # 📖 Documentation
```

---

## 🔄 Layer Breakdown

### 1️⃣ **Presentation Layer** (API Interface)
- **FastAPI Routes** (`api/main.py`)
- **HTML/CSS UI** (Jinja2 templates)
- **CORS Middleware** for cross-origin requests
- **Request/Response handling**

**Key Features:**
- RESTful API endpoints
- File upload handling
- Session management via form parameters
- JSON responses

---

### 2️⃣ **Business Logic Layer** (Core Features)

#### 📥 **Document Ingestion** (`src/document_ingestion/`)
- **DocHandler**: PDF saving and reading with session isolation
- **ChatIngestor**: Complete RAG pipeline setup
  - Document splitting
  - Vector embedding
  - FAISS index creation
- **FaissManager**: Idempotent document indexing
  - Fingerprint-based deduplication
  - Metadata tracking
  - Load-or-create pattern

#### 🔍 **Document Analyzer** (`src/document_analyzer/`)
- **DocumentAnalyzer**: LLM-powered metadata extraction
  - Title, Author, Summary
  - Date, Publisher, Language
  - Sentiment analysis
  - Uses structured output parsing (Pydantic)

#### ⚖️ **Document Compare** (`src/document_compare/`)
- **DocumentComparator**: File handling and combination
- **DocumentComparatorLLM**: Intelligent comparison
  - Page-by-page difference detection
  - Structured output (DataFrame)

#### 💬 **Document Chat** (`src/document_chat/`)
- **ConversationalRAG**: LCEL-based RAG system
  - Question contextualization with chat history
  - Document retrieval from FAISS
  - Answer generation with context
  - Lazy initialization pattern

---

### 3️⃣ **Infrastructure Layer** (Supporting Services)

#### 🛠️ **Utilities**
- **ModelLoader**: LLM and embedding initialization
  - Multi-provider support (Google, Groq)
  - API key management (ECS secrets + env vars)
  - Configuration-driven model selection
- **ConfigLoader**: YAML configuration management
- **DocumentOps**: File adapters and loaders
- **FileIO**: Session management, file operations

#### 📝 **Models & Schemas**
- Pydantic models for type safety
- Request/response validation
- Structured LLM output parsing

#### 📋 **Prompts**
- Centralized prompt registry
- Template management
- Reusable across features

#### 📊 **Logging & Exceptions**
- Structured logging with context
- Centralized error handling
- Debug traceability

---

### 4️⃣ **External Services Layer**

#### 🤖 **LLM Providers**
- Google Gemini (via LangChain)
- Groq (Llama models)
- Configurable via `config.yaml`

#### 🧮 **Embeddings**
- Google Generative AI Embeddings
- Model: `models/embedding-001`

#### 🗄️ **Vector Store**
- FAISS (Facebook AI Similarity Search)
- Local disk-based storage
- Session-isolated indices

---

### 5️⃣ **Data Storage Layer**

#### 📂 **File Storage**
- Session-based organization
- Automatic directory creation
- PDF uploads stored by session

#### 🗄️ **Vector Indices**
- FAISS index files (`index.faiss`, `index.pkl`)
- Metadata tracking (`ingested_meta.json`)
- Idempotent document ingestion

#### 📋 **Logs**
- Timestamped log files
- Structured logging data
- Error tracking and debugging

---

## 🔧 Technology Stack

### **Backend Framework**
- **FastAPI** - Modern, high-performance web framework
- **Python 3.10+**

### **AI/ML Stack**
- **LangChain** - LLM orchestration framework
- **LangChain Community** - Document loaders, vector stores
- **FAISS** - Vector similarity search
- **Google Generative AI** - Embeddings & LLM (Gemini)
- **Groq** - Alternative LLM provider (Llama)

### **Document Processing**
- **PyMuPDF (fitz)** - PDF text extraction
- **Docx2txt** - Word document processing
- **RecursiveCharacterTextSplitter** - Text chunking

### **Data Handling**
- **Pydantic** - Data validation and schemas
- **Pandas** - DataFrame operations (comparisons)

### **Utilities**
- **python-dotenv** - Environment variable management
- **PyYAML** - Configuration file parsing
- **structlog** / custom logger - Structured logging

### **Frontend**
- **Jinja2** - Template engine
- **HTML/CSS** - Web interface

### **Deployment**
- **Docker** - Containerization
- **AWS CloudFormation** - Infrastructure as code
- **ECS** - Container orchestration (implied)

---

## 🎯 Key Design Patterns

### 1. **Session-Based Isolation**
Every operation is isolated by session ID for multi-tenancy.

### 2. **Lazy Initialization**
Components like RAG chain are built only when needed.

### 3. **Idempotent Operations**
FAISS Manager uses fingerprinting to avoid duplicate document ingestion.

### 4. **Configuration-Driven**
LLM providers, models, and parameters are externalized to YAML.

### 5. **Structured Output Parsing**
Pydantic models ensure LLM outputs conform to expected schemas.

### 6. **LCEL (LangChain Expression Language)**
RAG pipeline uses declarative chains for readability and maintainability.

### 7. **Centralized Error Handling**
Custom exceptions and structured logging throughout.

---

## 🔄 Data Flow Summary

```
User Request → FastAPI Endpoint → Business Logic Module → 
Utils/Model Loader → External LLM/Embeddings → 
Vector Store / File Storage → Response to User
```

---