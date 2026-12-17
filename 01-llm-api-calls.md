# AI Engineering – Notes 02: Working with LLM APIs

## 1. Virtual Environment (`venv`)

### What is a Virtual Environment?

A virtual environment is an isolated workspace for a Python project.

It maintains separate dependencies and installed packages so that different projects don't interfere with each other.

### Why do we need it?

Imagine you have two projects:

- Project A requires `groq==2.0`
- Project B requires `groq==4.0`

Installing or upgrading a package globally might create version conflicts.

A virtual environment solves this problem by keeping dependencies separate.

### Example

```text
Project A/
    venv/
    main.py
    requirements.txt

Project B/
    venv/
    main.py
    requirements.txt
```

Each project has its own environment and dependencies.

### Common Commands

**Create a virtual environment:**

```bash
python -m venv venv
```

**Activate it (Windows):**

```bash
venv\Scripts\activate
```

**Activate it (macOS/Linux):**

```bash
source venv/bin/activate
```

**Deactivate it:**

```bash
deactivate
```

**Install a package:**

```bash
pip install groq
```

**Check installed packages:**

```bash
pip list
```

**Save dependencies:**

```bash
pip freeze > requirements.txt
```

**Install dependencies from a file:**

```bash
pip install -r requirements.txt
```

### Important Points

- Create a separate virtual environment for each project.
- Activate it before installing packages or running your project.
- Never upload your `venv` folder to GitHub.
- Add `venv/` to `.gitignore`.

**Remember:** A virtual environment isolates project dependencies. It does not create a completely separate operating system or machine.

---

## 2. What is an LLM API Call?

### Understanding the Concept

An LLM (Large Language Model) API allows your application to communicate with an AI model through code.

For example, instead of manually opening ChatGPT and typing a question, you can send that question through a Python program.

### Website vs API

**Using an AI website:**

```text
Open ChatGPT
     ↓
Type a question
     ↓
AI processes the question
     ↓
Receive an answer
```

**Using an LLM API:**

```text
Python Application
       ↓
Send API Request
       ↓
LLM Provider
       ↓
AI Model Processes Request
       ↓
API Response
       ↓
Python Application
       ↓
Display Answer
```

### Why do we use APIs?

APIs allow developers to integrate AI capabilities into their own applications.

Examples:

- AI chatbots
- Resume analyzers
- Document summarizers
- AI-powered search
- Customer support assistants
- Code generation tools

**Remember:** An API acts as a communication bridge between your application and an AI model.

---

## 3. Four Essential Components of an LLM API Call

Before making an LLM API request, we generally need four things:

1. API Key
2. Client
3. Model
4. Messages

### 3.1 API Key – Authentication

An API key is a unique credential used to authenticate your application with an API provider.

Think of it as a password that proves your application has permission to access the service.

Without a valid API key, the provider may reject your request.

**Example:**

```python
API_KEY = "your_api_key"
```

However, never hardcode real API keys directly into your Python files.

Instead, store them in a `.env` file.

**.env file:**

```env
GROQ_API_KEY=your_api_key_here
```

Load the key using `python-dotenv`:

```python
from dotenv import load_dotenv
import os

load_dotenv()

API_KEY = os.getenv("GROQ_API_KEY")
```

**Why use `.env`?**

- Keeps sensitive credentials outside your source code.
- Makes configuration easier.
- Reduces the risk of accidentally exposing API keys on GitHub.

Add the following to `.gitignore`:

```text
.env
venv/
__pycache__/
```

### 3.2 Client – Establishing the Connection

A client is an object provided by an SDK that helps your application communicate with an API.

SDK = Software Development Kit.

Instead of manually handling HTTP requests, authentication headers, and API communication, the SDK provides convenient methods.

**Example using Groq:**

```python
from groq import Groq

client = Groq(api_key=API_KEY)
```

Here:

- `Groq` is the client class.
- `api_key` provides authentication.
- `client` is the object used to make API requests.

**Remember:** The API key authenticates your application, while the client provides methods to communicate with the API.

### 3.3 Model – Choosing the AI Brain

A model is the actual AI system that processes your input and generates a response.

Examples of model families include:

- Llama
- GPT
- Claude
- Gemini

Example model identifier:

```python
model = "llama-3.3-70b-versatile"
```

The model identifier must be supported by the provider and specified correctly.

### What does 7B, 70B, or 405B mean?

B stands for Billion parameters.

Parameters are values learned by a model during training.

For example:

- 7B = Approximately 7 billion parameters.
- 70B = Approximately 70 billion parameters.
- 405B = Approximately 405 billion parameters.

Generally, larger models have greater capacity, but they are not automatically better for every task.

