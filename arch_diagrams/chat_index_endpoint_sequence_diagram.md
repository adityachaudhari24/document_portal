# Chat Index Endpoint Sequence Diagram

## Overview
This sequence diagram shows the complete flow of the `/chat/index` endpoint, which handles document ingestion and FAISS vector index creation for chat functionality.

## Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as Client
    participant API as FastAPI Main
    participant Adapter as FastAPIFileAdapter
    participant ChatIngestor as ChatIngestor
    participant FileIO as FileIO Utils
    participant DocOps as Document Operations
    participant Loader as Document Loaders
    participant Splitter as Text Splitter
    participant ModelLoader as ModelLoader
    participant ApiKeyMgr as ApiKeyManager
    participant EmbeddingModel as Google Embeddings
    participant FaissManager as FaissManager
    participant VectorStore as FAISS Vector Store
    participant Logger as Global Logger

    %% 1. Initial Request
    Client->>+API: POST /chat/index
    Note over Client,API: files, session_id, use_session_dirs,<br/>chunk_size, chunk_overlap, k

    API->>Logger: Log incoming request
    
    %% 2. File Adaptation
    loop For each uploaded file
        API->>+Adapter: FastAPIFileAdapter(file)
        Adapter->>+Adapter: Set filename and buffer methods
        Adapter-->>-API: Wrapped file object
    end

    %% 3. ChatIngestor Initialization
    API->>+ChatIngestor: Initialize with config
    Note over ChatIngestor: temp_base, faiss_base, session_id, use_session_dirs
    
    ChatIngestor->>+ModelLoader: Initialize ModelLoader
    ModelLoader->>+ApiKeyMgr: Load API keys
    ApiKeyMgr->>ApiKeyMgr: Parse API_KEYS from env or individual keys
    ApiKeyMgr-->>-ModelLoader: API keys validated
    ModelLoader-->>-ChatIngestor: ModelLoader ready
    
    ChatIngestor->>ChatIngestor: Create session directories
    Note over ChatIngestor: Creates temp_dir and faiss_dir<br/>based on session_id
    ChatIngestor->>Logger: Log initialization
    ChatIngestor-->>-API: ChatIngestor ready

    %% 4. Build Retriever Process
    API->>+ChatIngestor: built_retriver(files, chunk_size, chunk_overlap, k)
    
    %% 4a. Save Files
    ChatIngestor->>+FileIO: save_uploaded_files(files, temp_dir)
    loop For each file
        FileIO->>FileIO: Generate safe filename with UUID
        FileIO->>FileIO: Validate file extension (.pdf, .docx, .txt)
        FileIO->>FileIO: Write file to session directory
        FileIO->>Logger: Log file saved
    end
    FileIO-->>-ChatIngestor: List of saved file paths

    %% 4b. Load Documents
    ChatIngestor->>+DocOps: load_documents(file_paths)
    loop For each file path
        DocOps->>DocOps: Determine file extension
        alt PDF file
            DocOps->>+Loader: PyPDFLoader(path)
            Loader->>Loader: Extract text from PDF pages
            Loader-->>-DocOps: Document objects
        else DOCX file
            DocOps->>+Loader: Docx2txtLoader(path)
            Loader->>Loader: Extract text from DOCX
            Loader-->>-DocOps: Document objects
        else TXT file
            DocOps->>+Loader: TextLoader(path)
            Loader->>Loader: Read text file with UTF-8
            Loader-->>-DocOps: Document objects
        end
    end
    DocOps->>Logger: Log documents loaded count
    DocOps-->>-ChatIngestor: List of Document objects

    %% 4c. Split Documents
    ChatIngestor->>+Splitter: RecursiveCharacterTextSplitter
    Note over Splitter: chunk_size=1000, chunk_overlap=200
    Splitter->>+Splitter: split_documents(documents)
    Splitter->>Splitter: Apply recursive splitting strategy
    Splitter-->>-ChatIngestor: List of text chunks
    ChatIngestor->>Logger: Log chunks created

    %% 4d. Initialize FAISS Manager
    ChatIngestor->>+FaissManager: Initialize with faiss_dir
    FaissManager->>FaissManager: Create index directory if needed
    FaissManager->>FaissManager: Load existing metadata if available
    FaissManager->>+ModelLoader: Load embeddings
    ModelLoader->>+EmbeddingModel: GoogleGenerativeAIEmbeddings
    Note over EmbeddingModel: Uses Google API key for embedding model
    EmbeddingModel-->>-ModelLoader: Embedding model instance
    ModelLoader-->>-FaissManager: Embeddings ready
    FaissManager-->>-ChatIngestor: FaissManager initialized

    %% 4e. Create/Load Vector Store
    ChatIngestor->>ChatIngestor: Extract texts and metadata from chunks
    ChatIngestor->>+FaissManager: load_or_create(texts, metadatas)
    
    alt FAISS index exists
        FaissManager->>+VectorStore: FAISS.load_local()
        Note over VectorStore: Load existing index.faiss and index.pkl
        VectorStore-->>-FaissManager: Existing FAISS instance
    else First time creation
        FaissManager->>+VectorStore: FAISS.from_texts()
        VectorStore->>EmbeddingModel: Generate embeddings for texts
        EmbeddingModel-->>VectorStore: Vector embeddings
        VectorStore->>VectorStore: Create FAISS index structure
        VectorStore->>VectorStore: Save index to disk
        VectorStore-->>-FaissManager: New FAISS instance
    end
    
    FaissManager-->>-ChatIngestor: Vector store ready

    %% 4f. Add Documents (Idempotent)
    ChatIngestor->>+FaissManager: add_documents(chunks)
    FaissManager->>FaissManager: Check fingerprints for duplicates
    FaissManager->>FaissManager: Filter out already processed documents
    alt New documents found
        FaissManager->>+VectorStore: add_documents(new_docs)
        VectorStore->>EmbeddingModel: Generate embeddings for new docs
        EmbeddingModel-->>VectorStore: New vector embeddings
        VectorStore->>VectorStore: Add to existing index
        VectorStore-->>-FaissManager: Documents added
        FaissManager->>VectorStore: save_local() to persist changes
        FaissManager->>FaissManager: Update metadata file
    end
    FaissManager->>Logger: Log documents added count
    FaissManager-->>-ChatIngestor: Number of new documents added

    %% 4g. Create Retriever
    ChatIngestor->>+VectorStore: as_retriever(search_type="similarity", k=k)
    VectorStore-->>-ChatIngestor: FAISS Retriever instance
    
    ChatIngestor->>Logger: Log successful index creation
    ChatIngestor-->>-API: Retriever created successfully

    %% 5. Return Response
    API->>Logger: Log successful completion
    API-->>-Client: JSON Response
    Note over Client,API: session_id, k, use_session_dirs

    %% Error Handling
    Note over API,ChatIngestor: All operations wrapped in try-catch<br/>with DocumentPortalException handling
    
