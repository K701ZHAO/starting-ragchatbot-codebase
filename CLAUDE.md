# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Quick start using provided script
./run.sh

# Manual start (from backend directory)
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Package Management
```bash
# Install dependencies
uv sync

# Run commands in virtual environment
uv run <command>
```

### Environment Setup
- Create `.env` file with `ANTHROPIC_API_KEY=your_key_here`
- Application runs on http://localhost:8000
- API docs available at http://localhost:8000/docs

## Architecture Overview

This is a RAG (Retrieval-Augmented Generation) system with a modular pipeline architecture:

### Core Pipeline Flow
1. **Document Processing** → **Vector Storage** → **AI Generation** → **Response**
2. Documents are chunked, embedded, stored in ChromaDB, then semantically searched to provide context for Claude AI responses

### Key Components

**RAGSystem** (`backend/rag_system.py`) - Main orchestrator that coordinates all components:
- Initializes and manages all other components
- Handles the complete query pipeline from user input to AI response
- Manages document ingestion workflow

**Component Architecture:**
- **DocumentProcessor** - Chunks course documents into semantic pieces with configurable overlap
- **VectorStore** - ChromaDB wrapper handling embeddings and similarity search
- **AIGenerator** - Anthropic Claude integration with tool support for course search
- **SessionManager** - Conversation history management
- **ToolManager** - Framework for AI tools, currently implementing CourseSearchTool

### Data Models
- **Course** - Represents a course with title, instructor, lessons, and links
- **Lesson** - Individual lessons within courses with numbering and titles
- **CourseChunk** - Text chunks for vector storage with course/lesson metadata

### Configuration System
All settings centralized in `backend/config.py`:
- Chunk size/overlap, embedding model, max results
- Anthropic API settings, ChromaDB path
- Uses environment variables with sensible defaults

### Search and Tool System
- **CourseSearchTool** implements semantic search with source tracking
- Tool definitions follow Anthropic's function calling format
- AI responses include source citations from search results

### Frontend Integration
- Simple HTML/CSS/JS frontend communicating via FastAPI REST endpoints
- Real-time course statistics and chat interface
- Session-based conversation management

## Key Configuration

### Text Processing
- Default chunk size: 800 characters with 100 character overlap
- Sentence-aware chunking with regex-based splitting
- Handles course documents with lesson structure parsing

### Vector Search
- Uses `all-MiniLM-L6-v2` embedding model
- ChromaDB for persistent vector storage in `./chroma_db`
- Returns top 5 results by default with metadata

### AI Integration
- Claude Sonnet 4 model with specialized course assistant prompt
- Tool-based architecture for extending AI capabilities
- Maintains conversation history (last 2 exchanges by default)

## Development Notes

### Adding New Tools
1. Inherit from `Tool` class in `search_tools.py`
2. Implement `get_tool_definition()` and `execute()` methods
3. Register with ToolManager in RAGSystem initialization

### Document Processing
- Place course documents in `docs/` directory
- System auto-loads documents on startup
- Supports text files with course title and lesson structure extraction

### Testing the System
- Use `/api/courses` endpoint to verify document loading
- Query via `/api/query` endpoint with session management
- Frontend provides interactive testing interface