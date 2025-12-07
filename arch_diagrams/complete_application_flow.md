# Document Portal - Complete Application Flow Diagram

## 📋 Table of Contents
- [Overview](#overview)
- [Application Entry Point](#application-entry-point)
- [Feature Flow Diagrams](#feature-flow-diagrams)
- [Component Interaction Matrix](#component-interaction-matrix)
- [Detailed Flow Charts](#detailed-flow-charts)

---

## 🎯 Overview

This document provides a comprehensive view of how the Document Portal application flows from user request to response, detailing all component interactions, data transformations, and external service calls.

---

## 🚀 Application Entry Point & Bootstrap

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        APPLICATION STARTUP                                │
└─────────────────────────────────────────────────────────────────────────┘

     1. Load Environment
        │
        ├─── .env file (local)
        └─── ECS Secrets (production)
        
     2. Initialize FastAPI App
        │
        ├─── Mount static files (/static)
        ├─── Configure Jinja2 templates
        └─── Add CORS middleware
        
     3. Define Routes
        │
        ├─── GET  /              → serve_ui()
        ├─── GET  /health        → health()
        ├─── POST /analyze       → analyze_document()
        ├─── POST /compare       → compare_documents()
        ├─── POST /chat/index    → chat_build_index()
        └─── POST /chat/query    → chat_query()

     4. Start Server
        │
        └─── uvicorn api.main:app --port 8080 --reload


┌─────────────────────────────────────────────────────────────────────────┐
│                       COMPONENT INITIALIZATION                            │
└─────────────────────────────────────────────────────────────────────────┘

When a request arrives, components initialize in this order:

    ModelLoader
        ↓
    ├─ Load config.yaml
    ├─ Initialize ApiKeyManager
    │  ├─ Parse API_KEYS env var (JSON)
    │  └─ Fallback to individual env vars
    ├─ Load Embeddings (GoogleGenerativeAIEmbeddings)
    └─ Load LLM (ChatGoogleGenerativeAI or ChatGroq)
        ↓
    Feature-Specific Components
        ↓
    ├─ DocHandler / DocumentComparator / ChatIngestor
    ├─ DocumentAnalyzer / DocumentComparatorLLM / ConversationalRAG
    └─ FAISS Manager (if chat feature)
```

---

## 🔄 Feature Flow Diagrams

### 1️⃣ Document Analysis Flow (`/analyze`)

```
┌──────────┐
│  CLIENT  │
└────┬─────┘
     │ POST /analyze
     │ file: UploadFile (PDF)
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         api/main.py                              │
│                    analyze_document()                            │
└─────────────────────────────────────────────────────────────────┘
     │
     │ 1. Log receipt
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_ingestion/data_ingestion.py                 │
│                      DocHandler()                                │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize with session_id
     ├─ Create: data/document_analysis/{session_id}/
     │
     │ 2. save_pdf(FastAPIFileAdapter(file))
     ▼
     ├─ Validate PDF extension
     ├─ Write to: {session_path}/{filename}
     └─ Return: saved_path
     │
     │ 3. read_pdf(saved_path)
     ▼
     ├─ Open PDF with PyMuPDF (fitz)
     ├─ Extract text page-by-page
     ├─ Format: "\n--- Page N ---\n{text}"
     └─ Return: concatenated text
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_analyzer/data_analysis.py                   │
│                   DocumentAnalyzer()                             │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize LLM (via ModelLoader)
     ├─ Load prompt: PROMPT_REGISTRY["document_analysis"]
     ├─ Setup JsonOutputParser (Pydantic: Metadata)
     ├─ Setup OutputFixingParser (auto-fix JSON errors)
     │
     │ 4. analyze_document(text)
     ▼
     ├─ Build LCEL chain:
     │  prompt | llm | fixing_parser
     │
     ├─ Invoke with:
     │  {
     │    "format_instructions": parser.get_format_instructions(),
     │    "document_text": text
     │  }
     │
     ├─ LLM extracts structured metadata:
     │  • Summary (list of key points)
     │  • Title
     │  • Author(s)
     │  • DateCreated
     │  • LastModifiedDate
     │  • Publisher
     │  • Language
     │  • PageCount
     │  • SentimentTone
     │
     └─ Return: dict (Pydantic validated)
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESPONSE TO CLIENT                            │
│          JSONResponse(content=result)                            │
└─────────────────────────────────────────────────────────────────┘

EXTERNAL CALLS:
  └─ Google Gemini API (via LangChain ChatGoogleGenerativeAI)

DATA PERSISTED:
  └─ data/document_analysis/{session_id}/{filename}.pdf

LOGS GENERATED:
  └─ logs/{date}.log (structured logging at each step)
```

---

### 2️⃣ Document Comparison Flow (`/compare`)

```
┌──────────┐
│  CLIENT  │
└────┬─────┘
     │ POST /compare
     │ reference: UploadFile (PDF)
     │ actual: UploadFile (PDF)
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         api/main.py                              │
│                  compare_documents()                             │
└─────────────────────────────────────────────────────────────────┘
     │
     │ 1. Log receipt
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_ingestion/data_ingestion.py                 │
│                  DocumentComparator()                            │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize with session_id
     ├─ Create: data/document_compare/{session_id}/
     │
     │ 2. save_uploaded_files(reference, actual)
     ▼
     ├─ Validate PDF extensions
     ├─ Save both files to session directory
     └─ Return: (ref_path, act_path)
     │
     │ 3. combine_documents()
     ▼
     ├─ Iterate through session directory
     ├─ For each PDF:
     │  ├─ read_pdf(file_path)
     │  ├─ Extract text page-by-page with PyMuPDF
     │  └─ Format: "Document: {filename}\n{content}"
     │
     └─ Combine all documents with "\n\n" separator
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_compare/document_comparator.py              │
│                 DocumentComparatorLLM()                          │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize LLM (via ModelLoader)
     ├─ Load prompt: PROMPT_REGISTRY["document_comparison"]
     ├─ Setup JsonOutputParser (Pydantic: SummaryResponse)
     ├─ Setup OutputFixingParser
     │
     │ 4. compare_documents(combined_text)
     ▼
     ├─ Build LCEL chain:
     │  prompt | llm | parser
     │
     ├─ Invoke with:
     │  {
     │    "combined_docs": combined_text,
     │    "format_instruction": parser.get_format_instructions()
     │  }
     │
     ├─ LLM identifies differences:
     │  [
     │    {"Page": "1", "Changes": "description..."},
     │    {"Page": "2", "Changes": "description..."},
     │    ...
     │  ]
     │
     ├─ Convert to Pandas DataFrame
     └─ Return: df
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESPONSE TO CLIENT                            │
│   {                                                              │
│     "rows": df.to_dict(orient="records"),                       │
│     "session_id": session_id                                    │
│   }                                                              │
└─────────────────────────────────────────────────────────────────┘

EXTERNAL CALLS:
  └─ Google Gemini / Groq API (LLM comparison)

DATA PERSISTED:
  ├─ data/document_compare/{session_id}/reference.pdf
  └─ data/document_compare/{session_id}/actual.pdf

LOGS GENERATED:
  └─ Structured logs at each step
```

---

### 3️⃣ Chat Index Building Flow (`/chat/index`)

```
┌──────────┐
│  CLIENT  │
└────┬─────┘
     │ POST /chat/index
     │ files: List[UploadFile]
     │ session_id: Optional[str]
     │ chunk_size: int = 1000
     │ chunk_overlap: int = 200
     │ k: int = 5
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         api/main.py                              │
│                  chat_build_index()                              │
└─────────────────────────────────────────────────────────────────┘
     │
     │ 1. Wrap files in FastAPIFileAdapter
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_ingestion/data_ingestion.py                 │
│                    ChatIngestor()                                │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize ModelLoader
     ├─ Generate/use session_id
     ├─ Create directories:
     │  ├─ temp_dir: data/{session_id}/
     │  └─ faiss_dir: faiss_index/{session_id}/
     │
     │ 2. built_retriver(files, chunk_size, chunk_overlap, k)
     ▼
     │
     ├─── Step 2a: Save uploaded files
     │    │
     │    ├─ utils/file_io.save_uploaded_files()
     │    ├─ Save to: data/{session_id}/{filename}
     │    └─ Return: List[Path]
     │
     ├─── Step 2b: Load documents
     │    │
     │    ├─ utils/document_ops.load_documents()
     │    ├─ For each file extension:
     │    │  ├─ .pdf  → PyPDFLoader
     │    │  ├─ .docx → Docx2txtLoader
     │    │  └─ .txt  → TextLoader
     │    └─ Return: List[Document] (LangChain schema)
     │
     ├─── Step 2c: Split documents
     │    │
     │    ├─ RecursiveCharacterTextSplitter
     │    ├─ chunk_size=1000, chunk_overlap=200
     │    └─ Return: List[Document] (chunks)
     │
     ├─── Step 2d: Initialize FaissManager
     │    │
     │    ▼
     │   ┌──────────────────────────────────────────────┐
     │   │           FaissManager()                      │
     │   └──────────────────────────────────────────────┘
     │    │
     │    ├─ Create: faiss_index/{session_id}/
     │    ├─ Load embeddings (GoogleGenerativeAIEmbeddings)
     │    ├─ Load metadata: ingested_meta.json
     │    │
     │    │ load_or_create(texts, metadatas)
     │    ▼
     │    ├─ Check if index exists:
     │    │  ├─ index.faiss
     │    │  └─ index.pkl
     │    │
     │    ├─ IF EXISTS:
     │    │  └─ FAISS.load_local() → vectorstore
     │    │
     │    ├─ IF NOT EXISTS:
     │    │  ├─ FAISS.from_texts(texts, embeddings, metadatas)
     │    │  ├─ vectorstore.save_local()
     │    │  └─ Create ingested_meta.json
     │    │
     │    │ add_documents(chunks) - IDEMPOTENT
     │    ▼
     │    ├─ For each chunk:
     │    │  ├─ Generate fingerprint:
     │    │  │  hash(text + source + row_id)
     │    │  ├─ Check if already ingested
     │    │  ├─ IF NEW: add to list
     │    │  └─ Update ingested_meta.json
     │    │
     │    ├─ vectorstore.add_documents(new_docs)
     │    ├─ vectorstore.save_local()
     │    └─ Return: count of added docs
     │
     └─── Step 2e: Create retriever
          │
          ├─ vectorstore.as_retriever(
          │    search_type="similarity",
          │    search_kwargs={"k": k}
          │  )
          └─ Return: retriever
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESPONSE TO CLIENT                            │
│   {                                                              │
│     "session_id": session_id,                                   │
│     "k": k,                                                     │
│     "use_session_dirs": true                                    │
│   }                                                              │
└─────────────────────────────────────────────────────────────────┘

EXTERNAL CALLS:
  └─ Google Generative AI Embeddings API
     (embed each chunk for vector storage)

DATA PERSISTED:
  ├─ data/{session_id}/{filenames}
  ├─ faiss_index/{session_id}/index.faiss
  ├─ faiss_index/{session_id}/index.pkl
  └─ faiss_index/{session_id}/ingested_meta.json

KEY FEATURE:
  ✓ Idempotent: Can call multiple times with different files
  ✓ Fingerprinting prevents duplicate ingestion
  ✓ Session-isolated indices for multi-tenancy
```

---

### 4️⃣ Chat Query Flow (`/chat/query`)

```
┌──────────┐
│  CLIENT  │
└────┬─────┘
     │ POST /chat/query
     │ question: str
     │ session_id: str
     │ k: int = 5
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         api/main.py                              │
│                      chat_query()                                │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Validate session_id exists
     ├─ Construct index_dir: faiss_index/{session_id}
     ├─ Check if index exists
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│         src/document_chat/retrieval.py                           │
│                 ConversationalRAG()                              │
└─────────────────────────────────────────────────────────────────┘
     │
     ├─ Initialize with session_id
     ├─ Load LLM (via ModelLoader)
     ├─ Load prompts:
     │  ├─ contextualize_question
     │  └─ context_qa
     │
     │ 1. load_retriever_from_faiss(index_dir, k, index_name)
     ▼
     │
     ├─── Step 1a: Load FAISS vectorstore
     │    │
     │    ├─ Load embeddings (ModelLoader)
     │    ├─ FAISS.load_local(
     │    │    index_dir,
     │    │    embeddings,
     │    │    index_name="index",
     │    │    allow_dangerous_deserialization=True
     │    │  )
     │    └─ vectorstore.as_retriever(
     │         search_type="similarity",
     │         search_kwargs={"k": k}
     │       )
     │
     ├─── Step 1b: Build LCEL Chain
     │    │
     │    ▼
     │   ┌──────────────────────────────────────────────────────┐
     │   │            LCEL CHAIN CONSTRUCTION                    │
     │   └──────────────────────────────────────────────────────┘
     │    │
     │    │ Pipeline has 3 stages:
     │    │
     │    ├─ STAGE 1: Question Rewriting with Context
     │    │  │
     │    │  question_rewriter = (
     │    │    {"input": itemgetter("input"),
     │    │     "chat_history": itemgetter("chat_history")}
     │    │    | contextualize_prompt
     │    │    | llm
     │    │    | StrOutputParser()
     │    │  )
     │    │  │
     │    │  Purpose: Rewrite user question considering chat history
     │    │
     │    ├─ STAGE 2: Document Retrieval
     │    │  │
     │    │  retrieve_docs = (
     │    │    question_rewriter
     │    │    | retriever
     │    │    | format_docs()  # Join with "\n\n"
     │    │  )
     │    │  │
     │    │  Purpose: Retrieve top-k relevant chunks from FAISS
     │    │
     │    └─ STAGE 3: Answer Generation
     │       │
     │       chain = (
     │         {
     │           "context": retrieve_docs,
     │           "input": itemgetter("input"),
     │           "chat_history": itemgetter("chat_history")
     │         }
     │         | qa_prompt
     │         | llm
     │         | StrOutputParser()
     │       )
     │       │
     │       Purpose: Generate answer using context + question + history
     │
     │ 2. invoke(question, chat_history=[])
     ▼
     │
     ├─── Execute LCEL Chain
     │    │
     │    Input: {
     │      "input": "What is attention mechanism?",
     │      "chat_history": []
     │    }
     │    │
     │    ├─ Stage 1: Rewrite question
     │    │  (No history, so question stays same)
     │    │
     │    ├─ Stage 2: Retrieve documents
     │    │  │
     │    │  ├─ Embed rewritten question
     │    │  ├─ FAISS similarity search (k=5)
     │    │  ├─ Return top-k chunks
     │    │  └─ Format as single text
     │    │
     │    └─ Stage 3: Generate answer
     │       │
     │       ├─ Combine: context + question + history
     │       ├─ Send to LLM via qa_prompt
     │       └─ Return: answer string
     │
     └─── Return answer
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESPONSE TO CLIENT                            │
│   {                                                              │
│     "answer": "Attention is a mechanism that...",               │
│     "session_id": session_id,                                   │
│     "k": k,                                                     │
│     "engine": "LCEL-RAG"                                        │
│   }                                                              │
└─────────────────────────────────────────────────────────────────┘

EXTERNAL CALLS:
  ├─ Google Generative AI Embeddings (question embedding)
  └─ Google Gemini / Groq LLM (answer generation)

DATA READ:
  ├─ faiss_index/{session_id}/index.faiss
  ├─ faiss_index/{session_id}/index.pkl
  └─ faiss_index/{session_id}/ingested_meta.json

KEY FEATURES:
  ✓ Context-aware question rewriting
  ✓ Vector similarity search
  ✓ RAG pattern (retrieval + generation)
  ✓ Chat history support (for multi-turn conversations)
```

---

## 🔗 Component Interaction Matrix

```
┌────────────────────┬────────────┬────────────┬─────────────┬───────────┐
│   Component        │  /analyze  │  /compare  │ /chat/index │/chat/query│
├────────────────────┼────────────┼────────────┼─────────────┼───────────┤
│ api/main.py        │     ✓      │     ✓      │      ✓      │     ✓     │
│ DocHandler         │     ✓      │            │             │           │
│ DocumentComparator │            │     ✓      │             │           │
│ ChatIngestor       │            │            │      ✓      │           │
│ FaissManager       │            │            │      ✓      │           │
│ DocumentAnalyzer   │     ✓      │            │             │           │
│ DocumentComparatorL│            │     ✓      │             │           │
│ ConversationalRAG  │            │            │             │     ✓     │
│ ModelLoader        │     ✓      │     ✓      │      ✓      │     ✓     │
│ PROMPT_REGISTRY    │     ✓      │     ✓      │             │     ✓     │
│ models.py          │     ✓      │     ✓      │             │           │
│ document_ops       │            │            │      ✓      │           │
│ file_io            │            │            │      ✓      │           │
│ custom_logger      │     ✓      │     ✓      │      ✓      │     ✓     │
│ custom_exception   │     ✓      │     ✓      │      ✓      │     ✓     │
│ Google Embeddings  │            │            │      ✓      │     ✓     │
│ LLM (Gemini/Groq)  │     ✓      │     ✓      │             │     ✓     │
│ FAISS Vectorstore  │            │            │      ✓      │     ✓     │
│ PyMuPDF (fitz)     │     ✓      │     ✓      │      ✓      │           │
└────────────────────┴────────────┴────────────┴─────────────┴───────────┘
```

---

## 📊 Detailed Cross-Component Flow

### ModelLoader → LLM/Embeddings Loading

```
┌─────────────────────────────────────────────────────────────────┐
│              utils/model_loader.py → ModelLoader                 │
└─────────────────────────────────────────────────────────────────┘
     │
     │ __init__()
     ├─── Check ENV variable
     │    ├─ IF "production" → Use ECS secrets
     │    └─ ELSE → load_dotenv() from .env
     │
     ├─── Initialize ApiKeyManager
     │    │
     │    ├─ Try parse API_KEYS env var as JSON:
     │    │  {
     │    │    "GROQ_API_KEY": "...",
     │    │    "GOOGLE_API_KEY": "..."
     │    │  }
     │    │
     │    ├─ Fallback: individual env vars
     │    │  ├─ GROQ_API_KEY
     │    │  └─ GOOGLE_API_KEY
     │    │
     │    └─ Validate all required keys present
     │
     ├─── Load config.yaml
     │    │
     │    ├─ utils/config_loader.load_config()
     │    └─ Parse YAML:
     │         {
     │           "embedding_model": {"model_name": "..."},
     │           "llm": {
     │             "google": {...},
     │             "groq": {...}
     │           }
     │         }
     │
     │ load_embeddings()
     ├─── Read: config["embedding_model"]["model_name"]
     ├─── Return: GoogleGenerativeAIEmbeddings(
     │      model=model_name,
     │      google_api_key=api_key_mgr.get("GOOGLE_API_KEY")
     │    )
     │
     │ load_llm()
     └─── Get LLM_PROVIDER env var (default: "google")
          │
          ├─ IF provider == "google":
          │  └─ ChatGoogleGenerativeAI(
          │       model=config["llm"]["google"]["model_name"],
          │       temperature=config["llm"]["google"]["temperature"],
          │       max_output_tokens=config["llm"]["google"]["max_output_tokens"]
          │     )
          │
          └─ IF provider == "groq":
             └─ ChatGroq(
                  model=config["llm"]["groq"]["model_name"],
                  temperature=config["llm"]["groq"]["temperature"]
                )
```

### Session Management & File Storage

```
┌─────────────────────────────────────────────────────────────────┐
│                    SESSION MANAGEMENT                            │
└─────────────────────────────────────────────────────────────────┘

Session ID Generation (utils/file_io.py):
  │
  └─ generate_session_id(prefix="session")
     │
     └─ f"{prefix}_{datetime}_{uuid4()[:8]}"
        Example: "session_20251207_184249_27161df9"


File Storage Patterns:

1. Document Analysis:
   data/document_analysis/{session_id}/{filename}.pdf
   
2. Document Comparison:
   data/document_compare/{session_id}/{filename}.pdf
   
3. Chat Document Storage:
   data/{session_id}/{filename}
   
4. FAISS Indices:
   faiss_index/{session_id}/
     ├─ index.faiss        # Vector index
     ├─ index.pkl          # Metadata
     └─ ingested_meta.json # Fingerprint tracking


Session Isolation Benefits:
  ✓ Multi-tenant support
  ✓ Parallel processing without conflicts
  ✓ Easy cleanup (delete session folder)
  ✓ Audit trail (session ID in logs)
```

### Prompt Flow & LLM Invocation

```
┌─────────────────────────────────────────────────────────────────┐
│                     PROMPT MANAGEMENT                            │
└─────────────────────────────────────────────────────────────────┘

prompt/prompt_library.py → PROMPT_REGISTRY:
  │
  ├─ "document_analysis"
  │  │
  │  ├─ System: "You are an expert document analyst..."
  │  ├─ Variables: {document_text, format_instructions}
  │  └─ Output: Structured JSON (Metadata schema)
  │
  ├─ "document_comparison"
  │  │
  │  ├─ System: "You are comparing documents..."
  │  ├─ Variables: {combined_docs, format_instruction}
  │  └─ Output: Structured JSON (List[ChangeFormat])
  │
  ├─ "contextualize_question"
  │  │
  │  ├─ System: "Reformulate question with chat history..."
  │  ├─ Variables: {input, chat_history}
  │  └─ Output: Reformulated question string
  │
  └─ "context_qa"
     │
     ├─ System: "Answer based on context..."
     ├─ Variables: {context, input, chat_history}
     └─ Output: Answer string


LLM Invocation Pattern (LCEL):
  │
  prompt | llm | parser
  │
  ├─ prompt: ChatPromptTemplate (fills variables)
  ├─ llm: ChatGoogleGenerativeAI or ChatGroq
  └─ parser: JsonOutputParser or StrOutputParser
     │
     └─ OutputFixingParser wrapper (for JSON repair)


Example Invocation:
  │
  chain = prompt | llm | fixing_parser
  response = chain.invoke({
    "document_text": extracted_text,
    "format_instructions": parser.get_format_instructions()
  })
  │
  └─ Returns: Pydantic model instance (type-safe)
```

---

## 🧪 Error Handling Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    ERROR HANDLING                                │
└─────────────────────────────────────────────────────────────────┘

Try-Catch Pattern at Every Layer:

api/main.py:
  │
  try:
    └─ Call business logic
  except HTTPException:
    └─ Re-raise (already formatted)
  except Exception as e:
    ├─ log.exception("Error message")
    └─ raise HTTPException(status_code=500, detail=str(e))


Business Logic (src/*):
  │
  try:
    └─ Perform operation
  except Exception as e:
    ├─ log.error("Error message", error=str(e))
    └─ raise DocumentPortalException("Error details", sys)


exception/custom_exception.py:
  │
  DocumentPortalException:
    ├─ Captures error message
    ├─ Captures sys module (for traceback)
    └─ Logged automatically


Logging Flow:
  │
  logger/custom_logger.py → GLOBAL_LOGGER
  │
  ├─ Structured logging with context:
  │  log.info("message", key1=val1, key2=val2)
  │
  ├─ Outputs to: logs/{date}.log
  │
  └─ Format: Timestamp | Level | Message | Context JSON
```

---

## 🎯 Key Takeaways

### 🔑 Design Highlights

1. **Modular Architecture**: Each feature is self-contained in src/ modules
2. **Lazy Loading**: Components initialize only when needed (e.g., RAG chain)
3. **Session Isolation**: Every request gets unique session ID for multi-tenancy
4. **Idempotent Operations**: FAISS Manager prevents duplicate ingestion via fingerprinting
5. **LCEL Pipelines**: Declarative chains (prompt | llm | parser) for readability
6. **Structured Outputs**: Pydantic models ensure type-safe LLM responses
7. **Centralized Configuration**: Single config.yaml for all model settings
8. **Comprehensive Logging**: Structured logs at every step for debugging
9. **Error Resilience**: OutputFixingParser auto-repairs malformed JSON from LLM

### 🚦 Request Flow Summary

```
HTTP Request
    ↓
FastAPI Route (api/main.py)
    ↓
Business Logic Module (src/*)
    ↓
Utilities (utils/*)
    ├→ ModelLoader → LLM/Embeddings
    ├→ document_ops → File handling
    └→ file_io → Session management
    ↓
External Services
    ├→ Google Gemini / Groq (LLM)
    ├→ Google Embeddings API
    └→ FAISS (Local vector search)
    ↓
Data Persistence
    ├→ File storage (data/)
    ├→ Vector indices (faiss_index/)
    └→ Logs (logs/)
    ↓
Response to Client (JSON)
```

---
