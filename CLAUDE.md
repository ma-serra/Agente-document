# CLAUDE.md - AI Assistant Guide for Agente-document

## Project Overview

**Agente-document** is a Python-based document analysis agent that uses Google's Gemini Flash 1.5 LLM to answer questions about uploaded documents. The core philosophy is to provide unbiased, factual responses based strictly on document content without incorporating external knowledge.

### Key Information
- **Primary Language**: Portuguese (Brazilian)
- **Platform**: Google Colab (originally designed for)
- **LLM**: Google Gemini Flash 1.5
- **Purpose**: Document Q&A agent with strict adherence to source material

## Repository Structure

```
Agente-document/
├── README.md           # Project description in Portuguese
├── teste_agente.py     # Main application code
└── CLAUDE.md          # This file - AI assistant guidelines
```

## Codebase Architecture

### Main Components

#### 1. Document Readers (`teste_agente.py`)
The application supports multiple document formats through specialized reader functions:

- **`read_txt(file_path)`** - Reads plain text files (UTF-8 encoding)
- **`read_pdf(file_path)`** - Extracts text from PDF files using pypdf
- **`read_docx(file_path)`** - Reads Microsoft Word documents
- **`read_csv(file_path)`** - Converts CSV files to string format using pandas
- **`carregar_documento_generico(caminho_documento)`** - Main dispatcher that routes to appropriate reader based on file extension

#### 2. LLM Integration
- **Model**: `gemini-1.5-flash-latest`
- **Configuration**: API key retrieved from Google Colab secrets (`userdata.get('GOOGLE_API_KEY')`)
- **Timeout**: 120 seconds for generation requests

#### 3. Prompt Engineering
The system prompt (`SISTEMA_PROMPT`) enforces strict guidelines:
- Responds ONLY based on provided document content
- Explicitly states when information is not in the document
- Maintains neutrality and avoids bias
- Provides concise, factual answers
- No external knowledge or inference allowed

#### 4. Interactive Loop
- Console-based Q&A interface
- User inputs questions until typing "sair" (exit)
- Each question creates a complete prompt with document + question
- Responses wrapped to 80 characters for readability

## Development Workflows

### Setting Up Development Environment

**Dependencies:**
```bash
pip install google-generativeai pypdf python-docx pandas
```

**Required Environment:**
- Google Colab (for current implementation)
- Google API key for Gemini access

### Running the Application

1. Upload to Google Colab
2. Set `GOOGLE_API_KEY` in Colab Secrets
3. Update `DOCUMENTO_PATH` variable (line 76) to point to your document
4. Run all cells
5. Interact with the Q&A interface

### Error Handling

The code includes error handling for:
- File reading failures (all reader functions)
- API key not found
- Model initialization failures
- Generation request errors
- Specific HTTP error codes:
  - `429`: Quota exceeded
  - `404`: Model not available

## Key Conventions for AI Assistants

### Code Style

1. **Language**: All code comments and user-facing text are in Portuguese
2. **Encoding**: UTF-8 with explicit encoding declaration (`# -*- coding: utf-8 -*-`)
3. **Error Messages**: User-friendly Portuguese error messages
4. **Formatting**: Uses `textwrap` for clean output formatting

### Design Principles

1. **Strict Document Adherence**: Never suggest features that use external knowledge
2. **Bias Prevention**: Maintain the neutral, fact-based response philosophy
3. **Format Support**: When adding document formats, follow the pattern in `carregar_documento_generico`
4. **Error Handling**: Always wrap file operations and API calls in try-except blocks

### Colab-Specific Considerations

- **File Paths**: Currently hardcoded (`/content/oioi.csv` on line 76)
- **Secrets Management**: Uses `google.colab.userdata` for API keys
- **Drive Integration**: Google Drive mount code present (line 148-149)
- **Cell Structure**: Code contains Colab installation commands (`!pip install`)

## Making Changes

### Adding New Document Formats

