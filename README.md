# Gemini Chat

A Flask-based web application that integrates with Google's Gemini API to provide conversational AI capabilities. The application supports both text and voice input, delivers AI responses via text-to-speech, and maintains conversation context across exchanges.

## 1. Project Overview

This project addresses the need for a lightweight, accessible interface to interact with large language models. It enables users to engage in natural conversations with Gemini without requiring specialized software or technical setup.

The application is designed for scenarios where users need quick access to AI-assisted conversations with minimal configuration. By requiring users to provide their own API key, the application eliminates server-side credential management while maintaining full conversational functionality.

## 2. Key Features

- **Conversational Interface**: Real-time chat interface with persistent conversation context
- **Voice Input**: Browser-based speech recognition using the Web Speech API
- **Text-to-Speech**: AI responses are read aloud using the SpeechSynthesis API
- **Markdown Rendering**: AI responses formatted with Markdown for improved readability
- **Context Awareness**: Conversation history is maintained and sent with each request
- **Serverless-Ready**: Compatible with Vercel serverless deployment

## 3. Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3.7+, Flask 2.3.2 |
| Frontend | HTML5, CSS3, JavaScript (ES6+) |
| AI Integration | Google Gemini API |
| Speech Recognition | Web Speech API (webkitSpeechRecognition) |
| Text-to-Speech | Web Speech API (SpeechSynthesis) |
| External Libraries | Marked.js 4.3.0, Requests 2.31.0 |
| Deployment | Vercel (serverless Python) |

## 4. System Architecture

The application follows a three-tier architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Tier                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Browser (HTML/CSS/JS)                              │    │
│  │  - Chat UI rendering                                │    │
│  │  - Voice input handling                             │    │
│  │  - Text-to-speech synthesis                         │    │
│  │  - Markdown rendering                               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS (REST)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Application Tier                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Flask Server (app.py)                              │    │
│  │  - Static file serving                              │    │
│  │  - API endpoint routing (/api/chat)                 │    │
│  │  - Conversation context building                    │    │
│  │  - Request validation and error handling            │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS (Gemini API)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      External Services                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Google Generative Language API                     │    │
│  │  - gemini-2.0-flash model                           │    │
│  │  - Contextual response generation                   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## 5. API Design & Data Flow

### 5.1 Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serves the chat interface |
| `/health` | GET | Health check endpoint |
| `/version` | GET | Returns application version |
| `/api/chat` | POST | Processes chat messages |

### 5.2 Chat API Specification

**Request**:
```json
POST /api/chat
Content-Type: application/json

{
  "api_key": "string",
  "prompt": "string",
  "history": [
    {"role": "user", "text": "string"},
    {"role": "gemini", "text": "string"}
  ]
}
```

**Response (Success)**:
```json
{
  "response": "AI-generated response text"
}
```

**Response (Error)**:
```json
{
  "error": "Descriptive error message"
}
```

### 5.3 Data Flow Sequence

1. User enters API key and message in the browser
2. Frontend sends message with conversation history to `/api/chat`
3. Flask server validates request parameters
4. Server constructs enhanced prompt with conversation context
5. Server forwards request to Gemini API with API key header
6. Gemini API returns generated response
7. Server extracts text from response and returns to client
8. Frontend renders Markdown-formatted response
9. Frontend triggers text-to-speech synthesis

### 5.4 Context Management

The application maintains conversation context by:
- Storing last 8 message exchanges in client-side memory
- Formatting history as `**User:**` and `**Gemini:**` prompt segments
- Appending new message to context before each API call

## 6. Setup & Installation

### 6.1 Prerequisites

- Python 3.7 or higher
- Gemini API key from Google AI Studio

### 6.2 Installation

Clone the repository:
```bash
git clone https://github.com/Guna-Asher/Gemini-Chat
cd Gemini-Chat
```

Create and activate virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows
```

Install dependencies:
```bash
pip install flask requests
```

### 6.3 Running Locally

```bash
python app.py
```

Access the application at `http://127.0.0.1:5000`

## 7. Usage

1. Enter your Gemini API key in the password field
2. Type a message or click the microphone button for voice input
3. Press Enter or click Send to submit the message
4. AI responses appear in the chat window and are read aloud
5. Use the stop button to halt voice input or speech synthesis

The application maintains conversation context across messages, enabling follow-up questions and contextual responses.

## 8. Project Structure

```
Gemini-Chat/
├── app.py                 # Flask application and API handlers
├── requirements.txt       # Python dependencies
├── vercel.json            # Vercel deployment configuration
├── templates/
│   └── index.html         # Chat interface template
└── static/
    ├── style.css          # UI styling
    └── script.js          # Frontend logic and speech handling
```

### 8.1 File Descriptions

- **app.py**: Main Flask application containing all server-side logic including routing, API integration, and error handling
- **requirements.txt**: Lists Flask and requests as required dependencies
- **vercel.json**: Configures Vercel for Python serverless deployment
- **templates/index.html**: Single-page chat interface with input fields and chat display
- **static/style.css**: Glass-morphism styling with responsive chat layout
- **static/script.js**: Client-side logic for speech recognition, API communication, and text-to-speech

## 9. Future Improvements

### 9.1 Authentication & User Management
- Implement user accounts with persistent API key storage
- Add OAuth integration for Google authentication
- Rate limiting per user to control API usage

### 9.2 Conversation Persistence
- Database integration for conversation history storage
- Export functionality for chat transcripts
- Searchable conversation history

### 9.3 Enhanced AI Features
- Support for multiple Gemini model variants
- System prompt customization per conversation
- Function calling capabilities for external API integration

### 9.4 Accessibility & Internationalization
- Multi-language support for interface and AI responses
- Enhanced screen reader compatibility
- Keyboard navigation improvements

### 9.5 Performance & Scalability
- Response streaming for faster perceived latency
- Caching layer for repeated queries
- WebSocket support for real-time bidirectional communication

---

Powered by Google Gemini API

