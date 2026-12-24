# AI Research Agent

A single-agent research app: CrewAI + Groq (openai/gpt-oss-120b) + DuckDuckGo + Streamlit.

## Deploy on Streamlit Cloud
1. Choose `app.py` as the main file.
2. In Advanced settings, select Python 3.12.
3. Add this to Secrets:

```toml
GROQ_API_KEY = "your_key_here"
```

Never put your API key in the code or on GitHub.
Always check the sources before using a report.
