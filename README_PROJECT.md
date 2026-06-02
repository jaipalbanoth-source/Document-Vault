# DocumentVault

DocumentVault is a secure document management system that allows users to upload, extract, and manage PDF documents. It features an AI-powered Q&A system that uses RAG (Retrieval-Augmented Generation) to answer questions based on the content of the uploaded documents.

## Features

- **User Authentication**: Secure signup and login functionality.
- **Document Management**: Upload, list, download, and delete PDF documents.
- **Automated Text Extraction**: Automatically extracts text from uploaded PDFs using `pdfplumber`.
- **AI-Powered Q&A**: Ask questions about your documents and get accurate answers using Groq's LLM and RAG technology.
- **Rate Limiting**: Integrated rate limiting for API security.
- **Responsive UI**: Modern and clean interface built with React and Tailwind CSS.

## Tech Stack

### Backend
- **FastAPI**: Modern, fast (high-performance) web framework for building APIs.
- **SQLAlchemy**: SQL toolkit and Object-Relational Mapper (ORM).
- **MySQL**: Relational database for storing user and document metadata.
- **Groq SDK**: For LLM-powered question answering.
- **Sentence-Transformers**: For generating text embeddings.
- **Pydantic**: Data validation and settings management.

### Frontend
- **React**: A JavaScript library for building user interfaces.
- **Vite**: Fast frontend build tool.
- **Tailwind CSS**: Utility-first CSS framework.
- **React Query**: For fetching, caching, and updating asynchronous data.
- **Zustand**: State management library.
- **Lucide React**: For beautiful icons.

## Project Structure

```
.
├── backend/                # FastAPI backend
│   ├── app/
│   │   ├── api/            # API endpoints (v1)
│   │   ├── core/           # Configuration and security
│   │   ├── db/             # Database session and models
│   │   ├── models/         # SQLAlchemy models
│   │   ├── schemas/        # Pydantic schemas
│   │   └── services/       # Business logic (PDF, RAG)
│   ├── main.py             # Entry point
│   └── requirements.txt    # Python dependencies
├── frontend/               # React frontend
│   ├── src/
│   │   ├── api/            # API client
│   │   ├── components/     # UI components
│   │   ├── pages/          # Application pages
│   │   ├── store/          # Zustand stores
│   │   └── main.tsx        # Entry point
│   └── package.json        # Node dependencies
└── README_PROJECT.md       # Project documentation
```

## Setup and Installation

### Backend Setup

1. **Navigate to the backend directory**:
   ```bash
   cd backend
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   Copy `.env.example` to `.env` and fill in your details:
   ```bash
   cp .env.example .env
   ```
   *Required variables*: `DATABASE_URL`, `SECRET_KEY`, `GROQ_API_KEY`.

5. **Initialize the database**:
   ```bash
   python create_db.py
   ```

6. **Run the server**:
   ```bash
   uvicorn app.main:app --reload
   ```
   The API will be available at `http://localhost:8000`.

### Frontend Setup

1. **Navigate to the frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Run the development server**:
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`.

## Environment Variables

### Backend (.env)
- `DATABASE_URL`: MySQL connection string.
- `SECRET_KEY`: Random string for JWT signing.
- `ALGORITHM`: JWT signing algorithm (default: HS256).
- `GROQ_API_KEY`: Your Groq API key for AI features.
- `UPLOAD_DIR`: Directory where PDFs are stored (default: uploads).

### Frontend
Environment variables can be configured for API base URLs if needed, currently it defaults to `http://localhost:8000/api/v1`.

## License
MIT
