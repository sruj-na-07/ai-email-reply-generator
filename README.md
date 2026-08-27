# AI Email Reply Generator 🚀

An AI-powered email assistant that helps users generate context-aware email replies instantly.

This project uses a Spring Boot backend, React frontend, and Chrome Extension to provide AI-generated email responses. The application integrates with the Groq LLM API to generate personalized replies based on email content and selected tone.

---

## Features

- Generate AI-powered email replies
- Generate responses based on email context
- Select different reply tones:
  - Professional
  - Friendly
  - Casual
- Gmail integration using Chrome Extension
- Real-time AI response generation
- Secure API key management using environment variables

---

## Application Architecture

```text
User
 |
React Frontend
 |
Spring Boot Backend
 |
Groq LLM API
 |
Generated Email Reply


Gmail
 |
Chrome Extension
 |
Spring Boot Backend
```

---

## Tech Stack

### Backend

- Java
- Spring Boot
- Spring WebFlux
- REST APIs
- Maven

### Frontend

- React.js
- JavaScript
- HTML
- CSS

### AI Integration

- Groq API
- Large Language Model Integration
- Prompt Engineering
- Context-aware Response Generation

### Browser Extension

- JavaScript
- Chrome Extension APIs

---

## Project Structure

```text
AI Email Reply Generator

├── writer
│   └── Spring Boot Backend
│
├── email-writer-frontend
│   └── React Frontend
│
├── email-writer-extension
│   └── Gmail Chrome Extension
│
└── screenshots
    └── Application Screenshots
```

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone <your-repository-link>
```

---

## Backend Setup

Navigate to backend folder:

```bash
cd writer
```

Configure environment variables:

```properties
GROQ_API_KEY=<your_api_key>

GROQ_API_URL=https://api.groq.com/openai/v1/chat/completions
```

Run Spring Boot application:

```bash
./mvnw spring-boot:run
```

---

## Frontend Setup

Navigate to frontend folder:

```bash
cd email-writer-frontend
```

Install dependencies:

```bash
npm install
```

Run application:

```bash
npm run dev
```

---

## Chrome Extension Setup

1. Open Chrome browser

2. Navigate to:

```text
chrome://extensions
```

3. Enable Developer Mode

4. Click "Load unpacked"

5. Select:

```text
email-writer-extension
```

---

## Screenshots

### AI Email Reply Generation

![Generated Email Reply](screenshots/email-reply-working.png)

### API Testing

![API Testing](screenshots/api%20testing.png)

---

## Future Enhancements

- Deploy application using cloud services
- Add user authentication
- Store generated email history
- Improve AI response customization

---

## Author

**Srujana M R**

GitHub: https://github.com/sruj-na-07