```

## Component Responsibilities

### 1. FastAPI Main (`/chat/index`)
- **Input validation** and parameter extraction
- **File adaptation** using FastAPIFileAdapter
- **ChatIngestor orchestration**
- **Response formatting**
- **Error handling** and HTTP status management

### 2. FastAPIFileAdapter
- **Interface adaptation** between FastAPI UploadFile and internal file handling
- **Buffer management** for file reading
- **Filename extraction** and normalization

### 3. ChatIngestor
- **Session management** and directory structure creation
- **Document processing pipeline** orchestration
- **FAISS integration** and retriever creation
- **Configuration management** for chunking parameters

### 4. FileIO Utils
- **File persistence** to session directories
- **UUID-based naming** for uniqueness
- **Extension validation** for supported formats
- **Safe filename generation**

### 5. Document Operations & Loaders
- **Format-specific loading** (PDF, DOCX, TXT)
- **Text extraction** using appropriate libraries
- **Document object creation** with metadata
- **Error handling** for corrupted files

### 6. Text Splitter
- **Recursive character splitting** strategy
- **Chunk size optimization** for retrieval
- **Overlap management** for context preservation
- **Document structure maintenance**

### 7. ModelLoader & ApiKeyManager
- **Environment configuration** management
- **API key validation** and secure storage
- **Embedding model initialization**
- **Provider-specific configuration**

### 8. FaissManager
- **Vector store lifecycle** management
- **Idempotent document addition** using fingerprints
- **Metadata persistence** for tracking processed documents
- **Index serialization** and loading

### 9. FAISS Vector Store
- **Vector embedding storage** and indexing
- **Similarity search** capabilities
- **Persistent storage** to disk
- **Retriever interface** creation

## Key Features

1. **Session-based isolation** - Documents are stored in session-specific directories
2. **Idempotent operations** - Duplicate documents are automatically detected and skipped
3. **Multi-format support** - PDF, DOCX, and TXT files are supported
4. **Configurable chunking** - Text splitting parameters can be customized
5. **Persistent storage** - FAISS indices are saved to disk for reuse
6. **Comprehensive logging** - All operations are logged for debugging
7. **Error resilience** - Robust error handling with custom exceptions

## Performance Considerations

- **Incremental indexing** - Only new documents are processed and added
- **Efficient fingerprinting** - SHA256 hashing for duplicate detection
- **Session cleanup** - Old sessions can be cleaned up to manage storage
- **Lazy loading** - Models and indices are loaded only when needed