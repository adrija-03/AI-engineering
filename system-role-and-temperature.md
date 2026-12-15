# Day 3 – AI Engineering: System Role & Temperature

## 1. System Role

### What is a System Role?

A system role defines how an LLM should behave, what role it should take, and how it should respond.

In simple words:

**System Role = Instructions that define the AI's behavior.**

It helps us customize the behavior of the same LLM for different tasks without changing the underlying model.

### Example

```python
messages = [
    {
        "role": "system",
        "content": "You are a senior software architect."
    },
    {
        "role": "user",
        "content": "Explain microservices architecture."
    }
]
```

Here:
- `system` tells the LLM to behave like a senior software architect.
- `user` contains the actual question.
- The LLM generates an answer following the system instructions.

### Same LLM, Different System Roles

We can use the same LLM for different purposes by changing its system instructions.

**Example 1: Software Architect**

```python
{
    "role": "system",
    "content": "You are a senior software architect. Explain system design concepts with practical examples."
}
```

**Example 2: Python Teacher**

```python
{
    "role": "system",
    "content": "You are a Python teacher. Explain programming concepts in simple language."
}
```

**Example 3: Code Reviewer**

```python
{
    "role": "system",
    "content": "You are an experienced code reviewer. Identify bugs, performance issues, and suggest improvements."
}
```

### How Does It Work?

```text
          Same LLM
             |
     -------------------
     |        |        |
  System   System   System
  Role 1   Role 2   Role 3
     |        |        |
  Architect Teacher  Reviewer
     |        |        |
     -------------------
             |
    Different responses
    based on instructions
```

### Important Points

- System instructions guide the model's behavior.
- They can define the role, tone, response format, and constraints.
- The same model can perform different tasks using different instructions.
- System instructions do not change the model's underlying training or permanently transform it into another model.
- System instructions guide behavior but do not guarantee that the model will always follow them perfectly.

---

## 2. Understanding Message Roles

In chat-based LLM APIs, messages commonly use three roles.

| Role | Meaning | Purpose |
|---|---|---|
| `system` | Instructions | Defines the AI's behavior |
| `user` | User input | Contains the question or request |
| `assistant` | AI response | Contains the model's generated answer |

### Example

```python
messages = [
    {
        "role": "system",
        "content": "You are a helpful Python teacher."
    },
    {
        "role": "user",
        "content": "What is a Python function?"
    }
]
```

The assistant then generates a response based on the system instructions and user input.

**Remember:**
- System = Instructions
- User = Input
- Assistant = Response

---

## 3. Temperature

### What is Temperature?

Temperature is a parameter that controls the randomness of an LLM's token generation.

In simple words:

**Temperature = Controls how predictable or varied the model's responses can be.**

It influences how the model selects the next token while generating a response.

### Understanding Temperature Values

Consider these illustrative values:

| Temperature | General Behaviour |
|---|---|
| 0 | More predictable and consistent |
| 0.3 | Lower randomness |
| 0.7 | Moderate randomness |
| 1.0 | More variation |
| 1.5 | Higher randomness |
| 2.0 | Very high randomness, if supported |

The exact effect depends on the model and provider.

### Visual Understanding

```text
LOW TEMPERATURE
       |
       ↓
More predictable responses
Less variation
       |
       ↓
HIGH TEMPERATURE
       |
       ↓
More varied responses
Less predictable output
```

### Example: Low Temperature

Question: What is 2 + 2?

With a low temperature, the model is more likely to produce consistent answers.

```text
2 + 2 = 4
```

Useful for:
- Technical explanations
- Structured output
- Classification
- Predictable responses
- Code-related tasks

### Example: Higher Temperature

Question: Suggest a creative name for an AI startup.

With a higher temperature, the model may generate more varied suggestions.

```text
1. NeuralNest
2. BrainForge
3. Cognify
4. ThinkSphere
5. IntelliFlow
```

Useful for:
- Brainstorming
- Storytelling
- Creative writing
- Generating names
- Exploring different ideas

### Important Technical Point

Temperature affects the probability distribution used during token generation.

- Lower temperature makes the model favor higher-probability tokens more strongly.
- Higher temperature makes lower-probability alternatives relatively more likely.

Higher temperature does not necessarily mean better creativity or better answers.

Also, temperature `0` does not guarantee perfectly deterministic output across all providers and execution environments.

---

## 4. System Role vs Temperature

Both influence the model's output, but they control different things.

| System Role | Temperature |
|---|---|
| Defines how the AI should behave | Controls randomness in token generation |
| Answers: Who are you? | Answers: How varied should your responses be? |
| Defines instructions and constraints | Influences token selection |
| Example: Act as a software architect | Example: Use a low temperature |

### Example

Suppose we want an AI to act as a senior software architect and explain system design.

**System Role:**

```python
{
    "role": "system",
    "content": "You are a senior software architect. Explain concepts professionally with practical examples."
}
```

**Temperature:**

```python
temperature=0.3
```

Here:
- System role defines the AI's behavior.
- Temperature controls the randomness of its responses.

They work together to influence the final output.

---

## 5. Implementing System Role and Temperature in Python

Let's implement both concepts using the Groq SDK.

### Step 1: Import Libraries

```python
import os
from dotenv import load_dotenv
from groq import Groq
```

### Step 2: Load API Key

```python
load_dotenv()

API_KEY = os.getenv("GROQ_API_KEY")

client = Groq(api_key=API_KEY)
```

