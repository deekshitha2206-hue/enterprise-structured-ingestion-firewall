
# Enterprise Structured Ingestion Firewall

An AI-powered customer-support message processing application that analyzes user messages, identifies their intent, assesses risk and priority, and generates structured outputs.

The application uses **Groq** for Large Language Model (LLM) processing, **Instructor and Pydantic** for structured output generation and validation, **FastAPI** for backend APIs, and **HTML, CSS, and JavaScript** for the frontend.

## Project Overview

Customer-support messages can contain different types of requests, such as payment issues, order tracking questions, greetings, and general enquiries.

This application processes these messages using an AI-powered workflow. Instead of accepting unstructured model responses directly, it validates the generated output against predefined Pydantic schemas.

The application identifies the intent of a customer message, assesses its risk profile, determines its priority, and checks whether additional action is required.

The term **Firewall** refers to the structured validation layer that helps ensure AI-generated results follow the expected data format and allowed values.

## Key Features

- AI-powered customer message classification.
- Intent detection and risk assessment.
- Priority classification and action requirement detection.
- Structured output generation using Instructor and Pydantic.
- Groq LLM integration.
- Predefined schemas for input and output validation.
- Token estimation using tiktoken.
- FastAPI backend and REST API endpoints.
- Simple frontend built using HTML, CSS, and JavaScript.
- Input validation and error handling.
- Interactive API documentation using Swagger UI.
- Automated schema validation tests using Pytest.

## How It Works

### 1. Message Input

1. The user enters a customer-support message in the frontend.
2. The frontend sends the message to the FastAPI backend.
3. The backend receives the request for analysis.

### 2. Message Analysis

1. Pydantic validates the incoming request.
2. The backend sends the message to Groq through Instructor.
3. The LLM analyzes the message and identifies its intent.
4. The application assesses the risk profile and priority.
5. The model determines whether additional action is required.
6. Instructor helps generate the structured output.
7. Pydantic validates the generated result against the predefined schema.
8. The backend estimates input tokens using tiktoken.

### 3. Response Generation

1. The validated result is returned by the FastAPI backend.
2. The frontend receives the structured JSON response.
3. The result is displayed in the response panel.
4. Users can copy the generated JSON output.

## Message Classification

The application supports the following intent categories:

- `greeting`
- `order_tracking`
- `payment_issue`
- `current_time`
- `general_question`
- `unknown`

The structured response contains the following fields:

| Field | Description |
|---|---|
| `intent` | Identified category of the message |
| `risk_profile` | Assessed risk level |
| `priority` | Priority assigned to the request |
| `requires_action` | Indicates whether additional action is required |
| `summary` | Short summary of the customer message |
| `token_metadata` | Estimated input token information |

### Risk Levels

The application uses the following risk levels:

- `low`
- `medium`
- `high`
- `unknown`

### Priority Levels

The application assigns one of the following priority levels:

- `low`
- `medium`
- `high`

## Example

**Input Message:**

```text
Where is my order?
```

**Example Structured Output:**

```json
{
  "intent": "order_tracking",
  "risk_profile": "medium",
  "priority": "medium",
  "requires_action": true,
  "summary": "User is asking for the status or location of their order.",
  "token_metadata": {
    "estimated_input_tokens": 5,
    "note": "Estimated locally; may differ from provider token counts."
  }
}
```

The actual summary and classification depend on the message and the LLM's analysis.

## Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Backend Framework | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| LLM Provider | Groq |
| Structured Output | Instructor |
| Data Validation | Pydantic |
| Token Estimation | tiktoken |
| API Testing | Pytest |
| API Documentation | Swagger UI |
| Version Control | Git, GitHub |

## API Endpoints

The FastAPI backend provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks whether the API is running |
| POST | `/api/analyze` | Analyzes a customer-support message and returns structured output |

### Health Check

The health endpoint verifies that the backend API is running.

```http
GET /health
```

Example response:

```json
{
  "status": "ok",
  "message": "Ingestion Firewall API is running"
}
```

### Message Analysis

The analysis endpoint accepts a customer-support message.

```http
POST /api/analyze
```

Example request:

```json
{
  "message": "Where is my order?"
}
```

The endpoint returns a validated structured response containing the identified intent, risk profile, priority, action requirement, summary, and token metadata.

## Project Structure

```text
enterprise-structured-ingestion-firewall/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── schemas/
│   │   │   └── ingestion.py
│   │   ├── services/
│   │   │   └── llm_service.py
│   │   └── utils/
│   │       └── token_counter.py
│   │
│   ├── tests/
│   │   └── test_ingestion.py
│   ├── .env.example
│   ├── requirements.txt
│   └── README.md
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── README.md
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure the following tools and accounts are available:

- Python
- Git
- Groq API key
- Internet connection
- A web browser

### 1. Clone the Repository

```bash
git clone https://github.com/deekshitha2206-hue/enterprise-structured-ingestion-firewall.git

cd enterprise-structured-ingestion-firewall
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file from the provided example:

```powershell
copy .env.example .env
```

Open the `.env` file and configure your Groq credentials:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
```

Replace the placeholder API key with your actual Groq API key.

Keep your credentials private. Never upload your actual `.env` file to GitHub.

### 4. Run Backend Tests

From the backend directory, run:

```bash
pytest -q
```

The current schema test suite is expected to report:

```text
4 passed
```

These tests validate the Pydantic schemas and do not make actual LLM requests.

### 5. Start the Backend

From the backend directory, run:

```bash
uvicorn app.main:app --reload --port 8000
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Health check:

```text
http://127.0.0.1:8000/health
```

Swagger API documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Start the Frontend

Open another terminal and navigate to the project root directory.

Run the following command:

```bash
python -m http.server 5500 --bind 127.0.0.1 --directory frontend
```

Open the frontend in your browser:

```text
http://127.0.0.1:5500
```

The frontend uses plain HTML, CSS, and JavaScript, so no separate frontend package installation or build step is required.

## Testing and Validation

The project includes automated tests using Pytest.

The tests verify the Pydantic input and output schemas, including:

- Valid message input.
- Required field validation.
- Allowed intent and risk values.
- Rejection of unexpected fields.

The backend also validates the LLM-generated structured output before returning it to the frontend.

## Important Notes and Limitations

- The application classifies customer-support messages but does not process actual payments or retrieve real order information.
- Token counts are estimated locally using tiktoken and may differ from the LLM provider's actual token usage.
- Pydantic validates the structure and allowed values of the generated output; it does not guarantee factual correctness.
- Schema validation alone does not provide complete protection against prompt injection.
- A valid Groq API key and internet connection are required for LLM processing.
- The current frontend is a lightweight interface for message analysis and does not provide persistent conversation storage.
- CORS is configured for local development and should be restricted before public deployment.
- The current automated tests focus on schema validation rather than live LLM requests.

## Future Enhancements

- Integration with real customer-support and order-management systems.
- User authentication and access control.
- Advanced analytics for customer messages.
- Improved monitoring and logging.
- Expanded automated API and integration testing.
- Support for additional LLM providers.

## Author

**Deekshitha Bikkumalla**

GitHub: [deekshitha2206-hue](https://github.com/deekshitha2206-hue)
