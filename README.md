# LLM Foundations Setup
Checks Python, Jupyter and model connections.

## Tested setup
- Python: 3.14.11
- Groq, openai/gpt-oss-20b: text returned
- Gemini, gemini-3.1-flash-lite: [text returned / error]
- Ollama, qwen2.5:0.5b: [text returned / error]

## Run it (Windows Command Prompt)
1. py -m venv .venv
2. .venv\Scripts\activate.bat
3. python -m pip install -r requirements.txt
4. python -m ipykernel install --user --name llm-foundations --display-name "Python (LLM Foundations)"
5. Copy .env.example to .env and add your keys.
6. ollama pull qwen2.5:0.5b
7. python -m jupyterlab, then open setup.ipynb.

On macOS or Linux, use python3 -m venv .venv and source .venv/bin/activate.
