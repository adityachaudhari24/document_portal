# Document Portal - /analyze Endpoint - Simplified Overview

This is a high-level overview of the `/analyze` endpoint flow for quick understanding.

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI /analyze
    participant Storage as File Storage
    participant Extract as Text Extraction  
    participant Analysis as Document Analysis
    participant AI as LLM Processing

    Client->>API: POST /analyze (PDF file)
    
    API->>Storage: Save uploaded PDF
    Storage->>Storage: Create session directory
    Storage-->>API: File saved successfully
    
    API->>Extract: Extract text from PDF
    Extract->>Extract: Process each page
    Extract-->>API: Combined document text
    
    API->>Analysis: Initialize DocumentAnalyzer
    Analysis->>Analysis: Setup LLM chain & parsers
    Analysis-->>API: Analyzer ready
    
    API->>AI: Analyze document content
    Note over AI: Extract metadata:<br/>• Summary • Title • Author<br/>• Dates • Language • Sentiment
    AI-->>API: Structured analysis result
    
    API->>Client: JSON response with metadata

    Note over Client, AI: Error handling at each step<br/>with detailed logging
```

## Architecture Layers:

### **Layer 1: API Gateway**
- FastAPI framework handling HTTP requests
- Request validation and file upload processing
- Comprehensive error handling and logging

### **Layer 2: File Management** 
- Session-based file organization
- PDF validation and secure storage
- Document text extraction pipeline

### **Layer 3: AI Processing**
- LLM model management (Google Gemini/Groq)
- Structured prompt engineering
- JSON parsing with error correction

### **Layer 4: Response Processing**
- Metadata validation against Pydantic models
- JSON response formatting
- Client response delivery

## Key Design Patterns:

1. **Session Management**: Each request creates a unique session for file isolation
2. **Chain of Responsibility**: prompt → LLM → parser → validator pipeline
3. **Error Recovery**: OutputFixingParser corrects malformed LLM responses
4. **Configuration-Driven**: YAML-based model and prompt configuration
5. **Logging**: Comprehensive logging at each processing step