They may also require more computational resources and have higher inference costs or latency.

**Remember:** The model determines which AI system processes your request.

### 3.4 Messages – The Conversation

Messages contain the actual instructions and information sent to the LLM.

The API generally expects messages in a list format.

Each message contains two important fields:

- `role`
- `content`

**Example:**

```python
messages = [
    {
        "role": "user",
        "content": "What is Artificial Intelligence?"
    }
]
```

Even if there is only one message, it is placed inside a list.

**Remember:** Messages tell the model what you want it to process.

---

## 4. Understanding the Three Main Message Roles

There are three commonly used roles in chat-based LLM APIs.

### 4.1 System

Defines instructions about how the AI should behave.

Example:

```python
{
    "role": "system",
    "content": "You are a Python teacher. Explain concepts simply."
}
```

Purpose:
- Defines the assistant's behavior.
- Sets instructions and response guidelines.
- Provides context about the task.

### 4.2 User

Contains the input or question provided by the user.

Example:

```python
{
    "role": "user",
    "content": "Explain Python functions."
}
```

Purpose:
- Provides questions.
- Supplies information.
- Requests an action.

### 4.3 Assistant

Contains the response generated by the AI.

Example:

```python
{
    "role": "assistant",
    "content": "A Python function is a reusable block of code."
}
```

Purpose:
- Stores the AI's previous responses.
- Helps maintain conversation history.

### Quick Comparison

| Role | Purpose |
|---|---|
| System | Defines AI behavior |
| User | Provides input |
| Assistant | Contains AI responses |

---

## 5. Context – How Does an LLM Remember Previous Messages?

An LLM does not automatically remember every previous API request.

To maintain a conversation, the application generally sends previous messages along with the new question.

This is called providing conversational context.

### Example

Suppose the conversation is:

```text
User:
Who is Virat Kohli?

Assistant:
Virat Kohli is an Indian cricketer.

User:
What is his age?
```

The model needs the previous conversation to understand that "his" refers to Virat Kohli.

### How do we provide context?

We send the previous messages again as part of the new API request.

```python
messages = [
    {
        "role": "user",
        "content": "Who is Virat Kohli?"
    },
    {
        "role": "assistant",
        "content": "Virat Kohli is an Indian cricketer."
    },
    {
        "role": "user",
        "content": "What is his age?"
    }
]
```

Now the model has the necessary context to answer the follow-up question.

### Important Points

- Previous messages help the model understand follow-up questions.
- Conversation history must generally be managed by your application.
- More conversation history means more input tokens.
- Very long conversations may need summarization or context management.

**Remember:** Context is information provided to the model so it can understand the current request in relation to previous interactions.

---

## 6. Understanding the API Response

After sending a request, the API returns a response object.

This object contains more than just the generated answer.

Two important components are:

### 6.1 Choices

Contains the generated response or responses from the model.

In a chat completion response, the first generated answer is generally accessed using:

```python
response.choices[0].message.content
```

Understanding the syntax:

| Expression | Meaning |
|---|---|
| `response` | Complete API response object |
| `choices` | Available generated choices |
| `[0]` | Access the first choice |
| `message` | Message generated by the model |
| `content` | Actual text response |

Example:

```python
answer = response.choices[0].message.content

print(answer)
```

### 6.2 Usage

Contains token usage information.

A token is a small unit of text processed by an LLM.

Tokens can represent:
- A complete word
- Part of a word
- Punctuation
- Other text units

Usage information commonly includes:

- Prompt tokens: Tokens used in the input.
- Completion tokens: Tokens generated in the response.
- Total tokens: Combined input and output tokens.

Why is this important?

- Helps estimate API costs.
- Helps monitor token consumption.
- Helps manage model context limits.

**Remember:** Choices contain generated responses, while usage provides token consumption information.

---

## 7. Complete LLM API Request Flow

Let's connect everything we have learned.

```text
1. API KEY
   ↓
   Authenticates the application

2. CLIENT
   ↓
   Establishes API communication

3. MODEL
   ↓
   Selects the AI model

4. MESSAGES
   ↓
   Provides instructions and user input

5. API REQUEST
   ↓
   Sends the request to the provider

6. LLM
   ↓
   Processes the messages

7. API RESPONSE
   ↓
   Returns the generated output

8. CHOICES
   ↓
   Contains the generated answer

9. FINAL ANSWER
   ↓
   response.choices[0].message.content
```

---

## 8. Complete Python Workflow

A typical Python application making an LLM API call follows these steps:

