# Multi-Agent Study Assistant

A Streamlit-based AI study assistant that helps students learn from their uploaded PDF notes. The app uses Retrieval-Augmented Generation (RAG) and multi-agent architecture to provide summarization, quiz generation, question answering, and research capabilities.

## Features

- **PDF Document Upload & Processing**: Upload course notes as PDF files and automatically split, embed, and index them using FAISS vector store.
- **Smart Summarization**: Condense your notes into concise, bullet-point summaries.
- **Interactive Quiz Generation**: Automatically generate 5 multiple-choice questions based on your notes.
- **Question Answering**: Ask any question about your uploaded notes and get instant, context-based answers.
- **Web Research Agent**: When you miss a quiz question, the bot finds relevant learning resources (YouTube, educational sites, etc.).
- **RAG-Based Retrieval**: All responses are grounded in your actual uploaded notes—no hallucinations.

## Tech Stack

- **Frontend**: Streamlit (web UI)
- **LLM**: Groq API (llama-3.1-8b-instant model)
- **Embeddings**: Google Gemini Embedding API
- **Vector Store**: FAISS (Facebook AI Similarity Search)
- **Web Search**: Serper API
- **Framework**: LangChain + OpenAI Python SDK

## Architecture Diagram

```mermaid
graph TD
    A[User] --> B[Streamlit App<br/>app.py]
    B --> C[Upload PDF]
    C --> D[Process PDF<br/>Split into chunks]
    D --> E[Embed chunks<br/>Google Gemini API]
    E --> F[Store in FAISS<br/>Vector Store]
    B --> G[User Actions<br/>Summarize / Ask / Quiz]
    G --> H[StudyEngine<br/>engine.py]
    H --> I[Retrieve relevant chunks<br/>from FAISS]
    I --> J[Generate response<br/>Groq LLM API]
    J --> B
    H --> K[If quiz miss:<br/>Research Agent<br/>Serper API]
    K --> L[Find resources]
    L --> B
```

## Prerequisites

- Python 3.8+
- API Keys:
  - `GROQ_API_KEY` - from [Groq Console](https://console.groq.com/)
  - `GOOGLE_API_KEY` - from [Google Cloud Console](https://console.cloud.google.com/)
  - `SERPER_API_KEY` - from [Serper.dev](https://serper.dev/) (optional, for web research)

## Installation

1. **Clone or navigate to the project directory**:
   ```bash
   cd "agentic ai project study agent"
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   Create or update `api.env` in the project root:
   ```dotenv
   GROQ_API_KEY=your_groq_api_key_here
   GOOGLE_API_KEY=your_google_api_key_here
   SERPER_API_KEY=your_serper_api_key_here
   ```

   > **Important**: Never commit `api.env` to version control. Add it to `.gitignore`.

## Usage

1. **Start the Streamlit app**:
   ```bash
   streamlit run app.py
   ```

2. **Open in your browser**:
   The app will automatically open at `http://localhost:8501`

3. **Upload and Process PDF**:
   - Use the sidebar "PDF file" uploader
   - Click **Process PDF** to embed and index your notes
   - Wait for the status indicator to show "Indexed"

4. **Summarize Notes**:
   - Click **Summarize notes** button
   - View a concise summary of your uploaded material

5. **Ask Questions**:
   - Type any question in the chat input box: "Ask anything about your uploaded notes…"
   - The agent retrieves relevant passages and answers conversationally
   - All answers are grounded in your notes

6. **Take a Quiz**:
   - Click **Start quiz** to generate 5 multiple-choice questions
   - Answer each question
   - If you miss a question, the Research agent finds helpful resources on that topic

## Project Structure

```
agentic ai project study agent/
├── app.py                  # Streamlit frontend
├── engine.py               # RAG backend & agents
├── api.env                 # API keys (DO NOT COMMIT)
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Key Components

### `app.py`
- Streamlit UI for uploading PDFs, displaying chat, quiz interface
- Session state management for persistence
- Styling and layout

### `engine.py`
- `StudyEngine` class: Main orchestrator for all agents
- `_create_response()`: LLM API calls with rate limiting (15,000 char input truncation, 1,500 token output max)
- `answer_question()`: Conversational Q&A with context retrieval
- `summarizer_agent()`: Bullet-point summaries
- `quizzer_agent()`: JSON-structured quiz generation
- `research_agent()`: Web search for learning resources

## Configuration

### Rate Limiting
The app is configured to stay within Groq's free tier (6,000 tokens per minute):
- Input text capped at 15,000 characters (~3,500-4,000 tokens)
- Output limited to 1,500 tokens max

### LLM Parameters
- **Model**: `llama-3.1-8b-instant`
- **Base URL**: `https://api.groq.com/openai/v1`
- **Temperature**: 0.7 (flexible, conversational)
- **Max Tokens**: 1,500 (QA), 1,200 (quizzer)

### Embedding
- **Model**: `gemini-embedding-001`
- **Throttling**: Automatic rate limiting to avoid quota issues
- **Batch Size**: 12 texts per call

## Troubleshooting

### "XAI_API_KEY is required"
- Make sure `api.env` exists in the project root
- Verify `GROQ_API_KEY` is set (not `XAI_API_KEY`)

### "Model decommissioned" error
- The model name may have changed; update `engine.py` line 196:
  ```python
  "model": "llama-3.1-8b-instant",
  ```
  Check [Groq Models](https://console.groq.com/docs/models) for available models.

### Rate limit errors (6000 TPM)
- Already handled with automatic truncation
- If persists, increase delays or reduce batch size in `api.env`:
  ```dotenv
  GEMINI_EMBED_MIN_INTERVAL_S=1.0
  ```

### No PDF loaded error
- Upload a PDF first using the sidebar uploader
- Click **Process PDF** and wait for completion
- Status indicator should show "Embedded · N chunks"

### Wrong answers to questions
- Ensure the PDF is loaded and processed
- Try rephrasing your question
- Check that retrieved context is relevant (5-7 result chunks)

## Performance Tips

- For large PDFs (100+ pages): Processing may take 30-60 seconds
- Question answering: ~5-15 seconds per answer (network latency + LLM inference)
- Quiz generation: ~10-20 seconds for 5 questions
- Local caching: Chat history is stored in session state (resets on refresh)

## API Cost Estimates

- Groq (LLM): Free tier available, $0.10/1M input tokens for paid
- Google Gemini (embeddings): Free tier (0-1M free tokens/month)
- Serper (web search): $100/month for 100K searches (free tier: 100/month)

## Limitations

- RAG depends on embedding quality—unclear questions may retrieve irrelevant chunks
- Large PDFs (500+ pages) may exceed token limits; consider splitting
- Web research requires valid internet connection
- Quiz generation is non-deterministic (depends on LLM sampling)

## Future Enhancements

- [ ] Multi-file upload and cross-document Q&A
- [ ] Persistent chat history (database backend)
- [ ] Custom embedding models for better semantic search
- [ ] Support for other document formats (DOCX, PPT)
- [ ] Fine-tuned prompts for specific subjects
- [ ] Export quiz results and study progress

## License

This project is provided as-is for educational purposes.

## Support

For issues or questions:
1. Check troubleshooting section above
2. Verify all API keys are valid
3. Ensure Python 3.8+ and all dependencies installed
4. Check Groq/Google API rate limits and quotas

---

**Happy studying!** 📚✨
