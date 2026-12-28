# Document Q&A with an LLM

A small beginner-friendly app that lets you ask questions about a PDF or TXT document. It extracts document text, selects a few relevant passages, and asks an OpenAI model to answer from those passages.

## Run it locally

You need Python 3.10 or newer and an OpenAI API key.

1. Clone this repository and open its folder in a terminal.
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows PowerShell, activate it with `.venv\\Scripts\\Activate.ps1`.

3. Install the packages and start the app:

   ```bash
   pip install -r requirements.txt
   streamlit run app.py
   ```

4. Paste your OpenAI API key into the password field in the app's sidebar, upload a PDF or TXT file up to 10 MB, and ask a question.

## Privacy and limitations

The app sends selected passages from your uploaded document and your question to OpenAI's API. Do not upload sensitive or confidential documents. The API key is entered at runtime and is not stored in the repository. This starter app uses simple keyword matching to choose passages, so it may miss relevant information; scanned PDFs without selectable text are not supported.

## Project files

- `app.py` — Streamlit interface and document question-answering flow.
- `requirements.txt` — Python packages.
- `.gitignore` — excludes virtual environments, caches, and local secret files.

## Next ideas

Try adding DOCX support, citations for the passages used, or a vector database for better retrieval.