# Document Compare Endpoint - Sequence Diagram

## Overview
This sequence diagram illustrates the complete flow of the `/compare` endpoint in the Document Portal API, showing interactions between all components involved in document comparison.

## Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI as FastAPI Server
    participant Logger as Global Logger
    participant FastAPIAdapter as FastAPIFileAdapter
    participant DC as DocumentComparator
    participant FileSystem as File System
    participant PyMuPDF as PyMuPDF (fitz)
    participant DCLLM as DocumentComparatorLLM
    participant ModelLoader as ModelLoader
    participant LLM as Language Model
    participant PromptRegistry as Prompt Registry
    participant JsonParser as JSON Output Parser
    participant Pandas as Pandas DataFrame

    %% Request Phase
    Client->>+FastAPI: POST /compare
    Note over Client,FastAPI: Files: reference.pdf, actual.pdf
    FastAPI->>Logger: Log comparison request
    Logger-->>FastAPI: Request logged

    %% File Adaptation Phase
    FastAPI->>+FastAPIAdapter: FastAPIFileAdapter(reference)
    FastAPIAdapter-->>-FastAPI: Adapted reference file
    FastAPI->>+FastAPIAdapter: FastAPIFileAdapter(actual)
    FastAPIAdapter-->>-FastAPI: Adapted actual file

    %% Document Comparator Initialization
    FastAPI->>+DC: DocumentComparator()
    DC->>DC: Generate session_id
    DC->>FileSystem: Create session directory
    FileSystem-->>DC: Directory created
    DC-->>-FastAPI: DocumentComparator instance

    %% File Saving Phase
    FastAPI->>+DC: save_uploaded_files(reference, actual)
    DC->>DC: Validate PDF extensions
    alt Valid PDF files
        DC->>+FileSystem: Save reference.pdf
        FileSystem-->>-DC: Reference saved
        DC->>+FileSystem: Save actual.pdf
        FileSystem-->>-DC: Actual saved
        DC->>Logger: Log files saved successfully
        Logger-->>DC: Files saved logged
        DC-->>-FastAPI: (ref_path, act_path)
    else Invalid file type
        DC-->>FastAPI: ValueError: Only PDF files allowed
        FastAPI-->>Client: HTTPException 500
    end

    %% Document Combination Phase
    FastAPI->>+DC: combine_documents()
    DC->>FileSystem: List PDF files in session directory
    FileSystem-->>DC: List of PDF files
    
    loop For each PDF file
        DC->>+DC: read_pdf(pdf_path)
        DC->>+PyMuPDF: fitz.open(pdf_path)
        PyMuPDF-->>-DC: Document object
        
        alt PDF is encrypted
            DC-->>DC: ValueError: PDF is encrypted
        else PDF is readable
            loop For each page
                DC->>PyMuPDF: page.get_text()
                PyMuPDF-->>DC: Page text content
                DC->>DC: Format as "--- Page N --- content"
            end
        end
        DC->>Logger: Log PDF read successfully
        Logger-->>DC: PDF read logged
        DC-->>-DC: Combined page text
    end
    
    DC->>DC: Join all document texts
    DC->>Logger: Log documents combined
    Logger-->>DC: Combination logged
    DC-->>-FastAPI: combined_text

    %% LLM Comparison Phase
    FastAPI->>+DCLLM: DocumentComparatorLLM()
    DCLLM->>+ModelLoader: ModelLoader()
    ModelLoader-->>-DCLLM: Model loader instance
    DCLLM->>+ModelLoader: load_llm()
    ModelLoader-->>-DCLLM: LLM instance
    DCLLM->>+JsonParser: JsonOutputParser(SummaryResponse)
    JsonParser-->>-DCLLM: Parser instance
    DCLLM->>+PromptRegistry: PROMPT_REGISTRY["document_comparison"]
    PromptRegistry-->>-DCLLM: Comparison prompt template
    DCLLM->>DCLLM: Create LLM chain (prompt | llm | parser)
    DCLLM->>Logger: Log DocumentComparatorLLM initialized
    Logger-->>DCLLM: Initialization logged
    DCLLM-->>-FastAPI: DocumentComparatorLLM instance

    FastAPI->>+DCLLM: compare_documents(combined_text)
    DCLLM->>+JsonParser: get_format_instructions()
    JsonParser-->>-DCLLM: Format instructions
    DCLLM->>DCLLM: Prepare inputs (combined_docs, format_instructions)
    DCLLM->>Logger: Log LLM chain invocation
    Logger-->>DCLLM: Invocation logged

    %% LLM Chain Execution
    DCLLM->>+LLM: Chain.invoke(inputs)
    Note over LLM: Prompt: "Compare content in two PDFs,<br/>identify differences page-wise,<br/>note page numbers"
    LLM->>LLM: Process documents and generate comparison
    LLM-->>-DCLLM: JSON response with page-wise changes

    DCLLM->>Logger: Log chain invoked successfully
    Logger-->>DCLLM: Success logged
    
    %% Response Formatting
    DCLLM->>+DCLLM: _format_response(response_parsed)
    DCLLM->>+Pandas: pd.DataFrame(response_parsed)
    Pandas-->>-DCLLM: DataFrame with comparison results
    DCLLM-->>-DCLLM: Formatted DataFrame
    DCLLM-->>-FastAPI: DataFrame with comparison results

    %% Final Response
    FastAPI->>Pandas: df.to_dict(orient="records")
    Pandas-->>FastAPI: List of comparison records
    FastAPI->>Logger: Log comparison completed
    Logger-->>FastAPI: Completion logged
    FastAPI-->>-Client: JSON Response
    Note over FastAPI,Client: {"rows": [...], "session_id": "..."}

    %% Error Handling Paths
    alt Any exception occurs
        FastAPI->>Logger: Log exception details
        Logger-->>FastAPI: Exception logged
        FastAPI-->>Client: HTTPException 500
    end
