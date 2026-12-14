# Persona-Based AI Assistant

A conversational AI assistant that replicates the communication style, personality, and response patterns of an EdTech company owner using Google's Gemini API and few-shot prompting.

The assistant understands student queries, adapts to their language, and generates context-aware responses while maintaining a consistent conversational persona.

## Overview

This project explores how **System Instructions and Few-Shot Prompting** can be used to build an AI assistant that communicates with a predefined personality.

Instead of behaving like a generic chatbot, the assistant follows a carefully designed system prompt containing personality guidelines, tone instructions, language preferences, and real-world conversation examples.

It also simulates a human-like typing experience by introducing response delays and displaying generated messages character by character.

## Features

- **Persona-Based Responses:** Maintains a predefined personality and communication style.
- **Few-Shot Prompting:** Uses conversation examples to guide response generation.
- **Multilingual Communication:** Responds in the same language as the user's input, including Hindi, English, and Hinglish.
- **Context-Aware Tone:** Adapts responses based on the situation, whether technical doubts, casual conversations, complaints, suggestions, or motivation.
- **Natural Expressions:** Uses conversational expressions such as "Hanji" where contextually appropriate.
- **Structured JSON Output:** Generates responses in a consistent JSON format.
- **Typing Simulation:** Introduces dynamic delays and character-by-character output to simulate human typing.

## Tech Stack

- **Python** – Application development
- **Google Gemini API** – AI-powered response generation
- **Gemini 2.5 Flash** – Language model
- **python-dotenv** – Environment variable management
- **JSON** – Structured response handling

## Project Structure

```text
persona-ai-assistant/
│
├── main.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd persona-ai-assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 5. Run the Application

```bash
python main.py
```

Enter your query in the terminal and receive a persona-based AI response.

## How It Works

The application follows a simple response-generation pipeline:

1. **User Input:** Accepts a query through the terminal.
2. **Prompt Processing:** Sends the query along with system instructions and few-shot examples to Gemini.
3. **Response Generation:** Gemini analyses the query and generates a response according to the defined persona.
4. **JSON Parsing:** Extracts the generated response from the structured JSON output.
5. **Typing Simulation:** Introduces a dynamic delay and prints the response character by character.

## Prompt Engineering Approach

The core of this project is its system prompt.

The prompt defines:

- Persona and identity.
- Communication style and personality.
- Language consistency.
- Context-based tone selection.
- Behavioural constraints.
- Few-shot input/output examples.
- Structured response formatting.

Few-shot prompting helps the model understand not only what to respond but also how to communicate.

## Learning Outcomes

Through this project, I explored:

- System prompting and instruction hierarchy.
- Few-shot prompting techniques.
- Persona-based AI application development.
- Gemini API integration using Python.
- Structured JSON generation and parsing.
- Environment variable management.
- Simulating conversational typing behaviour.

## Author

**Kumar**

Built as a hands-on exploration of prompt engineering and persona-based conversational AI.

---

_This project is an experimental AI implementation. Generated responses are model-produced simulations and should not be treated as actual statements or commitments from the represented person._
