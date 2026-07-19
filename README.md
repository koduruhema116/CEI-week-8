# 🤖 Single Agent Pipeline Project

A simple AI Smart Assistant built as part of the **Celebal Technologies Week 8 Assignment**.

## 📌 Problem Statement

Build a **Single-Agent Smart Assistant** that:

- Understands user queries
- Routes tasks based on user intent
- Uses tools when required
- Returns structured JSON responses

---

## 🚀 Features

- 🧮 Calculator Tool
- 🔑 Keyword Extraction Tool
- 🤖 General Query Handling
- 🔀 Conditional Routing
- ⚠️ Error Handling
- 📦 JSON Response Format
- 💬 Interactive Mode

---

## 📂 Project Structure

```
Single-Agent-Pipeline/
│── week_8_assignment.ipynb
├── README.md
```

---

## 🛠️ Tools Used

- Python 3
- Google Colab

---

## ⚙️ Implemented Tools

### 1️⃣ Calculator Tool

Evaluates mathematical expressions.

Example:

```
Input:
Calculate 20 + 5

Output:
{
    "type": "calculation",
    "result": "25"
}
```

---

### 2️⃣ Keyword Extraction Tool

Extracts important keywords from the given text.

Example:

```
Input:
Extract keywords from Artificial Intelligence is transforming industries

Output:
{
    "type": "keywords",
    "result": [
        "artificial",
        "intelligence",
        "transforming",
        "industries"
    ]
}
```

---

### 3️⃣ General Query Handler

Handles queries that do not require any tool.

Example:

```
Input:
What is Machine Learning?

Output:
{
    "type": "general",
    "result": "Machine learning is a branch of Artificial Intelligence that enables computers to learn from data."
}
```

---

## 🧠 Agent Workflow

```
            User Query
                 │
                 ▼
        Convert to Lowercase
                 │
                 ▼
      Check Query Intent
        │           │
        │           │
        ▼           ▼
 Calculator    Keyword Extractor
        │           │
        └──────┬────┘
               ▼
      General Response
               │
               ▼
      Return JSON Output
```

---

## 📦 JSON Output Format

```json
{
  "type": "calculation / keywords / general / error",
  "result": "..."
}
```

---

## 🧪 Sample Test Cases

### Calculation

```
Input:
Calculate 15 + 10

Output:
{
    "type": "calculation",
    "result": "25"
}
```

### Keyword Extraction

```
Input:
Extract keywords from Artificial Intelligence is transforming industries

Output:
{
    "type": "keywords",
    "result": [
        "artificial",
        "intelligence",
        "transforming",
        "industries"
    ]
}
```

### General Query

```
Input:
What is Machine Learning?

Output:
{
    "type": "general",
    "result": "Machine learning is a branch of Artificial Intelligence that enables computers to learn from data."
}
```

---

## ▶️ How to Run

1. Open the notebook in Google Colab.
2. Run all the cells.
3. Execute the test cases.
4. Use Interactive Mode to enter your own queries.
5. Type `exit` to stop the program.

---

## 📈 Assignment Requirements Covered

- ✅ Agent Logic
- ✅ Conditional Routing
- ✅ Calculator Tool Integration
- ✅ Keyword Extraction Tool Integration
- ✅ JSON Response Format
- ✅ Error Handling
- ✅ Interactive Mode

---

## 👨‍💻 Author

**Hema**

Celebal Technologies – Week 8 Assignment
