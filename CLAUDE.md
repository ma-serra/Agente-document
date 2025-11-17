# CLAUDE.md - AI Assistant Guide for Agente-document

## Project Overview

**Agente-document** is a document analysis agent that leverages Google's Gemini Flash 1.5 LLM to answer questions about documents. The system is designed to provide unbiased, fact-based responses derived exclusively from the content of uploaded documents.

### Key Characteristics
- **Language**: Python (Portuguese language for UI/messages)
- **Original Platform**: Google Colab notebook
- **Primary Use Case**: Q&A system for document analysis without external knowledge contamination
- **Design Philosophy**: Strict adherence to document content only - no external data sources

## Repository Structure

```
/
├── README.md              # Project documentation (Portuguese)
├── teste_agente.py        # Main application file
├── CLAUDE.md              # This file - AI assistant guide
└── .git/                  # Git repository
```

### File Breakdown

#### `teste_agente.py` (Main Application)
The single-file application contains:
1. **Document Readers** (lines 22-59): Format-specific parsing functions
2. **Generic Document Loader** (lines 61-74): Format detection and routing
3. **Configuration** (lines 76-102): API setup and model initialization
4. **System Prompt** (lines 104-117): LLM instruction template
5. **Interactive Loop** (lines 123-146): User Q&A interface
6. **Google Drive Integration** (lines 148-149): Colab-specific mounting

## Technology Stack

### Core Dependencies
```python
google-generativeai  # Gemini LLM integration
pypdf                # PDF parsing
python-docx          # DOCX parsing
pandas               # CSV handling and data manipulation
textwrap             # Output formatting
os                   # File operations
```

### LLM Configuration
- **Model**: `gemini-1.5-flash-latest`
- **API**: Google Generative AI
- **Timeout**: 120 seconds per request
- **Authentication**: API key via Colab userdata secrets

## Supported Document Formats

| Format | Extension | Handler Function | Library |
|--------|-----------|------------------|---------|
| Plain Text | `.txt` | `read_txt()` | Built-in |
| PDF | `.pdf` | `read_pdf()` | pypdf |
| Word | `.docx` | `read_docx()` | python-docx |
| CSV | `.csv` | `read_csv()` | pandas |

## Key Design Patterns

### 1. Document Loading Strategy
```python
carregar_documento_generico(caminho_documento)
```
- Extension-based routing
- Centralized error handling
- Returns None on failure with error logging

### 2. Prompt Engineering
The system prompt enforces strict constraints:
- ✅ Answer ONLY from document content
- ✅ Explicitly state when information is not available
- ✅ No external knowledge usage
- ✅ Concise, factual, neutral responses
- ✅ No opinions, assumptions, or inferences

### 3. Error Handling Strategy
```python
try/except with user-friendly messages
- API key errors → Configuration guidance
- HTTP 429 → Quota exceeded
- HTTP 404 → Model unavailable
- Timeout handling → 120s limit
```

## Development Workflows

### Running the Application (Colab)
1. Mount Google Drive (if needed)
2. Upload document to `/content/`
3. Set `GOOGLE_API_KEY` in Colab Secrets
4. Update `DOCUMENTO_PATH` variable (line 76)
5. Run all cells
6. Interact via input prompts

### Running Locally (Adaptation Required)
The code needs modifications for local execution:
1. Remove Colab-specific imports (`userdata`, `drive.mount`)
2. Replace API key loading mechanism
3. Remove `!pip` commands (use `requirements.txt` instead)
4. Update file paths to local system paths

### Git Workflow
- **Main Branch**: (not specified in repository)
- **Development Branch**: `claude/claude-md-mi3gk1a98j3sdjby-01WwBpHuSW1db7ckEhHt4cA4`
- **Commit Style**: Descriptive messages in Portuguese or English
- **Push Command**: `git push -u origin <branch-name>`

## Important Conventions for AI Assistants

### 1. Code Modifications
- **PRESERVE** Portuguese language in user-facing messages
- **MAINTAIN** the strict prompt engineering constraints
- **AVOID** adding external data sources or tools
- **TEST** all document format handlers after changes
- **HANDLE** encoding issues (UTF-8 explicit where needed)

### 2. Adding New Features
When extending functionality:
- ✅ Add new document formats following existing pattern
- ✅ Maintain single-file architecture (unless major refactor)
- ✅ Preserve Google Colab compatibility
- ✅ Keep error messages informative and in Portuguese
- ✅ Document new dependencies in README.md

### 3. Security Considerations
- **API Keys**: Never hardcode; use environment variables or secrets
- **File Paths**: Validate user inputs to prevent path traversal
- **Document Size**: Consider memory limits for large files
- **LLM Injection**: The system prompt is vulnerable to prompt injection via document content

