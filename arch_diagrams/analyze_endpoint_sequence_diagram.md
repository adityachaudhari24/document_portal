# Document Portal - /analyze Endpoint Sequence Diagram

This diagram shows the complete flow of the `/analyze` endpoint including all components and their interactions.

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI as FastAPI App
    participant Logger as Global Logger
    participant DocHandler as DocHandler
    participant FileOps as File Operations
    participant PyMuPDF as PyMuPDF Library
    participant DocumentAnalyzer as DocumentAnalyzer
    participant ModelLoader as ModelLoader
    participant ApiKeyManager as ApiKeyManager
    participant ConfigLoader as Config Loader
    participant PromptLibrary as Prompt Library
    participant LLM as LLM (Google/Groq)
    participant JSONParser as JSON Parser
    participant FixingParser as Fixing Parser

    Note over Client, FixingParser: Document Analysis Flow - /analyze Endpoint

    %% 1. Client Request
    Client->>FastAPI: POST /analyze (UploadFile)
    FastAPI->>Logger: Log file received info

    %% 2. DocHandler Initialization & File Saving
    FastAPI->>DocHandler: new DocHandler()
    DocHandler->>DocHandler: generate_session_id()
    DocHandler->>DocHandler: create session directory
    DocHandler->>Logger: Log DocHandler initialization

    FastAPI->>DocHandler: save_pdf(FastAPIFileAdapter(file))
    DocHandler->>DocHandler: validate file extension (.pdf)
    DocHandler->>FileOps: write file to session directory
    DocHandler->>Logger: Log PDF saved successfully
    DocHandler-->>FastAPI: return saved_path

    %% 3. PDF Text Extraction
    FastAPI->>FileOps: read_pdf_via_handler(dh, saved_path)
    FileOps->>DocHandler: call read_pdf(path)
    DocHandler->>PyMuPDF: fitz.open(pdf_path)
    
    loop For each page in PDF
        PyMuPDF->>PyMuPDF: load_page(page_num)
        PyMuPDF->>PyMuPDF: page.get_text()
        PyMuPDF->>DocHandler: return page text
    end
    
    DocHandler->>DocHandler: combine all pages with headers
    DocHandler->>Logger: Log PDF read successfully
    DocHandler-->>FileOps: return combined text
    FileOps-->>FastAPI: return document text

    %% 4. DocumentAnalyzer Initialization
    FastAPI->>DocumentAnalyzer: new DocumentAnalyzer()
    
    DocumentAnalyzer->>ModelLoader: new ModelLoader()
    ModelLoader->>ConfigLoader: load_config()
    ConfigLoader->>ConfigLoader: read config.yaml
    ConfigLoader-->>ModelLoader: return config dict
    
    ModelLoader->>ApiKeyManager: new ApiKeyManager()
    ApiKeyManager->>ApiKeyManager: parse API_KEYS from env
    ApiKeyManager->>ApiKeyManager: validate required keys
    ApiKeyManager->>Logger: Log API keys loaded
    ApiKeyManager-->>ModelLoader: API keys ready
    
    ModelLoader->>LLM: initialize LLM (Google/Groq)
    LLM-->>ModelLoader: LLM instance
    ModelLoader-->>DocumentAnalyzer: return llm instance

    %% 5. Parser Setup
    DocumentAnalyzer->>JSONParser: new JsonOutputParser(Metadata)
    JSONParser-->>DocumentAnalyzer: parser instance
    DocumentAnalyzer->>FixingParser: OutputFixingParser.from_llm(parser, llm)
    FixingParser-->>DocumentAnalyzer: fixing parser instance

    %% 6. Prompt Setup
    DocumentAnalyzer->>PromptLibrary: PROMPT_REGISTRY["document_analysis"]
    PromptLibrary-->>DocumentAnalyzer: document_analysis_prompt

    DocumentAnalyzer->>Logger: Log DocumentAnalyzer initialized
    DocumentAnalyzer-->>FastAPI: analyzer instance

    %% 7. Document Analysis Chain Execution
    FastAPI->>DocumentAnalyzer: analyze_document(text)
    DocumentAnalyzer->>DocumentAnalyzer: create chain (prompt | llm | fixing_parser)
    DocumentAnalyzer->>Logger: Log analysis chain initialized

    DocumentAnalyzer->>JSONParser: get_format_instructions()
    JSONParser-->>DocumentAnalyzer: format instructions

    DocumentAnalyzer->>LLM: chain.invoke({format_instructions, document_text})
    
    Note over LLM: LLM processes document text and extracts:<br/>- Summary<br/>- Title<br/>- Author<br/>- Dates<br/>- Publisher<br/>- Language<br/>- Page Count<br/>- Sentiment Tone

    LLM-->>FixingParser: raw LLM response
    FixingParser->>FixingParser: validate and fix JSON format
    FixingParser-->>DocumentAnalyzer: structured metadata (dict)

    DocumentAnalyzer->>Logger: Log metadata extraction successful
    DocumentAnalyzer-->>FastAPI: return analysis result

    %% 8. Response
    FastAPI->>Logger: Log document analysis complete
    FastAPI->>Client: JSONResponse(analysis_result)

    %% Error Handling
    Note over FastAPI, DocumentAnalyzer: Error Handling at each level
    alt Any Exception Occurs
        FastAPI->>Logger: Log exception details
        FastAPI->>Client: HTTPException(500, error_details)
    end
```

## Key Components and Their Roles:

### 1. **FastAPI App**
- Handles HTTP request/response
- Orchestrates the entire flow
- Error handling and logging

### 2. **DocHandler**
- Manages file storage with session-based organization
- Creates unique session directories
- Validates PDF files and saves them securely

### 3. **File Operations & PyMuPDF**
- Extracts text from PDF files page by page
- Handles different document formats
- Combines text with page headers for better context

### 4. **DocumentAnalyzer**
- Main analysis orchestrator
- Sets up the analysis chain (prompt → LLM → parser)
- Manages the complete analysis workflow

### 5. **ModelLoader & Configuration**
- Loads LLM models (Google Gemini or Groq)
- Manages API keys securely
- Loads configuration from YAML files

### 6. **LLM Processing Chain**
- Uses structured prompts for consistent analysis
- Extracts metadata in predefined JSON format
- Includes error correction via OutputFixingParser

### 7. **Parsing & Validation**
- JSONParser ensures proper structure
- FixingParser corrects malformed JSON responses
- Maps to Pydantic models for type safety

## Data Flow:
1. **File Upload** → Session-based storage
2. **Text Extraction** → Page-by-page PDF processing
3. **Analysis Setup** → Model and parser initialization
4. **LLM Analysis** → Structured metadata extraction
5. **Response** → JSON-formatted analysis results