1. Import required libraries.
2. Load environment variables from `.env`.
3. Read the API key.
4. Create the API client.
5. Select the model.
6. Prepare the messages.
7. Send the API request.
8. Receive the response.
9. Extract and print the answer.

### Example: Making Your First LLM API Call

```python
import os
from dotenv import load_dotenv
from groq import Groq

# Step 1: Load environment variables
load_dotenv()

# Step 2: Read API key
API_KEY = os.getenv("GROQ_API_KEY")

if not API_KEY:
    raise ValueError("GROQ_API_KEY is missing!")

# Step 3: Create client
client = Groq(api_key=API_KEY)

# Step 4: Select model
MODEL = "llama-3.3-70b-versatile"

# Step 5: Prepare messages
messages = [
    {
        "role": "system",
        "content": "You are a helpful AI assistant."
    },
    {
        "role": "user",
        "content": "Explain Artificial Intelligence in simple words."
    }
]

# Step 6: Send API request
response = client.chat.completions.create(
    model=MODEL,
    messages=messages
)

# Step 7: Extract response
answer = response.choices[0].message.content

# Step 8: Print answer
print(answer)
```

**Note:** Model availability and identifiers can change. Always check the provider's current model documentation.

---

## 9. Common Mistakes to Avoid

### Mistake 1: Using `prompt` instead of `content`

Incorrect:

```python
messages = [
    {
        "role": "user",
        "prompt": "Explain AI"
    }
]
```

Correct:

```python
messages = [
    {
        "role": "user",
        "content": "Explain AI"
    }
]
```

For the chat-completions format used in this example, use `content` inside each message.

### Mistake 2: Forgetting to activate the virtual environment

Packages may not be available if you are using the wrong Python environment.

Solution:

```bash
venv\Scripts\activate
```

### Mistake 3: Hardcoding API keys

Never expose real API keys in your Python files or GitHub repositories.

Solution: Use `.env` and `.gitignore`.

### Mistake 4: Using an incorrect model name

An unsupported or incorrect model identifier can cause an API error.

Solution: Verify the exact model name in the provider's documentation.

### Mistake 5: Sending only the latest message when context is required

The model may not understand follow-up questions without previous conversation history.

Solution: Include the relevant previous messages.

---

## 10. Debugging Mindset

When your Python program fails, don't randomly change the code.

Follow a systematic debugging approach.

1. Read the complete error message.
2. Identify the line where the error occurred.
3. Check variable names and values.
4. Verify imports and installed packages.
5. Check API key and model name.
6. Check the request format.
7. Test smaller sections of code.
8. Fix one problem at a time.

### Common API Errors

| Error | Possible Reason |
|---|---|
| Authentication Error | Invalid or missing API key |
| Model Not Found | Incorrect or unavailable model name |
| Rate Limit Error | Too many API requests |
| Connection Error | Network or provider connectivity issue |
| Bad Request | Incorrect request parameters or message format |

**Remember:** Debugging is not about guessing the solution. It is about identifying the actual cause of the problem.

---

# Interview Revision – Quick Recap

| Concept | One-Line Explanation |
|---|---|
| Virtual Environment | Isolates dependencies for each Python project |
| API Key | Authenticates an application with an API |
| Client | Provides methods to communicate with an API |
| Model | AI system that processes input and generates output |
| Messages | List containing conversation instructions and content |
| System Role | Defines the AI's behavior |
| User Role | Contains the user's input |
| Assistant Role | Contains the AI's response |
| Context | Previous information provided to help understand the current request |
| Choices | Contains generated model responses |
| Usage | Provides token consumption statistics |
| Tokens | Units of text processed by an LLM |
| SDK | Software Development Kit that simplifies API integration |

## Golden Rules

1. Use a separate virtual environment for every Python project.
2. Never expose API keys on GitHub.
3. Understand the difference between API Key, Client, and Model.
4. Every message has a role and content in this chat-completions format.
5. Previous messages provide context for follow-up questions.
6. Understand how to extract the generated answer from the response object.
7. Don't memorize code. Understand why each component exists.

---

# Practice Questions

Test your understanding before moving to the next topic.

1. Why do we need a virtual environment in Python?
2. What is the difference between an API and an SDK?
3. What is the purpose of an API key?
4. What does the client object do?
5. What is a model in an LLM API?
6. What is the difference between system, user, and assistant roles?
7. Why are messages passed as a list?
8. How does an LLM understand follow-up questions?
9. What is the difference between choices and usage?
10. What does `response.choices[0].message.content` return?
11. Why should API keys be stored in `.env`?
12. What happens if previous conversation messages are not included in a follow-up API request?

**Learning Goal:** Be able to explain the complete journey of a user question from your Python application to an LLM and back, without looking at the code.