```

## Component Responsibilities

### 1. FastAPI Server
- **Primary Role**: HTTP request/response handling and orchestration
- **Key Functions**: 
  - Route handling for `/compare` endpoint
  - File validation and adapter creation
  - Error handling and HTTP response formatting

### 2. FastAPIFileAdapter
- **Primary Role**: Adapt FastAPI UploadFile to internal file interface
- **Key Functions**:
  - Provide `.name` attribute from filename
  - Implement `.getbuffer()` method for file content access

### 3. DocumentComparator
- **Primary Role**: File management and document processing
- **Key Functions**:
  - Session-based file storage management
  - PDF validation and saving
  - Document reading using PyMuPDF
  - Text combination from multiple documents

### 4. DocumentComparatorLLM
- **Primary Role**: AI-powered document comparison
- **Key Functions**:
  - LLM chain initialization and management
  - Document comparison using language models
  - JSON response parsing and validation
  - DataFrame formatting for API response

### 5. Supporting Components
- **ModelLoader**: LLM and embeddings management
- **Logger**: Comprehensive logging throughout the flow
- **PyMuPDF**: PDF processing and text extraction
- **JsonOutputParser**: Response structure validation
- **Pandas**: Data formatting and manipulation

## Data Flow Summary

1. **Input**: Two PDF files (reference and actual)
2. **Processing**: 
   - File adaptation and validation
   - Session-based storage
   - Text extraction from PDFs
   - AI-powered comparison analysis
3. **Output**: Structured comparison results with page-wise differences

## Error Handling

The system includes comprehensive error handling at each level:
- File validation (PDF format, encryption status)
- Storage operations (directory creation, file saving)
- PDF processing (corruption, access issues)
- LLM operations (API failures, parsing errors)
- Response formatting (data structure validation)

All errors are logged and converted to appropriate HTTP status codes for client consumption.