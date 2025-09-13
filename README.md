# Conversation Management & Classification using Groq API

This repository contains my assignment implementation for:
- **Task 1:** Conversation History Management with Summarization
- **Task 2:** JSON Schema Classification & Structured Information Extraction

The project uses the **Groq API** with OpenAI-compatible SDK to demonstrate:
- Managing and truncating conversation history
- Automatic summarization after every `k` runs
- JSON schema-based chat classification (extracting details like name, email, phone, age, location)

---

## 🚀 Features

### ✅ Task 1: Conversation Management
- Maintains a running chat history
- Truncates history by:
  - Last **n conversation turns**
  - Character/word length
- Performs **periodic summarization** (e.g., every 3rd run)
- Stores both raw and summarized versions of history

### ✅ Task 2: JSON Schema Classification
- Defines a JSON schema to extract 5 details:
  - Name  
  - Email  
  - Phone  
  - Location  
  - Age
- Uses **OpenAI function calling** (Groq API compatible)
- Validates structured outputs against schema

---

## ⚙️ Setup
