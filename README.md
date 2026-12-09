# email-ai

A simple Retrieval-Augmented Generation (RAG) system that lets you collect emails, upload documents, generate embeddings, and chat with GPT to extract useful information from your data.

## Features

- **Email Collection**: Fetch and process Gmail emails with optional keyword/date filtering
- **Document Upload**: Tkinter-based GUI to import PDF, text, or JSON files
- **Embedding Generation**: Create vector embeddings for semantic search
- **RAG Chat Interface**: Ask questions and retrieve context from your emails/documents
- **Configurable**: YAML-based configuration for paths, models, and parameters

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Gmail     │────▶│  Collect    │────▶│  Embeddings │
│   API       │     │  Emails     │     │  (OpenAI)   │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
┌─────────────┐     ┌─────────────┐            │
│  Documents  │────▶│  Upload     │────────────┤
│  (PDF/TXT)  │     │  GUI        │            │
└─────────────┘     └─────────────┘            ▼
                                        ┌─────────────┐
                                        │ Vector Store│
                                        │  (ChromaDB) │
                                        └──────┬──────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │   RAG Chat  │
                                        │  (OpenAI)   │
                                        └─────────────┘
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/meetzala/email-ai.git
cd email-ai
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Set Up Environment Variables

Create a `.env` file in the project root with the following keys:

```env
GMAIL_USERNAME=your_email@gmail.com
GMAIL_PASSWORD=your_gmail_app_password
OPENAI_API_KEY=your_openai_api_key
```

> **Note**: For Gmail, you need an [App Password](https://support.google.com/accounts/answer/185833) — not your regular password.

### 4. Configure the Application

Review and update `config.yaml` if necessary (e.g., vault file paths, OpenAI settings, `top_k` parameters).

## Usage

### Collect Emails

Fetch and process your Gmail emails:

```bash
# Collect all emails
python collect_emails.py

# Collect emails matching a keyword
python collect_emails.py --keyword "invoice"

# Collect emails within a date range (DD.MM.YYYY)
python collect_emails.py --startdate "01.01.2024" --enddate "31.01.2024"
```

### Upload Documents

Use the Tkinter-based upload interface to import PDF, text, or JSON files:

```bash
python upload.py
```

### Chat with the RAG System

Launch one of the chat interfaces to ask questions:

```bash
# Main RAG chat (with query rewriting)
python emailrag.py

# Alternative RAG chat
python rag.py

# RAG without query rewriting
python rag_no_rewrite.py
```

### Generate Embeddings

Regenerate embeddings for vault content if required:

```bash
python generate_embeddings.py
```

## Project Structure

```
email-ai/
├── collect_emails.py      # Gmail collection with filters
├── upload.py              # Tkinter GUI for document upload
├── generate_embeddings.py # Embedding generation pipeline
├── emailrag.py            # Main RAG chat (with query rewriting)
├── rag.py                 # Alternative RAG implementation
├── rag_no_rewrite.py      # RAG without query rewriting
├── config.yaml            # Configuration (paths, models, params)
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variable template
└── .github/workflows/     # CI/CD pipeline
```

## Configuration (`config.yaml`)

Key settings:

```yaml
vault_path: "./vault"              # Document storage
embedding_model: "text-embedding-3-small"
chat_model: "gpt-4o-mini"
top_k: 5                           # Retrieval count
chunk_size: 1000                   # Text chunking
chunk_overlap: 200
```

## Requirements

- Python 3.10+
- Gmail account with App Password
- OpenAI API key
- Dependencies in `requirements.txt` (langchain, chromadb, openai, etc.)

## License

MIT License — see [LICENSE](LICENSE) for details.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request