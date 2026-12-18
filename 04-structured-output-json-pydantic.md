# Day 5 – AI Engineering: Structured Outputs, JSON & Pydantic

## 1. What Are Structured Outputs?

Until now, we have been sending prompts to an LLM and receiving responses as plain text.

For example, if we ask:

```text
Write an essay about Machine Learning.
```

The LLM returns a paragraph.

This is called **unstructured output** because the response does not follow a predefined data structure.

Unstructured output is easy for humans to read, but difficult for another computer program to process reliably.

### Why is this a problem?

Imagine building an AI agent that receives customer complaints through email.

A customer sends:

```text
Hi, my name is Pratyush.

I purchased an iPhone from your store, but it stopped working.

Please contact me at abc@gmail.com.
My phone number is 82155.

Regards,
Pratyush
```

We want the LLM to extract four fields:

- Name
- Email
- Phone number
- Issue

A normal LLM response might look like this:

```text
Sure! Here is the information:

Name: Pratyush
Email: abc@gmail.com
Phone: 82155
Issue: Electronics
```

The information is correct, but the response is still a string.

If another program needs to extract the phone number, it must parse the text and figure out where the value is.

This creates unnecessary complexity.

**The problem:** Humans can understand paragraphs easily, but programs need predictable data structures to process information reliably.

---

## 2. What Is Structured Output?

Structured output means returning information in a predefined format instead of returning an arbitrary paragraph.

For the customer complaint example, we want:

```json
{
  "name": "Pratyush",
  "email": "abc@gmail.com",
  "phone": 82155,
  "issue": "Electronics"
}
```

Now the information is organized into key-value pairs.

The next program can directly access the required information:

```python
customer_name = data["name"]
customer_email = data["email"]
customer_phone = data["phone"]
customer_issue = data["issue"]
```

No manual paragraph parsing is required.

### Unstructured vs Structured Output

| Unstructured Output | Structured Output |
|---|---|
| Plain text or paragraph | Predefined data format |
| Difficult to parse reliably | Easier to process |
| May contain unnecessary explanations | Contains specified fields |
| Output format can vary | Predictable structure |
| Less convenient for program-to-program communication | Better suited for program-to-program communication |

**Key takeaway:** When an LLM's output will be consumed by another program, structured output is usually preferable.

---

## 3. What Is JSON?

JSON stands for **JavaScript Object Notation**.

It is a lightweight data-interchange format widely used to exchange information between applications, APIs, and services.

JSON is language-independent. Although its name contains JavaScript, it is supported by Python, Java, C++, JavaScript, Go, and many other languages.

### JSON Example

```json
{
  "name": "Pratyush",
  "email": "abc@gmail.com",
  "phone": 82155,
  "issue": "Electronics"
}
```

### Important JSON Rules

1. JSON objects are enclosed in curly braces `{}`.
2. Keys must be strings enclosed in double quotes.
3. Key-value pairs are separated by colons.
4. Multiple pairs are separated by commas.
5. String values must use double quotes.
6. JSON supports strings, numbers, booleans, null, arrays, and nested objects.

Example:

```json
{
  "name": "Pratyush",
  "age": 25,
  "is_customer": true,
  "email": null,
  "skills": ["Python", "Java", "C++"],
  "address": {
    "city": "Kolkata",
    "country": "India"
  }
}
```

### Why Use JSON?

Suppose another program receives the JSON object above.

It can access individual values directly:

```python
data["name"]
data["email"]
data["skills"]
data["address"]["city"]
```

This makes JSON convenient for exchanging structured information.

---

## 4. What Is Pydantic?

**Pydantic is a Python library used for data validation and parsing using Python type annotations.**

In this lecture, Pydantic is used to define exactly what information we expect from the LLM.

For example, we want a customer ticket containing:

- Name: string
- Email: string
- Issue: string

We can define this structure using a Pydantic model.

