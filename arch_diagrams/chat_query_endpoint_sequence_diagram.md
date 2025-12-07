# Chat Query Endpoint Sequence Diagram

## Overview
This sequence diagram shows the complete flow of the `/chat/query` endpoint, which handles conversational RAG (Retrieval Augmented Generation) queries against previously indexed documents.

## Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as Client
    participant API as FastAPI Main
    participant ConvRAG as ConversationalRAG
    participant ModelLoader as ModelLoader
    participant ApiKeyMgr as ApiKeyManager
    participant LLM as LLM (Google/Groq)
    participant EmbeddingModel as Google Embeddings
    participant VectorStore as FAISS Vector Store
    participant Retriever as FAISS Retriever
    participant PromptRegistry as Prompt Registry
    participant QuestionRewriter as Question Rewriter Chain
    participant DocRetriever as Document Retriever Chain
    participant QAChain as QA Chain
    participant Logger as Global Logger

    %% 1. Initial Request
    Client->>+API: POST /chat/query
    Note over Client,API: question, session_id, use_session_dirs, k

    API->>Logger: Log incoming query request
    API->>API: Validate parameters (session_id required if use_session_dirs=True)
    
    %% 2. Index Directory Validation
    API->>API: Construct index_dir path
    Note over API: index_dir = FAISS_BASE/session_id if use_session_dirs
    API->>API: Check if index directory exists
    alt Index directory not found
        API-->>Client: HTTPException 404 - FAISS index not found
    end

    %% 3. ConversationalRAG Initialization
    API->>+ConvRAG: Initialize ConversationalRAG(session_id)
    
    ConvRAG->>+ModelLoader: Initialize ModelLoader
    ModelLoader->>+ApiKeyMgr: Load API keys
    ApiKeyMgr->>ApiKeyMgr: Parse API_KEYS from environment
    ApiKeyMgr-->>-ModelLoader: API keys validated
    ModelLoader-->>-ConvRAG: ModelLoader ready

    ConvRAG->>+ModelLoader: load_llm()
    ModelLoader->>ModelLoader: Get LLM provider from config
    alt Google LLM
        ModelLoader->>+LLM: ChatGoogleGenerativeAI(model, api_key, temperature)
        LLM-->>-ModelLoader: Google LLM instance
    else Groq LLM
        ModelLoader->>+LLM: ChatGroq(model, api_key, temperature)
        LLM-->>-ModelLoader: Groq LLM instance
    end
    ModelLoader-->>-ConvRAG: LLM loaded

    ConvRAG->>+PromptRegistry: Load prompts
    PromptRegistry->>PromptRegistry: Get CONTEXTUALIZE_QUESTION prompt
    PromptRegistry->>PromptRegistry: Get CONTEXT_QA prompt
    PromptRegistry-->>-ConvRAG: ChatPromptTemplate instances
    
    ConvRAG->>Logger: Log ConversationalRAG initialization
    ConvRAG-->>-API: ConversationalRAG ready

    %% 4. Load Retriever from FAISS
    API->>+ConvRAG: load_retriever_from_faiss(index_dir, k, index_name)
    
    ConvRAG->>+ModelLoader: load_embeddings()
    ModelLoader->>+EmbeddingModel: GoogleGenerativeAIEmbeddings
    EmbeddingModel-->>-ModelLoader: Embedding model instance
    ModelLoader-->>-ConvRAG: Embeddings ready

    ConvRAG->>+VectorStore: FAISS.load_local(index_path, embeddings, index_name)
    Note over VectorStore: Load existing index.faiss and index.pkl<br/>with dangerous deserialization allowed
    VectorStore-->>-ConvRAG: FAISS vectorstore loaded

    ConvRAG->>+VectorStore: as_retriever(search_type="similarity", search_kwargs={"k": k})
    VectorStore-->>-ConvRAG: FAISS retriever instance

    %% 5. Build LCEL Chain
    ConvRAG->>+ConvRAG: _build_lcel_chain()
    
    %% 5a. Question Rewriter Chain
    ConvRAG->>+QuestionRewriter: Build question rewriter chain
    Note over QuestionRewriter: {"input": itemgetter("input"),<br/>"chat_history": itemgetter("chat_history")}
    QuestionRewriter->>PromptRegistry: Use contextualize_prompt
    QuestionRewriter->>LLM: Connect to LLM
    QuestionRewriter->>QuestionRewriter: Add StrOutputParser
    QuestionRewriter-->>-ConvRAG: Question rewriter chain ready

    %% 5b. Document Retriever Chain  
    ConvRAG->>+DocRetriever: Build document retriever chain
    DocRetriever->>QuestionRewriter: Connect question rewriter
    DocRetriever->>Retriever: Connect FAISS retriever
    DocRetriever->>DocRetriever: Add document formatter
    DocRetriever-->>-ConvRAG: Document retriever chain ready

    %% 5c. QA Chain
    ConvRAG->>+QAChain: Build final QA chain
    Note over QAChain: {"context": retrieve_docs,<br/>"input": itemgetter("input"),<br/>"chat_history": itemgetter("chat_history")}
    QAChain->>PromptRegistry: Use qa_prompt
    QAChain->>LLM: Connect to LLM
    QAChain->>QAChain: Add StrOutputParser
    QAChain-->>-ConvRAG: Complete LCEL chain ready

    ConvRAG->>Logger: Log LCEL graph built successfully
    ConvRAG-->>-API: Retriever and chain loaded

    %% 6. Query Execution
    API->>+ConvRAG: invoke(question, chat_history=[])
    
    ConvRAG->>ConvRAG: Validate chain is initialized
    ConvRAG->>ConvRAG: Prepare payload {"input": question, "chat_history": []}

    %% 6a. Execute LCEL Pipeline
    ConvRAG->>+QAChain: chain.invoke(payload)
    
    %% Step 1: Question Contextualization
    QAChain->>+QuestionRewriter: Rewrite question with chat history
    QuestionRewriter->>PromptRegistry: Apply contextualize_question prompt
    QuestionRewriter->>LLM: Send prompt to LLM
    LLM-->>QuestionRewriter: Contextualized question
    QuestionRewriter-->>-QAChain: Standalone question

    %% Step 2: Document Retrieval
    QAChain->>+DocRetriever: Retrieve documents for rewritten question
    DocRetriever->>+Retriever: similarity_search(rewritten_question, k=k)
    Retriever->>+VectorStore: Search vector embeddings
    VectorStore->>EmbeddingModel: Generate query embedding
    EmbeddingModel-->>VectorStore: Query vector
    VectorStore->>VectorStore: Perform similarity search
    VectorStore-->>-Retriever: Top-k similar document chunks
    Retriever-->>-DocRetriever: Retrieved documents
    DocRetriever->>DocRetriever: Format documents (concatenate page_content)
    DocRetriever-->>-QAChain: Formatted context string

    %% Step 3: Answer Generation
    QAChain->>+QAChain: Build final prompt with context
    QAChain->>PromptRegistry: Apply context_qa prompt
    Note over QAChain: Combines context, original input, and chat_history
    QAChain->>+LLM: Send complete prompt to LLM
    LLM->>LLM: Generate answer based on retrieved context
    LLM-->>-QAChain: Generated answer
    QAChain-->>-ConvRAG: Final answer string

    ConvRAG->>Logger: Log successful chain invocation
    ConvRAG-->>-API: Answer generated

    %% 7. Return Response
    API->>Logger: Log successful completion
    API-->>-Client: JSON Response
    Note over Client,API: answer, session_id, k, engine="LCEL-RAG"

    %% Error Handling
    Note over API,ConvRAG: All operations wrapped in try-catch<br/>with DocumentPortalException handling
    
