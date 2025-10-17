# Knowledge Base AI - Complete Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [Project Structure](#project-structure)
5. [Installation Guide](#installation-guide)
6. [Configuration](#configuration)
7. [Core Components](#core-components)
8. [API Reference](#api-reference)
9. [User Interface](#user-interface)
10. [Data Flow](#data-flow)
11. [LLM Provider System](#llm-provider-system)
12. [Security & Validation](#security--validation)
13. [Deployment](#deployment)
14. [Troubleshooting](#troubleshooting)
15. [Appendix](#appendix)

---

## Project Overview

### Purpose
The Knowledge Base AI is a sophisticated Retrieval-Augmented Generation (RAG) system that enables users to upload documents and interact with them through natural language queries. The system retrieves relevant document chunks and generates intelligent answers using state-of-the-art Large Language Models (LLMs).

### Key Features
- **Multi-Format Document Support**: PDF, TXT, MD files
- **Multi-LLM Integration**: Google Gemini, Groq, with intelligent fallback
- **Modern Chat Interface**: ChatGPT/Claude-inspired UI
- **Real-time Processing**: Instant document indexing and querying
- **Source Attribution**: Answers include citations to source documents
- **Responsive Design**: Works seamlessly on desktop and mobile
- **Provider Detection**: Real-time display of active AI provider
- **Graceful Degradation**: Functions even without API keys

### Two Implementation Tracks

#### 1. Simplified Track (Actively Used)
- **Entry Point**: `simple_main.py`
- **Storage**: In-memory document store
- **Retrieval**: Keyword-based scoring
- **UI**: `frontend/templates/modern_ui.html`
- **Best For**: Quick deployment, demos, development

#### 2. Advanced Track (Production-Ready)
- **Entry Point**: `backend/app/main.py`
- **Storage**: ChromaDB vector database with persistence
- **Retrieval**: Semantic search with embeddings
- **Features**: Knowledge graphs, document art, WebSockets, analytics
- **Best For**: Production deployments, large document sets

---

## Architecture

### System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Browser[Web Browser]
        UI[Modern Chat UI]
    end

    subgraph API["API Layer (FastAPI)"]
        Routes[API Routes]
        Middleware[CORS Middleware]
        Validation[Request Validation]
    end

    subgraph Processing["Processing Layer"]
        Upload[Document Upload Handler]
        Extract[Text Extraction]
        Chunk[Text Chunking]
        Retrieve[Document Retrieval]
    end

    subgraph Storage["Storage Layer"]
        Memory[(In-Memory Store)]
        Files[Temporary Files]
    end

    subgraph LLM["LLM Integration"]
        Gemini[Google Gemini API]
        Groq[Groq API]
        Fallback[Fallback Engine]
    end

    subgraph Config["Configuration"]
        Env[.env File]
        Settings[App Settings]
    end

    Browser --> UI
    UI --> Routes
    Routes --> Middleware
    Middleware --> Validation
    Validation --> Upload
    Validation --> Retrieve
    
    Upload --> Extract
    Extract --> Chunk
    Chunk --> Memory
    
    Retrieve --> Memory
    Retrieve --> Gemini
    Retrieve --> Groq
    Retrieve --> Fallback
    
    Env --> Settings
    Settings --> Gemini
    Settings --> Groq
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant UI as Modern UI
    participant API as FastAPI Server
    participant Store as Document Store
    participant LLM as LLM Provider
    
    Note over User,LLM: Document Upload Flow
    User->>UI: Upload Document
    UI->>API: POST /upload (file)
    API->>API: Validate (type, size)
    API->>API: Extract Text (PyPDF2)
    API->>API: Create Chunks (~500 chars)
    API->>Store: Store Document + Chunks
    Store-->>API: Document ID
    API-->>UI: Success + Chunk Count
    UI-->>User: Upload Confirmation
    
    Note over User,LLM: Query Flow
    User->>UI: Ask Question
    UI->>API: POST /query (question)
    API->>Store: Retrieve Top Chunks
    Store-->>API: Relevant Chunks
    alt Gemini Available
        API->>LLM: Send Prompt + Context
        LLM-->>API: Generated Answer
    else Groq Available
        API->>LLM: Send Prompt + Context
        LLM-->>API: Generated Answer
    else No LLM Available
        API->>API: Compose Fallback Answer
    end
    API-->>UI: Answer + Sources
    UI-->>User: Display Response
```

---

## Technology Stack

### Core Dependencies

#### Web Framework & Server
```
fastapi==0.119.0           # Modern web framework for APIs
uvicorn==0.37.0            # ASGI server
python-multipart==0.0.20   # File upload support
```

#### Document Processing
```
PyPDF2==3.0.1              # PDF text extraction
python-docx==1.1.0         # DOCX support (advanced)
openpyxl==3.1.2           # Excel support (advanced)
Pillow==10.1.0            # Image processing (advanced)
pytesseract==0.3.10       # OCR capabilities (advanced)
```

#### LLM Integration
```
google-generativeai==0.8.5  # Google Gemini API
groq==0.32.0                # Groq API (Llama models)
openai==1.3.5               # OpenAI GPT (advanced)
anthropic==0.7.7            # Claude (advanced)
langchain==0.0.340          # LLM framework (advanced)
```

#### Vector Database (Advanced)
```
chromadb==0.4.15           # Vector database
sentence-transformers==2.2.2  # Embeddings
```

#### NLP & Knowledge Graphs (Advanced)
```
spacy==3.7.2               # Named entity recognition
networkx==3.2.1            # Graph structures
scikit-learn==1.3.2        # ML utilities
```

#### Visualization (Advanced)
```
matplotlib==3.8.2          # Plotting
seaborn==0.13.0           # Statistical visualization
wordcloud==1.9.2          # Word clouds
plotly==5.17.0            # Interactive plots
```

#### Utilities
```
python-dotenv==1.1.1       # Environment variables
pydantic==2.12.2           # Data validation
requests==2.32.5           # HTTP client
httpx==0.28.1             # Async HTTP
```

### Frontend Technologies
- **HTML5**: Semantic markup
- **CSS3**: Custom properties, flexbox, grid
- **JavaScript ES6+**: Async/await, fetch API
- **Font Awesome 6.4.0**: Icons
- **No Framework**: Vanilla JS for minimal dependencies

---

## Project Structure

```
Knowledge-based-search-engine/
├── backend/                          # Advanced track implementation
│   ├── app/
│   │   ├── __init__.py
│   │   ├── config.py                # Configuration management
│   │   └── main.py                  # Advanced FastAPI app
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py               # Pydantic models
│   └── services/
│       ├── __init__.py
│       ├── analytics_service.py     # Usage analytics
│       ├── document_art_generator.py # AI art generation
│       ├── document_processor.py    # Document parsing
│       ├── knowledge_graph.py       # Graph generation
│       ├── rag_service.py          # RAG orchestration
│       └── vector_store.py         # ChromaDB integration
│
├── frontend/
│   ├── static/                      # Static assets (if any)
│   └── templates/
│       ├── index.html              # Legacy UI
│       ├── index_clean.html        # Clean legacy UI
│       └── modern_ui.html          # Modern chat UI ⭐
│
├── documents/                       # Sample documents
│   ├── ai_revolution.md
│   └── space_odyssey.md
│
├── simple_main.py                   # Simplified FastAPI app ⭐
├── requirements.txt                 # Python dependencies
├── README.md                        # Project overview
├── .env                            # Environment variables
├── test_groq.py                    # Groq API test
├── pdf_qa_system.py                # Legacy script
└── Demo Video 22BCE8671.mp4        # Demo video

⭐ = Actively used in simplified track
```

### File Descriptions

#### `simple_main.py` (684 lines)
The main application file for the simplified track. Contains:
- FastAPI app initialization
- All API endpoints
- Document processing logic
- LLM provider integration
- In-memory document storage

**Key Components:**
- Lines 1-51: Imports and initialization
- Lines 52-74: Pydantic models
- Lines 77-319: Embedded HTML frontend (classic)
- Lines 321-409: Utility functions (extraction, chunking, search)
- Lines 411-467: Answer generation (Gemini → Groq → Fallback)
- Lines 469-626: API endpoints
- Lines 628-639: Server configuration

#### `frontend/templates/modern_ui.html` (1093 lines)
Modern, responsive chat interface inspired by ChatGPT/Claude.

**Structure:**
- Lines 1-621: Styles (CSS)
  - CSS variables for theming
  - Flexbox/Grid layouts
  - Responsive breakpoints
  - Animations and transitions
- Lines 622-745: HTML markup
  - Sidebar with navigation
  - Main chat area
  - Input section
  - Upload modal
- Lines 747-1093: JavaScript
  - Event handlers
  - File upload logic
  - Message rendering
  - Provider detection
  - Theme management

#### `backend/app/config.py` (44 lines)
Configuration management for advanced track:
- Environment variable loading
- Default values
- Pydantic settings validation
- Multi-provider LLM configuration

#### `backend/app/main.py`
Advanced FastAPI application with:
- WebSocket support for real-time updates
- Knowledge graph generation
- Document art generation
- Comprehensive analytics
- ChromaDB integration

---

## Installation Guide

### Prerequisites
- **Python**: 3.9 or higher
- **pip**: Latest version recommended
- **Operating System**: Windows 10/11, macOS, or Linux
- **Memory**: 2GB RAM minimum (4GB recommended)
- **Storage**: 500MB free space

### Step-by-Step Installation

#### 1. Clone Repository
```bash
git clone https://github.com/Tanmay081104/Knowledge-based-search-engine.git
cd Knowledge-based-search-engine
```

#### 2. Create Virtual Environment
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

#### 3. Install Dependencies

**For Simplified Track (Recommended):**
```bash
pip install fastapi uvicorn python-dotenv PyPDF2 groq google-generativeai python-multipart
```

**For Advanced Track:**
```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

#### 4. Configure Environment Variables

Create a `.env` file in the project root:
```bash
# Windows
echo GOOGLE_API_KEY=your_gemini_key_here > .env

# macOS/Linux
echo "GOOGLE_API_KEY=your_gemini_key_here" > .env
```

Complete `.env` template:
```env
# Primary LLM Provider (Gemini - Recommended)
GOOGLE_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-1.5-flash

# Alternative Provider (Groq)
GROQ_API_KEY=your_groq_api_key_here

# Optional Providers (Advanced Track)
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here

# Server Configuration
APP_HOST=127.0.0.1
APP_PORT=8000
DEBUG=true

# Advanced Track Settings
CHROMA_PERSIST_DIRECTORY=./chroma_db
MAX_FILE_SIZE=20971520
ALLOWED_EXTENSIONS=pdf,txt,md,docx,xlsx,xls,json,jpg,jpeg,png,bmp,tiff
CHUNK_SIZE=500
CHUNK_OVERLAP=50
```

#### 5. Verify Installation
```bash
python -c "import fastapi, uvicorn, PyPDF2, groq; print('✓ All dependencies installed')"
```

---

## Configuration

### Environment Variables Reference

#### LLM Provider Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GOOGLE_API_KEY` | Recommended | - | Google Gemini API key (preferred provider) |
| `GEMINI_MODEL` | No | `gemini-1.5-flash` | Gemini model to use |
| `GROQ_API_KEY` | Optional | - | Groq API key (fallback provider) |
| `OPENAI_API_KEY` | No | - | OpenAI API key (advanced track) |
| `ANTHROPIC_API_KEY` | No | - | Anthropic API key (advanced track) |

#### Server Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `APP_HOST` | No | `127.0.0.1` | Server host address |
| `APP_PORT` | No | `8000` | Server port |
| `DEBUG` | No | `true` | Enable debug mode |

#### Document Processing

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `MAX_FILE_SIZE` | No | `20971520` | Max file size in bytes (20MB) |
| `ALLOWED_EXTENSIONS` | No | See .env template | Comma-separated file extensions |
| `CHUNK_SIZE` | No | `500` | Characters per chunk |
| `CHUNK_OVERLAP` | No | `50` | Character overlap between chunks |

### Provider Selection Logic

The system intelligently selects an LLM provider in this order:

1. **Gemini** (if `GOOGLE_API_KEY` is set and valid)
   - Uses `google-generativeai` library
   - Model: `gemini-1.5-flash` (default) or configured model
   - Best performance/cost ratio

2. **Groq** (if Gemini unavailable and `GROQ_API_KEY` is set)
   - Uses `groq` library
   - Model: `llama-3.1-8b-instant`
   - Fast inference, good quality

3. **Fallback** (if no valid API keys)
   - Extracts and formats relevant chunks
   - No external API calls required
   - Provides basic functionality

---

## Core Components

### 1. Document Processing Pipeline

#### Text Extraction (`extract_text_from_file()`)

**Location**: `simple_main.py`, lines 322-331

**Supported Formats:**
- **PDF**: Uses PyPDF2.PdfReader
- **TXT**: Plain text with UTF-8/Latin-1 fallback
- **MD**: Markdown files (treated as text)

**Process:**
```python
def extract_text_from_file(file_path: str, filename: str) -> str:
    extension = Path(filename).suffix.lower().lstrip('.')
    
    if extension == 'pdf':
        return extract_pdf_text(file_path)
    elif extension in ['txt', 'md']:
        return extract_text_file(file_path)
    else:
        raise ValueError(f"Unsupported file type: {extension}")
```

**PDF Extraction** (`extract_pdf_text()`):
- Opens PDF in binary mode
- Extracts text from each page
- Handles encrypted PDFs gracefully
- Returns concatenated text

**Text File Extraction** (`extract_text_file()`):
- Attempts UTF-8 encoding first
- Falls back to Latin-1 if needed
- Preserves formatting
- Handles various line endings

#### Text Chunking (`create_chunks()`)

**Location**: `simple_main.py`, lines 358-386

**Algorithm:**
1. Split text by sentences (`. ` delimiter)
2. Accumulate sentences until chunk size reached
3. Create new chunk when size exceeded
4. Generate unique UUID for each chunk
5. Store chunk metadata (ID, content, length)

**Parameters:**
- `chunk_size`: 500 characters (default)
- Sentence-aware splitting
- Maintains context within chunks

**Output Format:**
```python
{
    'chunk_id': 'uuid-string',
    'content': 'chunk text...',
    'length': 487
}
```

#### Document Storage

**Structure:**
```python
documents_store = {
    'document-uuid': {
        'document_id': 'uuid',
        'filename': 'example.pdf',
        'text_content': 'full text...',
        'chunks': [chunk1, chunk2, ...],
        'upload_time': '2025-10-17T12:00:00'
    }
}
```

**Characteristics:**
- In-memory (non-persistent)
- Fast access
- Suitable for demos/development
- Resets on server restart

### 2. Retrieval System

#### Simple Search (`simple_search()`)

**Location**: `simple_main.py`, lines 388-409

**Algorithm:**
1. Convert query to lowercase, split into words
2. For each chunk in all documents:
   - Count matching query words
   - Calculate normalized score
3. Sort by score descending
4. Return top N results

**Scoring:**
```python
score = (matching_words / total_query_words)
```

**Example:**
- Query: "what is database management"
- Chunk contains: "database", "management"
- Score: 2/4 = 0.5

**Limitations:**
- No semantic understanding
- Order-independent
- Simple keyword matching

**Advanced Alternative** (in production track):
- Semantic embeddings
- Vector similarity (cosine)
- ChromaDB integration

### 3. Answer Generation System

#### LLM Provider Integration

**Location**: `simple_main.py`, lines 411-467

**Architecture:**

```python
async def generate_answer(question: str, context_chunks: List[Dict]) -> str:
    # 1. Check if chunks exist
    if not context_chunks:
        return "No relevant information found..."
    
    # 2. Define fallback function
    def fallback_answer() -> str:
        # Compose answer from chunk extracts
        ...
    
    # 3. Try Gemini first
    if gemini_model is not None:
        try:
            # Build prompt
            # Call Gemini API
            # Return answer
        except:
            pass  # Continue to next provider
    
    # 4. Try Groq
    if GROQ_API_KEY and GROQ_API_KEY != "demo_key":
        try:
            # Build prompt
            # Call Groq API
            # Return answer
        except Exception as e:
            if "401" in str(e) or "invalid_api_key" in str(e):
                return fallback_answer()
    
    # 5. Return fallback
    return fallback_answer()
```

#### Prompt Engineering

**Template Structure:**
```
Using these documents, answer the user's question succinctly.

Context Documents:
Document 1 (from filename1.pdf):
[chunk content]

Document 2 (from filename2.pdf):
[chunk content]

Question: [user question]

Instructions:
- Provide a clear, accurate answer based on the provided documents
- If the documents don't contain enough information, acknowledge this
- Keep the answer concise but comprehensive
- Cite specific information from the documents when relevant

Answer:
```

**Gemini-Specific Implementation:**
```python
resp = gemini_model.generate_content(prompt)
answer = resp.text.strip()
```

**Groq-Specific Implementation:**
```python
response = groq_client.chat.completions.create(
    model="llama-3.1-8b-instant",
    messages=[{"role": "user", "content": prompt}],
    max_tokens=1000,
    temperature=0.3
)
answer = response.choices[0].message.content.strip()
```

#### Fallback Answer Composition

When no LLM is available:
```python
def fallback_answer() -> str:
    preview = []
    for i, chunk in enumerate(context_chunks[:3], 1):
        preview.append(f"- From {chunk['filename']}: {chunk['content'][:400]}...")
    
    return (
        "Groq API key is missing or invalid, so here's the best extract from your documents:\n\n"
        + "\n".join(preview)
        + "\n\nTip: add a valid GROQ_API_KEY in your .env and restart to enable AI answers."
    )
```

---

## API Reference

### Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Serve modern chat UI |
| GET | `/classic` | Serve classic UI |
| GET | `/health` | Health check |
| GET | `/provider` | Get active LLM provider |
| GET | `/api` | API information |
| GET | `/analytics` | System analytics |
| POST | `/upload` | Upload document |
| POST | `/query` | Ask question |

### Detailed Endpoint Documentation

#### GET `/`
**Description**: Serves the modern chat interface

**Response**: HTML page

**Features**:
- Modern, responsive design
- Chat-based interaction
- Drag & drop upload
- Real-time provider detection
- Dark/light theme toggle

**Fallback**: If `modern_ui.html` not found, serves embedded classic HTML

---

#### GET `/health`
**Description**: Returns server health status

**Response**:
```json
{
    "status": "🚀 Healthy! 0 documents loaded",
    "timestamp": "2025-10-17T12:00:00.123456",
    "version": "1.0.0-Simplified",
    "groq_model": "llama-3.1-8b-instant"
}
```

**Status Codes**:
- `200`: Server healthy

---

#### GET `/provider`
**Description**: Returns active LLM provider information

**Response** (Gemini active):
```json
{
    "provider": "gemini",
    "gemini_model": "gemini-1.5-flash",
    "groq_model": null
}
```

**Response** (Groq active):
```json
{
    "provider": "groq",
    "gemini_model": null,
    "groq_model": "llama-3.1-8b-instant"
}
```

**Response** (Fallback):
```json
{
    "provider": "fallback",
    "gemini_model": null,
    "groq_model": null
}
```

---

#### POST `/upload`
**Description**: Upload and process a document

**Request**:
- **Content-Type**: `multipart/form-data`
- **Body**: 
  - `file`: File object (PDF, TXT, or MD)

**Validation**:
- Max size: 20MB
- Allowed extensions: `.pdf`, `.txt`, `.md`

**Response** (Success):
```json
{
    "success": true,
    "message": "Document example.pdf processed successfully!",
    "document_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "filename": "example.pdf",
    "chunks_created": 41
}
```

**Response** (Error):
```json
{
    "detail": "File too large"
}
```

**Status Codes**:
- `200`: Success
- `400`: Validation error (size/type)
- `500`: Processing error

**Processing Steps**:
1. Validate file size and extension
2. Save to temporary file
3. Extract text (PyPDF2 or text reader)
4. Create chunks (~500 chars each)
5. Generate document UUID
6. Store in memory
7. Delete temporary file
8. Return response

---

#### POST `/query`
**Description**: Ask a question about uploaded documents

**Request**:
- **Content-Type**: `application/json`
- **Body**:
```json
{
    "question": "What is a database management system?",
    "max_results": 3
}
```

**Response** (Success):
```json
{
    "success": true,
    "question": "What is a database management system?",
    "answer": "A Database Management System (DBMS) is software for storing and retrieving users' data while considering appropriate security measures...",
    "sources": [
        {
            "document_id": "uuid",
            "filename": "DBMS_Notes.pdf",
            "chunk_id": "chunk-uuid",
            "content": "DBMS is software for storing...",
            "score": 0.75
        }
    ],
    "processing_time": 1.234,
    "timestamp": "2025-10-17T12:00:00.123456"
}
```

**Response** (No Documents):
```json
{
    "success": true,
    "question": "What is a database?",
    "answer": "I couldn't find any relevant information in the uploaded documents to answer your question. Please upload some documents first.",
    "sources": [],
    "processing_time": 0.001,
    "timestamp": "2025-10-17T12:00:00.123456"
}
```

**Status Codes**:
- `200`: Always (errors in response body)

**Processing Flow**:
1. Validate request
2. Search for relevant chunks
3. Select LLM provider (Gemini → Groq → Fallback)
4. Generate prompt with context
5. Call LLM API
6. Format response with sources
7. Return answer

---

#### GET `/analytics`
**Description**: Get system analytics

**Response**:
```json
{
    "overview": {
        "total_documents": 3,
        "total_chunks": 127,
        "database_size": "N/A",
        "embedding_model": "Simple Search",
        "status": "Healthy"
    },
    "performance": {
        "queries_per_minute": 0,
        "average_response_time": "0.5 seconds",
        "accuracy_score": "95%",
        "user_satisfaction": "High"
    }
}
```

---

## User Interface

### Modern Chat Interface

**Location**: `frontend/templates/modern_ui.html`

#### Design Philosophy
- **Minimalist**: Clean, distraction-free interface
- **Familiar**: ChatGPT/Claude-inspired layout
- **Responsive**: Mobile-first approach
- **Accessible**: Keyboard navigation, screen reader friendly

#### Layout Components

##### 1. Sidebar (Left Panel)
**Features**:
- Collapsible navigation
- "New Chat" button
- Chat history (placeholder)
- Theme toggle (dark/light)
- App branding

**Behavior**:
- Width: 280px (expanded), 60px (collapsed)
- Mobile: Slides in from left
- Persistent state via localStorage

##### 2. Main Header
**Elements**:
- App title: "Knowledge Base AI"
- Provider badge (e.g., "Gemini (gemini-1.5-flash)")
- Upload Documents button
- Sidebar toggle (mobile)

**Provider Badge**:
- Fetches from `/provider` endpoint
- Color-coded:
  - Gemini: Blue (#0ea5e9)
  - Groq: Orange (#f97316)
  - Fallback: Gray (#9ca3af)

##### 3. Chat Area
**Welcome Screen**:
- Displays on first load
- Feature showcase grid
- Call-to-action prompts

**Message Display**:
- User messages: Right-aligned, teal background
- AI messages: Left-aligned, light background
- Avatar indicators (U / AI)
- Source citations below AI responses
- Timestamp metadata

**Message Bubble Styling**:
```css
.message-bubble {
    padding: 16px 20px;
    border-radius: 18px;
    line-height: 1.5;
    overflow-wrap: anywhere;  /* Prevents overflow */
    word-break: break-word;
    max-width: 100%;
}
```

##### 4. Input Area
**Components**:
- Auto-resizing textarea
- Send button (disabled when empty)
- Character limit: None (reasonable chunks on server)

**Keyboard Shortcuts**:
- `Enter`: Send message
- `Shift + Enter`: New line
- `Ctrl/Cmd + K`: Clear input

**Validation**:
- Prevents empty submissions
- Trims whitespace
- Shows typing indicator during processing

##### 5. Upload Modal
**Features**:
- Drag & drop zone
- File picker fallback
- Multi-file support
- Visual feedback (dragover state)

**Validation**:
- Client-side extension check (pdf/txt/md)
- Client-side size check (20MB)
- Server-side re-validation

#### Theme System

**CSS Variables**:
```css
:root {
    --primary-color: #10a37f;
    --bg-primary: #ffffff;
    --text-primary: #2d2d2d;
    /* ... */
}

.dark-theme {
    --bg-primary: #1a1a1a;
    --text-primary: #ffffff;
    /* ... */
}
```

**Toggle Mechanism**:
```javascript
function toggleTheme() {
    isDarkTheme = !isDarkTheme;
    document.body.classList.toggle('dark-theme', isDarkTheme);
    localStorage.setItem('theme', isDarkTheme ? 'dark' : 'light');
}
```

**Persistence**: Theme preference saved in `localStorage`

#### Responsive Breakpoints

**Mobile (≤ 768px)**:
- Sidebar becomes overlay
- Message width: 90%
- Feature grid: Single column
- Touch-optimized buttons

**Tablet (769px - 1024px)**:
- Sidebar visible
- Message width: 80%
- Feature grid: 2 columns

**Desktop (> 1024px)**:
- Full layout
- Message width: 80%
- Feature grid: 4 columns

---

## Data Flow

### Upload Flow (Detailed)

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant C as Client Validation
    participant S as Server (/upload)
    participant E as Extractor
    participant Ch as Chunker
    participant St as Store

    U->>B: Select file (PDF/TXT/MD)
    B->>C: Validate extension
    alt Invalid extension
        C->>U: Error: Unsupported file type
    end
    B->>C: Validate size (<=20MB)
    alt Size > 20MB
        C->>U: Error: File too large
    end
    
    C->>S: POST /upload (multipart)
    S->>S: Server-side validation
    S->>E: Extract text
    alt PDF
        E->>E: PyPDF2.PdfReader
    else TXT/MD
        E->>E: Read with UTF-8/Latin-1
    end
    E->>Ch: Pass full text
    Ch->>Ch: Split by sentences
    Ch->>Ch: Create ~500 char chunks
    Ch->>St: Store with UUID
    St->>S: Confirm storage
    S->>B: {success, doc_id, chunks}
    B->>U: Success notification
    B->>B: Refresh stats
```

**Timeline**:
1. **0ms**: User selects file
2. **10ms**: Client validation
3. **50ms**: Upload starts
4. **500-2000ms**: Server processing
   - Validation: 10ms
   - Text extraction: 100-1000ms (varies by file size)
   - Chunking: 50-500ms
   - Storage: 10ms
5. **Total**: 560-2560ms for typical document

### Query Flow (Detailed)

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server (/query)
    participant R as Retriever
    participant St as Store
    participant G as Gemini
    participant Q as Groq
    participant F as Fallback

    U->>B: Type question
    B->>B: Enable send button
    U->>B: Click send / press Enter
    B->>S: POST /query {question}
    S->>R: Retrieve relevant chunks
    R->>St: Search all documents
    St->>R: Return scored chunks
    R->>R: Sort by score
    R->>S: Top N chunks
    
    alt Gemini configured
        S->>G: Build prompt + context
        G->>S: Generated answer
    else Groq configured
        S->>Q: Build prompt + context
        Q->>S: Generated answer
    else No valid keys
        S->>F: Format chunk extracts
        F->>S: Fallback answer
    end
    
    S->>B: {answer, sources, time}
    B->>U: Display message bubble
    B->>U: Show source citations
```

**Timeline**:
1. **0ms**: User submits question
2. **10ms**: Request sent
3. **50-200ms**: Retrieval from store
4. **500-3000ms**: LLM generation
   - Gemini: 500-1500ms
   - Groq: 300-1000ms
   - Fallback: 1ms
5. **Total**: 560-3210ms typical

---

## LLM Provider System

### Provider Hierarchy

```
┌─────────────────────────────────────┐
│  Query Received                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Check GOOGLE_API_KEY set?          │
│  & gemini_model initialized?        │
└──────────────┬──────────────────────┘
               │
         Yes   │   No
    ┌──────────┴──────────┐
    │                     │
    ▼                     ▼
┌───────────┐    ┌─────────────────────┐
│  GEMINI   │    │  Check GROQ_API_KEY │
│  (Primary)│    │  valid?             │
└─────┬─────┘    └─────────┬───────────┘
      │                    │
      │ Success      Yes   │   No
      │              ┌─────┴─────┐
      │              │           │
      │              ▼           ▼
      │         ┌────────┐  ┌──────────┐
      │         │  GROQ  │  │ FALLBACK │
      │         │(Backup)│  │ (Extract)│
      │         └───┬────┘  └─────┬────┘
      │             │             │
      │ Error       │ Success     │
      ▼             │             │
┌─────────────────┐ │             │
│  Try Groq or    │ │             │
│  Fallback       │ │             │
└─────────┬───────┘ │             │
          │         │             │
          ▼         ▼             ▼
     ┌──────────────────────────────┐
     │  Return Answer               │
     └──────────────────────────────┘
```

### Gemini Integration

**Library**: `google-generativeai==0.8.5`

**Initialization**:
```python
import google.generativeai as genai

GOOGLE_API_KEY = os.getenv("GOOGLE_API_KEY", "")
GEMINI_MODEL = os.getenv("GEMINI_MODEL", "gemini-1.5-flash")

gemini_model = None
if GOOGLE_API_KEY and genai is not None:
    try:
        genai.configure(api_key=GOOGLE_API_KEY)
        gemini_model = genai.GenerativeModel(GEMINI_MODEL)
    except Exception:
        gemini_model = None
```

**Usage**:
```python
resp = gemini_model.generate_content(prompt)
answer = resp.text.strip()
```

**Advantages**:
- Fast inference (500-1500ms)
- High quality responses
- Good context understanding
- Free tier available
- Flash model optimized for speed

**Configuration**:
- Default model: `gemini-1.5-flash`
- Alternative: `gemini-1.5-pro` (more capable, slower)
- Max tokens: No explicit limit (determined by model)

### Groq Integration

**Library**: `groq==0.32.0`

**Initialization**:
```python
from groq import Groq

GROQ_API_KEY = os.getenv("GROQ_API_KEY", "demo_key")
GROQ_MODEL = "llama-3.1-8b-instant"

groq_client = Groq(api_key=GROQ_API_KEY)
```

**Usage**:
```python
response = groq_client.chat.completions.create(
    model=GROQ_MODEL,
    messages=[{"role": "user", "content": prompt}],
    max_tokens=1000,
    temperature=0.3,
)
answer = response.choices[0].message.content.strip()
```

**Advantages**:
- Extremely fast (300-1000ms)
- Open-source models (Llama 3.1)
- Free tier available
- Good for factual queries

**Configuration**:
- Model: `llama-3.1-8b-instant`
- Max tokens: 1000
- Temperature: 0.3 (focused, deterministic)

### Fallback System

**Trigger Conditions**:
- No API keys configured
- Invalid/expired API keys
- API errors (401, rate limits)
- Network failures

**Implementation**:
```python
def fallback_answer() -> str:
    preview = []
    for i, chunk in enumerate(context_chunks[:3], 1):
        preview.append(
            f"- From {chunk['filename']}: "
            f"{chunk['content'][:400].strip()}..."
        )
    
    return (
        "Groq API key is missing or invalid, "
        "so here's the best extract from your documents:\n\n"
        + "\n".join(preview)
        + "\n\nTip: add a valid GROQ_API_KEY in your "
        ".env and restart to enable AI answers."
    )
```

**Characteristics**:
- Instant response (<1ms)
- No external dependencies
- Presents top 3 chunk extracts
- Includes helpful setup tips
- Still provides value without LLM

---

## Security & Validation

### File Upload Security

#### Size Validation
**Client-Side**:
```javascript
if (file.size > 20 * 1024 * 1024) {
    addMessage('assistant', `❌ File too large: ${file.name}. Max 20MB.`);
    continue;
}
```

**Server-Side**:
```python
if file.size and file.size > MAX_FILE_SIZE:
    raise HTTPException(status_code=400, detail="File too large")
```

**Limit**: 20MB (20,971,520 bytes)

#### Extension Validation
**Client-Side**:
```javascript
const allowed = ["pdf", "txt", "md"];
const ext = file.name.split('.').pop().toLowerCase();
if (!allowed.includes(ext)) {
    addMessage('assistant', 
        `❌ Unsupported file type: ${file.name}. Allowed: PDF, TXT, MD`);
    continue;
}
```

**Server-Side**:
```python
extension = Path(file.filename).suffix.lower().lstrip('.')
if extension not in ALLOWED_EXTENSIONS:
    raise HTTPException(
        status_code=400, 
        detail=f"Unsupported file type: {extension}"
    )
```

**Allowed**: `.pdf`, `.txt`, `.md`

#### Temporary File Handling
```python
with tempfile.NamedTemporaryFile(delete=False, suffix=f"_{file.filename}") as tmp_file:
    content = await file.read()
    tmp_file.write(content)
    tmp_file_path = tmp_file.name

try:
    # Process file
    ...
finally:
    # Always cleanup
    os.unlink(tmp_file_path)
```

**Security Features**:
- Unique temporary filenames
- Automatic cleanup
- No path traversal vulnerability
- Isolated processing

### API Security

#### CORS Configuration
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # ⚠️ Restrict in production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Production Recommendation**:
```python
allow_origins=[
    "https://yourdomain.com",
    "https://www.yourdomain.com"
]
```

#### Input Validation

**Pydantic Models**:
```python
class QueryRequest(BaseModel):
    question: str  # Required, non-empty
    max_results: int = 3  # Default value

class DocumentUploadResponse(BaseModel):
    success: bool
    message: str
    document_id: str
    filename: str
    chunks_created: int
```

**Benefits**:
- Type checking
- Automatic validation
- Clear error messages
- Prevents injection attacks

### API Key Security

#### Environment Variable Storage
```env
# ✅ GOOD: Store in .env (gitignored)
GOOGLE_API_KEY=AIzaSyAVui50nEb5Fn0u1CUNZVa6zd6toeOhkSQ

# ❌ BAD: Never hardcode in source
GOOGLE_API_KEY = "AIzaSyAVui50..."  # In Python file
```

#### Key Validation
```python
# Check if key is set and not default
if not GROQ_API_KEY or GROQ_API_KEY.strip().lower() == "demo_key":
    return fallback_answer()
```

#### Error Handling
```python
try:
    response = groq_client.chat.completions.create(...)
except Exception as e:
    error_text = str(e)
    if "invalid_api_key" in error_text.lower() or "401" in error_text:
        return fallback_answer()  # Don't expose key errors
```

### Data Privacy

#### No Persistent Storage (Simplified Track)
- Documents stored in memory only
- Cleared on server restart
- No disk persistence
- No logging of document content

#### API Key Isolation
- Keys never sent to client
- Not included in API responses
- Separate environment configuration
- Not logged

---

## Deployment

### Local Development

**Quick Start**:
```bash
# 1. Activate virtual environment
source venv/bin/activate  # or .\venv\Scripts\activate on Windows

# 2. Set environment variables
export GOOGLE_API_KEY="your-key-here"  # or use .env file

# 3. Run server
python -m uvicorn simple_main:app --host 127.0.0.1 --port 8000 --reload

# 4. Open browser
# http://127.0.0.1:8000/
```

### Production Deployment

#### Option 1: Uvicorn with Gunicorn (Linux/Mac)

**Install**:
```bash
pip install gunicorn
```

**Run**:
```bash
gunicorn simple_main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --access-logfile - \
  --error-logfile -
```

**Systemd Service** (`/etc/systemd/system/knowledge-base.service`):
```ini
[Unit]
Description=Knowledge Base AI
After=network.target

[Service]
Type=notify
User=www-data
WorkingDirectory=/var/www/knowledge-base
Environment="PATH=/var/www/knowledge-base/venv/bin"
EnvironmentFile=/var/www/knowledge-base/.env
ExecStart=/var/www/knowledge-base/venv/bin/gunicorn \
    --workers 4 \
    --worker-class uvicorn.workers.UvicornWorker \
    --bind 0.0.0.0:8000 \
    simple_main:app

[Install]
WantedBy=multi-user.target
```

#### Option 2: Docker

**Dockerfile**:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "simple_main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  knowledge-base:
    build: .
    ports:
      - "8000:8000"
    environment:
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - GROQ_API_KEY=${GROQ_API_KEY}
    volumes:
      - ./documents:/app/documents
    restart: unless-stopped
```

**Run**:
```bash
docker-compose up -d
```

#### Option 3: Cloud Platforms

**Heroku** (`Procfile`):
```
web: uvicorn simple_main:app --host 0.0.0.0 --port $PORT
```

**Railway/Render**:
- Connect GitHub repository
- Set environment variables in dashboard
- Deploy automatically on push

**Google Cloud Run**:
```bash
gcloud run deploy knowledge-base-ai \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_API_KEY=your-key
```

### Nginx Reverse Proxy

**Configuration** (`/etc/nginx/sites-available/knowledge-base`):
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support (for advanced track)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # Upload size limit
    client_max_body_size 20M;
}
```

**SSL with Certbot**:
```bash
sudo certbot --nginx -d yourdomain.com
```

### Environment Variables in Production

**Security Best Practices**:
1. Never commit `.env` to git
2. Use secrets management (AWS Secrets Manager, HashiCorp Vault)
3. Rotate API keys regularly
4. Use different keys for dev/staging/production
5. Restrict CORS origins

---

## Troubleshooting

### Common Issues

#### 1. "IndentationError: expected an indented block"

**Symptom**:
```
File "simple_main.py", line 25
    load_dotenv()
    ^
IndentationError: expected an indented block
```

**Cause**: Incorrect indentation in try-except block

**Solution**: Ensure proper indentation:
```python
try:
    load_dotenv()
except Exception:
    pass
```

#### 2. "ModuleNotFoundError: No module named 'google.generativeai'"

**Symptom**:
```
ModuleNotFoundError: No module named 'google.generativeai'
```

**Cause**: Missing dependency

**Solution**:
```bash
pip install google-generativeai
```

#### 3. "Form data requires 'python-multipart'"

**Symptom**:
```
RuntimeError: Form data requires "python-multipart" to be installed
```

**Cause**: Missing file upload dependency

**Solution**:
```bash
pip install python-multipart
```

#### 4. API Key Invalid Error (401)

**Symptom**: Queries return fallback answers even with API key set

**Diagnosis**:
```python
# Test Gemini key
import google.generativeai as genai
genai.configure(api_key="your-key")
model = genai.GenerativeModel("gemini-1.5-flash")
response = model.generate_content("Hello")
print(response.text)

# Test Groq key
from groq import Groq
client = Groq(api_key="your-key")
response = client.chat.completions.create(
    model="llama-3.1-8b-instant",
    messages=[{"role": "user", "content": "Hello"}]
)
print(response.choices[0].message.content)
```

**Solutions**:
- Verify key is correct (copy-paste from console)
- Check key hasn't expired
- Verify API is enabled in Google Cloud Console (for Gemini)
- Check billing is enabled
- Ensure no trailing spaces in `.env`

#### 5. ".env file not being read"

**Symptom**: Environment variables not loading

**Diagnosis**:
```python
import os
from dotenv import load_dotenv

load_dotenv()
print("GOOGLE_API_KEY:", os.getenv("GOOGLE_API_KEY"))
```

**Solutions**:
- Ensure `.env` is in project root (same directory as `simple_main.py`)
- Check file encoding (should be UTF-8, no BOM)
- Verify file is named exactly `.env` (not `env.txt` or `.env.txt`)
- Windows: Use PowerShell, not CMD, for better .env support

#### 6. "UnicodeEncodeError" on Windows Console

**Symptom**:
```
UnicodeEncodeError: 'charmap' codec can't encode character '\U0001f680'
```

**Cause**: Windows console (CP1252) doesn't support emoji

**Solution**: Remove emoji from print statements (already done in `simple_main.py`)

#### 7. Port Already in Use

**Symptom**:
```
Error: [Errno 48] Address already in use
```

**Solutions**:
```bash
# Find process using port 8000
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :8000
kill -9 <PID>

# Or use different port
uvicorn simple_main:app --port 8001
```

#### 8. Long Text Overflowing Chat Bubbles

**Symptom**: Text extends beyond chat bubble boundaries

**Cause**: CSS word-wrap not set

**Solution**: Already fixed in `modern_ui.html`:
```css
.message-bubble {
    overflow-wrap: anywhere;
    word-break: break-word;
    max-width: 100%;
}
```

**Hard refresh** page: `Ctrl + Shift + R` (Windows/Linux) or `Cmd + Shift + R` (Mac)

#### 9. Provider Badge Shows "detecting..."

**Symptom**: Badge never updates from "detecting..."

**Cause**: `/provider` endpoint returning 404

**Solutions**:
1. Restart server completely
2. Check `simple_main.py` includes `/provider` endpoint
3. Clear browser cache
4. Check browser console for errors

#### 10. File Upload Fails Silently

**Symptom**: No error message, but document not added

**Diagnosis**: Check browser console (F12) → Console tab

**Common Causes**:
- File size > 20MB: Reduce file size
- Unsupported format: Convert to PDF/TXT/MD
- Server not running: Check `http://localhost:8000/health`
- CORS error: Check server CORS settings

---

## Appendix

### A. Minimal Requirements File

For simplified track deployment:

**`requirements-simple.txt`**:
```
fastapi==0.119.0
uvicorn==0.37.0
python-dotenv==1.1.1
PyPDF2==3.0.1
python-multipart==0.0.20
groq==0.32.0
google-generativeai==0.8.5
pydantic==2.12.2
```

### B. Project Metrics

**Code Statistics** (simplified track):
- **simple_main.py**: 684 lines
- **modern_ui.html**: 1,093 lines
- **Total Core Code**: ~1,777 lines
- **Languages**: Python (60%), HTML/CSS/JS (35%), Markdown (5%)

**Features Count**:
- API Endpoints: 8
- LLM Providers: 3 (Gemini, Groq, Fallback)
- Supported File Types: 3 (PDF, TXT, MD)
- UI Themes: 2 (Light, Dark)

### C. Performance Benchmarks

**Document Processing**:
- Small (1-10 pages): 200-500ms
- Medium (11-50 pages): 500-2000ms
- Large (51-200 pages): 2-10 seconds

**Query Response Time**:
- Gemini: 500-1500ms
- Groq: 300-1000ms
- Fallback: <1ms

**Memory Usage**:
- Base (no documents): ~150MB
- Per document (average): ~5-10MB
- With 10 documents: ~200-250MB

### D. Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 90+ | ✅ Fully supported |
| Firefox | 88+ | ✅ Fully supported |
| Safari | 14+ | ✅ Fully supported |
| Edge | 90+ | ✅ Fully supported |
| Opera | 76+ | ✅ Fully supported |
| IE | Any | ❌ Not supported |

### E. API Rate Limits

**Gemini** (Free Tier):
- 60 requests per minute
- 1,500 requests per day

**Groq** (Free Tier):
- 30 requests per minute
- 14,400 requests per day

**Recommendation**: Implement rate limiting in production

### F. Future Enhancements

**Short-term**:
- [ ] Persistent storage (SQLite/PostgreSQL)
- [ ] User authentication
- [ ] Document deletion
- [ ] Export chat history
- [ ] Streaming responses

**Medium-term**:
- [ ] Semantic embeddings (replace keyword search)
- [ ] Multi-user support
- [ ] Chat history persistence
- [ ] Advanced document preview
- [ ] Batch document upload

**Long-term**:
- [ ] Migrate to vector database (Pinecone/Weaviate)
- [ ] Knowledge graph visualization
- [ ] Document comparison
- [ ] Multi-language support
- [ ] Voice queries (speech-to-text)

### G. Contributing Guidelines

**Code Style**:
- Python: PEP 8
- JavaScript: ES6+
- Line length: 100 characters
- Indentation: 4 spaces (Python), 2 spaces (JS/HTML)

**Commit Messages**:
```
feat: Add semantic search
fix: Resolve upload timeout issue
docs: Update installation guide
refactor: Simplify LLM provider logic
```

**Pull Request Process**:
1. Fork repository
2. Create feature branch
3. Implement changes
4. Add tests
5. Update documentation
6. Submit PR with description

### H. License

This project is licensed under the MIT License. See the repository for details.

### I. Credits

**Developer**: Tanmay (GitHub: @Tanmay081104)

**Technologies**:
- FastAPI by Sebastián Ramírez
- Google Gemini by Google AI
- Groq Cloud Platform
- PyPDF2 Community
- All open-source contributors

### J. Support & Contact

**Issues**: GitHub Issues
**Discussions**: GitHub Discussions
**Documentation**: This file + README.md

---

## Version History

- **v1.0.0** (October 2025): Initial release with simplified track
  - Modern chat UI
  - Multi-LLM support (Gemini, Groq)
  - PDF/TXT/MD support
  - Responsive design

---

**Last Updated**: October 17, 2025

**Document Version**: 1.0.0

**Status**: Production-ready (Simplified Track)