### Step 1: Import BaseModel

```python
from pydantic import BaseModel
```

`BaseModel` is the base class used to create Pydantic models.

### Step 2: Create a Model

```python
class Ticket(BaseModel):
    name: str
    email: str
    issue: str
```

Here:

- `Ticket` is our custom model.
- `name`, `email`, and `issue` are fields.
- `str` specifies the expected Python data type.

This tells our program what information it expects.

### Step 3: Generate a JSON Schema

```python
schema = Ticket.model_json_schema()

print(schema)
```

`model_json_schema()` generates a JSON Schema describing the model's expected structure.

The schema communicates information such as:

- Required fields
- Field names
- Expected data types

**Important distinction:**

- A Pydantic model defines the expected data structure in Python.
- A JSON Schema describes that structure in a standard schema format.
- JSON is the actual data returned by the LLM.

---

## 5. How to Get Structured Output From an LLM

Let's build the customer complaint example step by step.

### Step 1: Install Dependencies

Using `uv`:

```bash
uv add groq python-dotenv pydantic
```

### Step 2: Import Required Libraries

```python
import os
import json

from groq import Groq
from dotenv import load_dotenv
from pydantic import BaseModel
```

### Step 3: Configure the API Client

```python
load_dotenv()

client = Groq(
    api_key=os.getenv("GROQ_API_KEY")
)
```

### Step 4: Create a Pydantic Model

```python
class Ticket(BaseModel):
    name: str
    email: str
    issue: str
```

This defines the fields we want the LLM to extract.

### Step 5: Generate the Schema

```python
schema = Ticket.model_json_schema()
```

### Step 6: Prepare the Customer Complaint

```python
text = """
Hello, my name is Pratyush.

I purchased an iPhone from your store,
but it has stopped working.

My email is abc@gmail.com.
My address is Delhi.

I also recently broke up with my girlfriend Sheetal.

Please contact me.
"""
```

Notice that the customer has provided additional information, such as an address and a personal detail.

We do not need those fields.

We only want the fields defined in our Pydantic model.

### Step 7: Create the System Prompt

```python
system_prompt = f"""
You are a customer support information extraction assistant.

Extract the required information from the customer ticket.

Return the output in JSON format,
strictly following this schema:

{schema}

Do not include additional fields.
If a required value is missing, do not invent it.
"""
```

The system prompt tells the LLM:

- What its role is.
- What information it should extract.
- That the response must be JSON.
- Which schema it should follow.

### Step 8: Create the User Message

```python
user_message = f"""
Extract the customer information from this ticket:

{text}
"""
```

### Step 9: Create the Messages Array

```python
messages = [
    {
        "role": "system",
        "content": system_prompt
    },
    {
        "role": "user",
        "content": user_message
    }
]
```

### Step 10: Request JSON Output

```python
response = client.chat.completions.create(
    model="YOUR_SUPPORTED_MODEL",
    messages=messages,
    response_format={"type": "json_object"}
)
```

Here, `response_format` requests a JSON object from the model.

The exact model and supported response-format options depend on the provider.

### Step 11: Extract the Response

```python
raw_json = response.choices[0].message.content

print(raw_json)
```

The response should contain JSON similar to:

```json
{
  "name": "Pratyush",
  "email": "abc@gmail.com",
  "issue": "iPhone not working"
}
```

The additional address and girlfriend's name are not included because they are not part of our requested model.

### Step 12: Convert JSON String Into a Python Dictionary

```python
data = json.loads(raw_json)

print(data)
```

`json.loads()` converts a JSON-formatted string into a Python object.

For a JSON object, the resulting Python object is a dictionary.

### Step 13: Access Individual Fields

```python
print(data["name"])
print(data["email"])
print(data["issue"])
```

Now another Python program can access the required information directly.

### Step 14: Validate the Data Using Pydantic