```

## Component Responsibilities

### 1. FastAPI Main (`/chat/query`)
- **Request validation** and parameter extraction
- **Index directory verification** - ensures FAISS index exists
- **ConversationalRAG orchestration**
- **Response formatting**
- **Error handling** and HTTP status management

### 2. ConversationalRAG
- **RAG pipeline orchestration** - manages the complete RAG flow
- **LCEL chain construction** - builds complex langchain chains
- **Session management** - handles conversation context
- **Component initialization** - coordinates all sub-components

### 3. ModelLoader & ApiKeyManager
- **LLM provider management** - supports Google and Groq LLMs
- **Embedding model loading** - initializes Google embeddings
- **API key management** - secure key handling and validation
- **Configuration loading** - reads model configurations

### 4. FAISS Vector Store & Retriever
- **Vector index loading** - loads pre-built FAISS indices
- **Similarity search** - finds relevant document chunks
- **Retriever interface** - provides langchain-compatible retrieval
- **Index deserialization** - loads persisted vector data

### 5. Prompt Registry & Management
- **Prompt template storage** - centralized prompt management
- **Template selection** - provides appropriate prompts for each task
- **Contextualization prompts** - rewrites questions with chat history
- **QA prompts** - generates answers from retrieved context

### 6. LCEL Chain Components

#### Question Rewriter Chain
- **Chat history integration** - incorporates previous conversation
- **Question contextualization** - creates standalone questions
- **LLM integration** - uses LLM for question rewriting

#### Document Retriever Chain
- **Query processing** - handles rewritten questions
- **Document search** - retrieves relevant chunks from FAISS
- **Content formatting** - prepares documents for LLM consumption

#### QA Chain
- **Context integration** - combines retrieved docs with user input
- **Answer generation** - produces final responses using LLM
- **Output parsing** - formats LLM responses appropriately

## Key Features

1. **Lazy Loading** - Components are loaded only when needed
2. **LCEL Pipeline** - Uses Langchain Expression Language for chain composition
3. **Conversation Context** - Supports chat history for contextual responses
4. **Multiple LLM Support** - Works with Google Gemini and Groq models
5. **Vector Search** - Efficient similarity search using FAISS
6. **Error Resilience** - Comprehensive error handling throughout
7. **Session Isolation** - Separate FAISS indices per session

## LCEL Pipeline Flow

The LCEL (Langchain Expression Language) pipeline consists of three main stages:

1. **Question Contextualization**:
   - Takes user input + chat history
   - Rewrites question to be standalone
   - Uses contextualize_question prompt template

2. **Document Retrieval**:
   - Uses rewritten question for search
   - Performs similarity search in FAISS
   - Formats retrieved documents

3. **Answer Generation**:
   - Combines context + original input + chat history
   - Uses context_qa prompt template
   - Generates final answer through LLM

## Performance Considerations

- **Pre-built Indices** - Uses existing FAISS indices for fast retrieval
- **Efficient Search** - Vector similarity search with configurable k
- **Chain Caching** - LCEL chains are built once and reused
- **Model Reuse** - LLM and embedding models are initialized once per session