1. Create a new `read_<format>(file_path)` function following existing patterns
2. Add format handling to `carregar_documento_generico()` switch statement
3. Update dependencies if new library required
4. Update README.md with supported format

Example:
```python
def read_xlsx(file_path):
    try:
        df = pd.read_excel(file_path)
        return df.to_string(index=False)
    except Exception as e:
        print(f"Erro ao ler XLSX '{file_path}': {e}")
        return None
```

### Modifying the Prompt

The system prompt is crucial for maintaining the agent's behavior. When modifying:
- Preserve the strict document-only policy
- Maintain Portuguese language
- Keep the clear document delimiter format
- Test thoroughly to ensure bias prevention

### Improving Error Handling

When adding error handling:
- Use Portuguese error messages
- Provide specific, actionable feedback
- Follow existing pattern with try-except blocks
- Consider common Colab/API issues

### Testing Guidelines

Test scenarios to verify:
1. **Format Support**: Each document format reads correctly
2. **Encoding**: UTF-8 characters handled properly (important for Portuguese)
3. **API Errors**: Graceful handling of quota/availability issues
4. **Document Boundary**: Agent refuses to answer questions requiring external knowledge
5. **Edge Cases**: Empty documents, corrupted files, very large documents

## Common Tasks for AI Assistants

### 1. Refactoring for Non-Colab Environment

If asked to make this work outside Colab:
- Replace `userdata.get()` with `os.getenv()` or config file
- Remove `!pip install` commands, create `requirements.txt`
- Update file paths to be configurable
- Remove Google Drive mount code

### 2. Adding API Features

The current design is intentionally simple. If adding API/web interface:
- Preserve the strict document-only response model
- Maintain Portuguese language interface
- Keep the same prompt engineering principles

### 3. Performance Optimization

Considerations for optimization:
- Document caching (currently reloads on each question)
- Chunking strategy for large documents
- Response streaming for better UX
- Batch question processing

### 4. Security Considerations

When making changes, protect against:
- Path traversal attacks in file loading
- Prompt injection attempts
- API key exposure in logs
- Malicious document content

## Git Workflow

### Branch Strategy
- Main development on feature branches starting with `claude/`
- Branch naming follows pattern: `claude/claude-md-<session-id>`

### Commit Messages
- Use clear, descriptive messages in English (standard practice)
- Follow conventional commits format when appropriate
- Example: "feat: add XLSX document support"

### Testing Before Commit
1. Verify Python syntax
2. Test with sample documents of each supported type
3. Ensure Portuguese text displays correctly
4. Verify API integration if modified

## Important Notes

1. **Original Source**: Code originated from Google Colab (see file header comment)
2. **Hardcoded Paths**: Line 76 contains hardcoded document path - make configurable when refactoring
3. **Language Mixing**: Code/variables in English, comments/UI in Portuguese
4. **No Tools/Functions**: Deliberately excludes LLM function calling to prevent external data access
5. **Bias Prevention**: Core feature - maintain in all modifications

## Documentation

- **README.md**: Portuguese description for end users
- **Code Comments**: Minimal, mostly in error handling
- **Docstrings**: Not currently used - consider adding for better maintainability

## Future Considerations

Potential improvements that maintain core philosophy:
1. Configuration file for paths and settings
2. Support for additional document formats (XLSX, Markdown, HTML)
3. Document preprocessing/cleaning pipeline
4. Multi-document comparison capabilities
5. Export conversation history
6. Web interface while maintaining Colab compatibility

## Questions to Ask Users

Before making significant changes, clarify:
1. **Environment**: Will this stay on Colab or move to other platforms?
2. **Languages**: Should English interface be added or keep Portuguese-only?
3. **Features**: Are external tools/knowledge ever acceptable, or maintain strict document-only?
4. **Scale**: Expected document sizes and query volumes?
5. **Deployment**: Production use or personal/research tool?

---

**Last Updated**: 2025-11-18
**Repository**: Agente-document
**Maintained for**: AI assistants working with this codebase