```python
ticket = Ticket.model_validate(data)

print(ticket.name)
print(ticket.email)
print(ticket.issue)
```

Pydantic validates the data against the model.

If the data does not satisfy the expected structure or types, validation can raise a `ValidationError`.

---

## 6. Understanding the Complete Flow

The entire process can be understood through this sequence:

```text
Customer Complaint
        |
        v
     User Prompt
        |
        v
       LLM
        |
        v
  Structured JSON Output
        |
        v
   JSON String Response
        |
        v
    json.loads()
        |
        v
 Python Dictionary
        |
        v
 Pydantic Validation
        |
        v
  Validated Ticket Object
        |
        v
 Other Application / Program
```

The important idea is that we do not want arbitrary text to travel through our application.

We want predictable, structured information that other components can process.

---

## 7. Important Concepts and Technical Clarifications

### A. What Is a Pydantic Model?

A Pydantic model is a Python class that defines the expected structure and validation rules for data.

```python
class User(BaseModel):
    name: str
    age: int
```

It expects a name and an age.

### B. What Is a Schema?

A schema is a description of the expected data structure.

For example:

```python
schema = User.model_json_schema()
```

It describes the fields and their types.

### C. What Does `response_format` Do?

```python
response_format={"type": "json_object"}
```

It requests a JSON object as the response format from a supported model/provider.

However, JSON mode alone does not necessarily enforce every field and type in your Pydantic schema.

You should still validate the response.

Some providers and models also support JSON Schema-based constrained outputs, which can enforce a schema more directly. Their API syntax and capabilities vary.

### D. Difference Between `json.loads()` and `json.dumps()`

| Method | Purpose |
|---|---|
| `json.loads()` | JSON string → Python object |
| `json.dumps()` | Python object → JSON string |
| `json.load()` | JSON file → Python object |
| `json.dump()` | Python object → JSON file |

Example:

```python
import json

# Python dictionary
data = {
    "name": "Pratyush",
    "age": 25
}

# Python dictionary -> JSON string
json_string = json.dumps(data)

# JSON string -> Python dictionary
python_data = json.loads(json_string)
```

### E. Does Pydantic Automatically Make LLM Output Correct?

No.

Pydantic validates the data it receives. It does not guarantee that the LLM extracted the correct real-world information.

For example, the model might return a valid JSON object containing an incorrect email address.

Structural validation and factual correctness are two different things.

---

## 8. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Treating every LLM response as a normal paragraph | Use structured output when downstream code needs predictable fields |
| Forgetting to inherit from `BaseModel` | Define models using `class Ticket(BaseModel)` |
| Forgetting to generate the schema | Use `Ticket.model_json_schema()` |
| Forgetting to mention JSON in the prompt when using JSON mode | Clearly request JSON output |
| Assuming JSON mode enforces every schema rule | Validate the result using Pydantic |
| Accessing JSON string like a dictionary | First use `json.loads()` |
| Assuming every provider supports the same response format | Check the provider's model and API documentation |
| Assuming valid JSON means correct information | Add application-level checks where necessary |

---

## 9. Interview Revision

| Concept | Meaning |
|---|---|
| Structured Output | Data returned in a predefined format |
| Unstructured Output | Free-form text or paragraphs |
| JSON | JavaScript Object Notation |
| Pydantic | Python library for data validation and parsing |
| BaseModel | Base class for defining Pydantic models |
| Schema | Description of expected data structure |
| `model_json_schema()` | Generates JSON Schema from a Pydantic model |
| `json.loads()` | Converts JSON string into a Python object |
| `json.dumps()` | Converts Python object into a JSON string |
| `model_validate()` | Validates data against a Pydantic model |

---

## 10. Interview Questions

**Q1. Why do we need structured outputs in AI Engineering?**

Because LLM responses are often consumed by other programs. Structured outputs make information predictable and easier to process.

**Q2. What is JSON?**

JSON is a lightweight, language-independent data-interchange format used to exchange structured information.