### Step 3: Select Model

```python
model = "llama-3.3-70b-versatile"
```

### Step 4: Define Messages

```python
messages = [
    {
        "role": "system",
        "content": "You are a senior software architect. Explain concepts with practical examples."
    },
    {
        "role": "user",
        "content": "Explain microservices architecture."
    }
]
```

### Step 5: Make the API Call

```python
response = client.chat.completions.create(
    model=model,
    messages=messages,
    temperature=0.3
)
```

### Step 6: Extract the Answer

```python
answer = response.choices[0].message.content

print(answer)
```

### Complete Code

```python
import os
from dotenv import load_dotenv
from groq import Groq

# Load environment variables
load_dotenv()

# Get API key
API_KEY = os.getenv("GROQ_API_KEY")

if not API_KEY:
    raise ValueError("API key not found!")

# Create client
client = Groq(api_key=API_KEY)

# Select model
model = "llama-3.3-70b-versatile"

# Define messages
messages = [
    {
        "role": "system",
        "content": "You are a senior software architect. Explain concepts with practical examples."
    },
    {
        "role": "user",
        "content": "Explain microservices architecture."
    }
]

# Make API request
response = client.chat.completions.create(
    model=model,
    messages=messages,
    temperature=0.3
)

# Extract response
answer = response.choices[0].message.content

print(answer)
```

**Note:** Always verify the current model identifier and supported temperature range in the API provider's documentation.

---

## 6. Important Commands

### Install Dependencies

Using `uv`:

```powershell
uv add groq python-dotenv
```

This installs the packages and records dependencies in your project's `pyproject.toml`.

### Run the Python File

```powershell
python system_temperature.py
```

### Check Installed Packages

```powershell
uv pip list
```

---

## 7. Common Mistakes

### Mistake 1: Confusing System Role with User Role

Incorrect understanding:

System role contains the user's question.

Correct understanding:

- System defines instructions.
- User provides the question.

### Mistake 2: Thinking Temperature Controls Intelligence

Temperature does not increase the model's intelligence or knowledge.

It changes the randomness of token selection.

### Mistake 3: Assuming Higher Temperature Always Means Better Creativity

A higher temperature can generate more varied responses, but it can also produce irrelevant or less coherent output.

### Mistake 4: Assuming Temperature 0 Guarantees the Same Response Every Time

A low temperature generally improves consistency, but exact reproducibility is not guaranteed in every environment.

### Mistake 5: Using Unsupported Temperature Values

Not every model supports the same temperature range.

Always check the model's API documentation.

---

## 8. Interview Revision

### Quick Recap

| Concept | Explanation |
|---|---|
| System Role | Defines the behavior and instructions of an LLM |
| User Role | Contains the user's input |
| Assistant Role | Contains the model's response |
| Temperature | Controls randomness during token generation |
| Low Temperature | Generally produces more predictable responses |
| High Temperature | Generally produces more varied responses |
| System + Temperature | Work together to influence model output |

### Interview Questions

**Q1. What is a system role in an LLM?**

A system role provides instructions that define how an LLM should behave, including its role, tone, and response constraints.

**Q2. Can the same LLM behave differently for different tasks?**

Yes. We can change the system instructions to guide the same model to behave as a teacher, developer, architect, or code reviewer.

**Q3. What is temperature in an LLM?**

Temperature is a parameter that controls the randomness of token selection during text generation.

**Q4. What happens when temperature is low?**

The model generally favors higher-probability tokens more strongly, producing more predictable responses.

**Q5. What happens when temperature is high?**

The model considers a wider range of possible tokens, producing more varied and less predictable responses.

**Q6. What is the difference between system role and temperature?**

System role defines how the model should behave, whereas temperature influences how randomly it generates its responses.

**Q7. Which temperature would you use for a factual technical explanation?**

Generally, a lower temperature because we want consistent and predictable responses.

**Q8. Which temperature would you use for brainstorming?**

A relatively higher temperature because we want more varied ideas.

---

## 9. Practice Tasks

Try implementing these yourself without copying the complete code.

### Task 1: Change the System Role

Create three different system roles:

- Python Teacher
- Senior Software Developer
- Technical Interviewer

Ask the same question to all three and compare their responses.

### Task 2: Experiment with Temperature

Keep the system role and user question exactly the same.

Try:

```python
temperature=0.2
```

Then:

```python
temperature=0.7
```

Finally:

```python
temperature=1.2
```

Compare the responses.

Observe:
- How much do the answers vary?
- Does the response become more creative?
- Does it become less focused?
- Which temperature gives the most useful answer?

Only use values supported by your selected model.

### Task 3: Combine Both Concepts

Create an AI interviewer.

System instruction:

"You are a strict technical interviewer conducting a Python interview. Ask one question at a time and evaluate the candidate's answers."

Use a relatively low temperature and test the behavior.

---

## 10. Golden Rules

1. System Role = WHO the LLM should behave as.
2. Temperature = HOW randomly the LLM generates responses.
3. Lower temperature generally means more predictable output.
4. Higher temperature generally means more varied output.
5. System instructions guide behavior but do not change the underlying model.
6. Temperature does not control intelligence.
7. Always check the supported temperature range for your model.

**Learning Goal:** Understand how system instructions and temperature influence LLM behavior, and be able to experiment with both through Python API calls.