### 4. Code Quality Standards
```python
# Current style observations:
- UTF-8 encoding declaration at top
- Portuguese variable names (acceptable for this project)
- Exception handling with user feedback
- No type hints (Python 2/3 compatible style)
- Minimal comments (code is self-documenting)
```

## Common Tasks

### Adding a New Document Format
```python
def read_new_format(file_path):
    try:
        # Implementation
        return content
    except Exception as e:
        print(f"Erro ao ler FORMAT '{file_path}': {e}")
        return None

# Add to carregar_documento_generico:
elif extensao == '.ext':
    return read_new_format(caminho_documento)
```

### Modifying the System Prompt
Edit lines 104-117, preserving:
- Document boundary markers
- Constraint declarations
- Template placeholder `{documento}`

### Adjusting LLM Parameters
Modify `model.generate_content()` call (line 133):
```python
response = model.generate_content(
    prompt_completo_para_llm,
    request_options={"timeout": 120},
    # Add generation_config, safety_settings, etc.
)
```

## Known Limitations

1. **Single File Architecture**: All code in one file, may need refactoring for scalability
2. **Hardcoded Path**: Document path is hardcoded (line 76)
3. **Colab Dependency**: Direct dependency on Google Colab infrastructure
4. **No Streaming**: Responses wait for full generation (120s timeout)
5. **No History**: Each question is independent, no conversation memory
6. **Portuguese Only**: UI messages are in Portuguese
7. **No Async**: Synchronous execution only

## Testing Strategy

### Manual Testing Checklist
- [ ] Test each document format (.txt, .pdf, .docx, .csv)
- [ ] Verify API key error handling
- [ ] Test with documents containing special characters
- [ ] Verify behavior when answer is not in document
- [ ] Test quota exceeded scenario
- [ ] Test timeout handling with large documents
- [ ] Verify UTF-8 encoding preservation

### Edge Cases
- Empty documents
- Very large files (memory constraints)
- Corrupted files
- Unsupported formats
- Missing API key
- Network failures

## Environment Setup

### Colab Environment
```python
# API Key Storage
# Colab → Secrets → Add GOOGLE_API_KEY
```

### Local Environment (Proposed)
```bash
pip install google-generativeai pypdf python-docx pandas

export GOOGLE_API_KEY="your-key-here"
# or use .env file with python-dotenv
```

## Troubleshooting Guide

| Issue | Likely Cause | Solution |
|-------|-------------|----------|
| API key not found | Secret not configured | Add GOOGLE_API_KEY to Colab Secrets |
| 429 Error | Quota exceeded | Wait or upgrade API plan |
| 404 Error | Model unavailable | Check model name/region availability |
| Encoding errors | Non-UTF8 files | Ensure UTF-8 encoding or add fallback |
| Import errors | Missing dependencies | Run pip install commands |
| File not found | Wrong path | Update DOCUMENTO_PATH variable |

## Future Improvement Suggestions

### Architecture
- [ ] Refactor into modular structure (separate files for readers, config, main)
- [ ] Add `requirements.txt` for dependency management
- [ ] Create configuration file (JSON/YAML) for settings
- [ ] Add command-line argument parsing for document path
- [ ] Implement conversation history/context window

### Features
- [ ] Support for more formats (Excel, JSON, XML, HTML)
- [ ] Multi-document analysis
- [ ] Document summarization mode
- [ ] Export Q&A history
- [ ] Web interface (Streamlit/Gradio)
- [ ] Batch question processing

### Quality
- [ ] Add type hints (Python 3.6+)
- [ ] Implement unit tests
- [ ] Add logging framework
- [ ] Document size validation
- [ ] Streaming responses
- [ ] Progress indicators for large documents

## References

- **Original Colab**: `https://colab.research.google.com/drive/1x2j1D16N_aRJHckP4SA7kS4nVXd0qhsD`
- **Repository**: `ma-serra/Agente-document`
- **Gemini API**: [Google AI Studio](https://ai.google.dev/)

## Notes for AI Assistants

1. **Respect Language**: Keep Portuguese in UI/messages unless explicitly asked to translate
2. **Preserve Intent**: The bias-free, document-only approach is core to the project
3. **Colab Context**: Remember this is designed for Colab; local adaptations need care
4. **Security**: Always use secrets/env vars for API keys, never commit them
5. **Testing**: Test with actual documents in all supported formats before committing
6. **Documentation**: Update this file when making significant architectural changes

---

*Last Updated: 2025-11-17*
*For questions about this codebase, refer to README.md or examine teste_agente.py directly.*