**Q3. What is Pydantic?**

Pydantic is a Python library used to define data models and validate data using type annotations.

**Q4. What is the purpose of `BaseModel`?**

It is the base class used to define Pydantic models and their expected fields.

**Q5. What is the difference between JSON and Pydantic?**

JSON is a data format. Pydantic is a Python library used to define and validate data structures.

**Q6. What is the difference between `json.loads()` and `json.dumps()`?**

`loads()` converts JSON text into a Python object. `dumps()` converts a Python object into JSON text.

**Q7. Does JSON mode guarantee that every required field is present?**

Not necessarily. JSON mode primarily ensures JSON-formatted output. Schema enforcement and application-level validation are separate concerns.

**Q8. Why should we validate LLM responses?**

Because an LLM can return missing fields, incorrect types, or semantically incorrect information even when its response looks structured.

---

## 11. Day 5 Homework – Build an AI Resume Parser

The instructor's homework is to build a mini-project for an HR team.

### Problem Statement

Build an AI-powered resume parser that evaluates how well a candidate matches a job description.

### Input 1: Resume

The user uploads a resume in PDF or Word format.

Use file handling and appropriate document-extraction libraries to read its contents.

### Input 2: Job Requirements

The HR team provides requirements such as:

```text
Required Experience: 2 years

Required Skills:
- Python
- C++
- Java
- JavaScript

Project Requirements:
- At least one Machine Learning project
```

### Expected Tasks

1. Read the resume.
2. Extract relevant information.
3. Identify the candidate's experience.
4. Extract technical skills.
5. Identify relevant projects.
6. Compare the extracted information with the HR requirements.
7. Calculate a candidate-job match percentage.
8. Return the result in structured JSON format.

### Example Expected Output

```json
{
  "candidate_name": "Pratyush",
  "experience_years": 2,
  "skills": [
    "Python",
    "Java",
    "C++",
    "JavaScript"
  ],
  "has_machine_learning_project": true,
  "matched_requirements": [
    "2 years of experience",
    "Python",
    "Java",
    "C++",
    "JavaScript",
    "Machine Learning project"
  ],
  "missing_requirements": [],
  "match_percentage": 100
}
```

The values above are illustrative, not a real candidate assessment.

### Suggested Project Flow

```text
Resume PDF / DOCX
        |
        v
Extract Resume Text
        |
        v
   LLM Processing
        |
        v
Pydantic Structured Output
        |
        v
Extracted Candidate Data
        |
        v
Compare With Job Requirements
        |
        v
Calculate Match Percentage
        |
        v
   Final JSON Result
```

### Important Project Considerations

- Handle missing information instead of inventing it.
- Do not assume a skill is present just because it appears in an unrelated context.
- Define a transparent scoring method for the match percentage.
- Treat the match percentage as a decision-support signal, not an objective probability of hiring success.
- Keep human review in the hiring process.

---

## 12. Golden Rules – Day 5

1. Use plain text when the output is meant for humans to read.
2. Use structured output when another program needs to consume the response.
3. JSON is a widely used format for exchanging structured data.
4. Pydantic helps define and validate the expected data structure.
5. `model_json_schema()` generates a schema from a Pydantic model.
6. `json.loads()` converts JSON text into a Python object.
7. Never assume that valid JSON guarantees factually correct information.
8. Validate LLM responses before using them in downstream application logic.

### What You Should Be Able to Do After Day 5

- Explain why unstructured LLM responses create problems for software applications.
- Explain JSON and its data types.
- Create a Pydantic model.
- Generate a JSON Schema.
- Request JSON output from an LLM.
- Parse JSON into a Python dictionary.
- Validate the parsed data using Pydantic.
- Understand the architecture of a basic AI resume parser.

**Day 5 Learning Goal:** Move from simply receiving LLM responses to building applications that can reliably consume structured LLM outputs.