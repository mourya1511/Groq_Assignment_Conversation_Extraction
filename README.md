# Groq Assignment: Conversation Extraction

## Overview
This project demonstrates **chat conversation extraction and JSON parsing** using the **Groq API**. The notebook extracts structured user information and performs summarization on chat history.

## Features
- Extracts user info: name, email, phone, location, age
- JSON schema validation
- Periodic k-th run chat summarization
- Sample chats included
- Visible outputs for verification

## Usage
1. Open the Colab notebook.
2. Set your **Groq API key** in the notebook.
3. Run all cells to see extraction and summarization in action.

## Sample Chats
- "Hi, I'm John Doe. My email is john@example.com. I live in New York. Phone: 1234567890. Age: 25."
- "Hello, my name is Alice Smith. Contact: alice.smith@gmail.com. Phone: 9876543210. Age: 30."
- "Hey, I'm Bob. Email: bob@test.com. Phone: 1122334455. Location: Chicago. Age: 22."

## JSON Schema
```json
{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "email": {"type": "string", "format": "email"},
    "phone": {"type": "string"},
    "location": {"type": "string"},
    "age": {"type": "integer", "minimum": 0, "maximum": 120}
  },
  "required": ["name"],
  "additionalProperties": false
}
