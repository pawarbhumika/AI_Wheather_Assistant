# Gemini + LangChain Prompt Chain

## 📌 Project Overview

This project demonstrates how to integrate Google's Gemini AI model with LangChain to build a simple prompt-based application.

It uses LangChain's `ChatPromptTemplate` to create structured prompts, `ChatGoogleGenerativeAI` to interact with the Gemini model, and `StrOutputParser` to convert the model's response into a readable string.

## 🚀 Features

- Integration with Google Gemini AI.
- Uses LangChain for prompt management.
- Accepts dynamic user input through variables.
- Generates concise and practical AI responses.
- Uses output parsing for clean text responses.

## 🛠️ Technologies Used

- Python
- LangChain
- Google Gemini API
- langchain-google-genai
- langchain-core

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/pawarbhumika/AI_Wheather_Assistant.git
```

**2. Navigate to the project directory**

```bash
cd AI_Wheather_Assistant
```

**3. Install the required libraries**

```bash
pip install langchain langchain-google-genai langchain-core
```

## 🔑 API Key Configuration

Get your Google Gemini API key from Google AI Studio.

Set your API key in the Python code:

```python
api_key = "YOUR_GEMINI_API_KEY"
```

**Note:** Never upload your actual API key to GitHub. Use environment variables to keep your credentials secure.

## ▶️ How It Works

1. Initialize the Gemini model using `ChatGoogleGenerativeAI`.
2. Create a structured prompt using `ChatPromptTemplate`.
3. Pass the technology name dynamically through the prompt.
4. Connect the prompt, LLM, and output parser using LangChain's LCEL pipeline.
5. Invoke the chain to generate the response.

## 💻 Example

**Input:**

```python
response = chain.invoke({"technology": "Redis"})
```

**Prompt:**

Give 3 practical uses of Redis in FastAPI backends.

**Output:**

The Gemini model generates three practical use cases of Redis in FastAPI backends.

## 📚 Key Concepts Learned

- Working with Google Gemini API.
- Understanding LangChain components.
- Creating reusable prompt templates.
- Building LLM chains using LCEL.
- Parsing AI model responses.

## 👩‍💻 Author

**Bhoomika Pawar**

GitHub: [@pawarbhumika](https://github.com/pawarbhumika)
