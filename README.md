# RAG PDF Chatbot

A Streamlit-based document question-answering application that demonstrates **retrieval-augmented generation (RAG)**. It indexes PDF content, retrieves relevant passages for a user's question, and sends the retrieved context to a configured chat model. The chat interface displays the source document and page metadata returned with the answer.

> **Implementation note:** The runnable application and its supporting files are in `rag-example-main/`. This repository currently uses LangChain with Hugging Face sentence embeddings and supports Chroma, OpenSearch, or PostgreSQL/pgvector as the vector store. It does not currently use FAISS.

## How it works

1. **Load PDF documents** with LangChain's `PyPDFLoader`.
2. **Split text into chunks** using `RecursiveCharacterTextSplitter`, configured with the tokenizer for `sentence-transformers/all-MiniLM-L6-v2`.
3. **Create embeddings** with the Hugging Face `all-MiniLM-L6-v2` model.
4. **Persist and retrieve vectors** using one configured vector store: Chroma, OpenSearch, or PostgreSQL/pgvector.
5. **Answer questions conversationally** with LangChain's `ConversationalRetrievalChain` and a configured Azure OpenAI or Amazon Bedrock chat model.
6. **Show source references** in the Streamlit chat interface, including source file and page metadata.

## Technology

| Layer | Tools |
| --- | --- |
| User interface | Streamlit |
| RAG orchestration | LangChain |
| PDF loading | PyPDFLoader |
| Text splitting | RecursiveCharacterTextSplitter |
| Embeddings | Hugging Face Sentence Transformers — `all-MiniLM-L6-v2` |
| Vector stores | Chroma, OpenSearch, or PostgreSQL/pgvector |
| Chat model integrations | Azure OpenAI or Amazon Bedrock |
| Configuration | `python-dotenv` |

## Repository structure

```text
rag-pdf-chatbot/
└── rag-example-main/
    ├── document_chatbot_ui.py   # Streamlit conversational interface
    ├── document_chatbot.py      # Command-line chatbot example
    ├── index_documents.py       # PDF ingestion, chunking, and indexing
    ├── search_index_ui.py       # Streamlit retrieval inspection UI
    ├── search_index.py          # Command-line retrieval example
    ├── source_documents/        # PDF files used for indexing
    ├── images/                  # Documentation images
    ├── requirements.txt         # Python dependencies
    ├── .env.default             # Environment variable template
    └── INSTALL.md               # Additional setup notes
```

## Run locally

### 1. Clone the repository and enter the application directory

```bash
git clone https://github.com/Tejaswini-co/rag-pdf-chatbot.git
cd rag-pdf-chatbot/rag-example-main
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.default` to `.env` and configure **one vector store** and **one chat model provider**.

For a local Chroma store and Azure OpenAI, for example:

```env
CHROMA_PERSIST_DIR=doc_index
OPENAI_MODEL_NAME=your_azure_deployment_name
OPENAI_API_KEY=your_api_key
OPENAI_API_BASE=your_azure_endpoint
OPENAI_API_VERSION=your_api_version
```

For Amazon Bedrock, configure the AWS profile and model ID instead, as shown in `.env.default`. Keep credentials in your local `.env` file; never commit API keys or passwords.

### 5. Build the document index

```bash
python index_documents.py
```

The indexing script reads the PDF path configured in `SOURCE_DOCUMENTS` in `index_documents.py`, splits the content, generates embeddings, and persists the vectors to the selected store.

### 6. Launch the chatbot

```bash
streamlit run document_chatbot_ui.py
```

To inspect retrieval results separately:

```bash
streamlit run search_index_ui.py
```

## Configuration notes

- The default sample source in `index_documents.py` is `source_documents/5008_Federalist Papers.pdf`. Update `SOURCE_DOCUMENTS` to index your own PDF files.
- The same embedding model must be used when indexing and querying the vector store.
- Configure only one vector-store option: `CHROMA_PERSIST_DIR`, `OPENSEARCH_URL`, or `POSTGRES_CONNECTION`.
- Configure a supported chat model through Azure OpenAI or Amazon Bedrock environment variables.
- The included dependency versions are not pinned. If you encounter compatibility issues, use the setup notes in `INSTALL.md` and align package versions with the LangChain APIs used by the code.

## Important security practice

Do not add real API keys, database passwords, AWS credentials, or private environment files to Git. Use environment variables and keep `.env` out of version control.

## Further documentation

- [Application source and scripts](rag-example-main/)
- [Detailed setup notes](rag-example-main/INSTALL.md)
- [Implementation README](rag-example-main/README.md)
- [Environment template](rag-example-main/.env.default)

## License and attribution

See the [LICENSE](rag-example-main/LICENSE) included with the application files and retain the existing copyright and attribution notices in the source.
