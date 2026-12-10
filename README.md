# Enterprise Structured Ingestion Firewall

An AI-powered customer-support message processing application that analyzes user messages, identifies their intent, assesses risk and priority, and generates context-aware responses.

The application uses **Groq** for Large Language Model (LLM) processing, **Instructor and Pydantic** for structured output validation, **FastAPI** for backend APIs, **React** for the frontend, and **Supabase** for persistent conversation storage.

## Project Overview

Customer-support messages can contain different types of requests, such as payment issues, order tracking questions, and general enquiries.

This application processes these messages using an AI-powered workflow. Instead of accepting unstructured model responses directly, it validates the generated output against a predefined Pydantic schema.

The application also supports multi-turn conversations. Users can start new chats, continue previous conversations, and retrieve chat history.

The term **Firewall** refers to the structured validation layer that ensures AI-generated results follow the expected data format and allowed values.

## Key Features

- AI-powered customer message classification.
- Intent detection and risk assessment.
- Priority classification and action requirement detection.
- Structured output generation using Instructor and Pydantic.
- Groq LLM integration.
- Context-aware AI response generation.
- Markdown-based response rendering.
- Conversation memory and multi-turn chat.
- Unique chat sessions using UUIDs.
- Persistent conversation history using Supabase.
- Session isolation to keep conversations separate.
- React-based user interface.
- FastAPI backend and REST API endpoints.
- Input validation and error handling.
- Token estimation using tiktoken.

## How It Works

### 1. Message Analysis

1. The user enters a customer-support message in the frontend.
2. React sends the message to the FastAPI backend.
3. Pydantic validates the incoming request.
4. The backend sends the message to Groq through Instructor.
5. The LLM identifies the message intent, risk profile, and priority.
6. Instructor helps produce structured output.
7. Pydantic validates the generated result.
8. The backend estimates input tokens using tiktoken.
9. A structured result and generated response are returned to the frontend.

### 2. Conversation Memory

1. A user starts a new conversation.
2. The application creates a unique session ID using UUID.
3. User and assistant messages are stored in Supabase.
4. When the user sends another message, the previous conversation history is retrieved.
5. The conversation context is passed to the LLM to generate a relevant response.
6. Users can start a separate chat without mixing conversation histories.
7. Previous messages can be retrieved using the session ID.

## Message Classification

The application supports the following intent categories:

- `greeting`
- `order_tracking`
- `payment_issue`
- `current_time`
- `general_question`
- `unknown`

The structured response contains fields such as:

| Field | Description |
|---|---|
| `intent` | Identified category of the message |
| `risk_profile` | Assessed risk level |
| `priority` | Priority assigned to the request |
| `requires_action` | Indicates whether additional action is required |
| `summary` | Short summary of the customer message |
| `token_metadata` | Estimated input token information |

### Example

**Input:**

```text
My payment was deducted twice. Please help urgently.
```

**Example structured output:**

```json
{
  "intent": "payment_issue",
  "risk_profile": "high",
  "priority": "high",
  "requires_action": true,
  "summary": "User reports a duplicate payment deduction and requests urgent assistance.",
  "token_metadata": {
    "estimated_input_tokens": 10,
    "note": "Estimated locally; may differ from provider token counts."
  }
}
```

## Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Backend Framework | FastAPI |
| Frontend | React, Vite |
| LLM Provider | Groq |
| Structured Output | Instructor, Pydantic |
| Database | Supabase |
| Token Estimation | tiktoken |
| API Testing | Pytest |
| Version Control | Git, GitHub |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/analyze` | Analyzes a customer-support message |
| POST | `/api/chat` | Sends a message in a conversation |
| GET | `/api/chat/{session_id}` | Retrieves chat history for a session |

FastAPI provides interactive API documentation through Swagger UI at `/docs` when the backend is running.

## Database Integration

Supabase is used to store conversation sessions and messages.

The application uses:

- `chat_sessions` – Stores chat session information.
- `chat_messages` – Stores user and assistant messages associated with a session.

This allows conversation history to persist beyond an individual browser session or backend restart.

## Project Structure

```text
enterprise-structured-ingestion-firewall/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── schemas/
│   │   ├── services/
│   │   └── utils/
│   ├── tests/
│   ├── .env.example
│   ├── requirements.txt
│   └── README.md
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Groq API key
- Supabase project and credentials
- Internet connection

### 1. Clone the Repository

```bash
git clone https://github.com/deekshitha2206-hue/enterprise-structured-ingestion-firewall.git

cd enterprise-structured-ingestion-firewall
```

### 2. Set Up the Backend

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Create the environment file:

```powershell
copy .env.example .env
```

Open `.env` and configure your Groq and Supabase credentials using the variable names expected by the backend configuration.

For example:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b

SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

Keep these credentials private. Never commit your actual `.env` file to GitHub.

### 3. Start the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload --port 8000
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

### 4. Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the backend API URL in the frontend environment file, using the variable name expected by the frontend code.

For example:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### 5. Run Backend Tests

From the backend directory, activate the virtual environment if necessary and run:

```bash
pytest -q
```

## Important Notes and Limitations

- The application classifies customer requests but does not process actual payments or retrieve real order information.
- Token counts are estimated locally and may differ from the LLM provider's actual token usage.
- Pydantic validates the structure and allowed values of the generated output; it does not guarantee factual correctness.
- Schema validation alone does not provide complete protection against prompt injection.
- Groq API access and Supabase credentials are required for the corresponding features.
- Production deployments should use secure environment variables and appropriate CORS configuration.

## Future Enhancements

- Integration with real customer-support and order-management systems.
- User authentication and access control.
- Advanced analytics for customer messages.
- Improved monitoring and automated testing.
- Support for additional LLM providers.

## Author

**Deekshitha Bikkumalla**

GitHub: [deekshitha2206-hue](https://github.com/deekshitha2206-hue)
