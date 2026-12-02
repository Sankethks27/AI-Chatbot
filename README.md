# AI Chatbot 🤖

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white)
![Model](https://img.shields.io/badge/Model-GPT--4o-008080)

A simple command-line AI chatbot built with **Python** and the **OpenAI API**. It uses the **GPT-4o** model to generate conversational responses and remembers earlier messages within the current session.

## Features

- **AI-powered responses:** Send prompts to GPT-4o through the OpenAI API.
- **Conversation context:** Retain user and assistant messages in memory to support follow-up questions.
- **Interactive terminal chat:** Enter messages and receive replies directly in the command line.
- **Lightweight implementation:** A single Python script with the OpenAI Python library.

## Tech Stack

- **Language:** Python
- **API/SDK:** OpenAI Python SDK
- **AI Model:** GPT-4o
- **Interface:** Command-line interface (CLI)

## Project Structure

```text
AI-Chatbot/
├── main.py       # Chatbot logic and interactive CLI
└── README.md     # Project documentation
```

## Getting Started

### Prerequisites

- Python 3 installed
- An OpenAI API key with access to the GPT-4o model
- Internet access to call the OpenAI API

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Sankethks27/AI-Chatbot.git
   cd AI-Chatbot
   ```

2. Install the required Python package:

   ```bash
   python -m pip install openai
   ```

3. Configure your OpenAI API key in `main.py` by replacing the placeholder:

   ```python
   key = "Enter Your API Key"
   ```

   **Security note:** Do not commit a real API key to GitHub. For a safer setup, update the script to read `OPENAI_API_KEY` from an environment variable instead.

4. Run the chatbot:

   ```bash
   python main.py
   ```

## Example Interaction

```text
Assistant: Hi I am Assistant, How may I help you

What is Python?
User: What is Python?
Assistant: Python is a high-level programming language...
```

The chatbot continues accepting messages until you terminate the program (for example, with **Ctrl+C**). The current implementation does not have an `exit` command.

## How It Works

1. The program creates an OpenAI client with the configured API key.
2. Each user input is appended to an in-memory `messages` list.
3. The complete list is sent to the OpenAI Chat Completions API using `gpt-4o`.
4. The assistant's reply is appended to the same list and printed in the terminal.
5. The process repeats, preserving context until the program stops.

## Current Limitations

- Conversation history is stored only in memory and resets when the script restarts.
- The chatbot requires network connectivity and API access; API usage may incur charges.
- API errors are not yet handled in the script.
- There is no built-in exit command or graphical interface.

## Possible Improvements

- Move API key configuration to an environment variable.
- Add an `exit` command and graceful error handling.
- Save and reload conversation history.
- Add a simple web interface.

## Author

Developed by [Sankethks27](https://github.com/Sankethks27).

## Repository

[View the source code on GitHub](https://github.com/Sankethks27/AI-Chatbot)

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
