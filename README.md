# Image analysis assistant

An experimental Python application combining image analysis, semantic FAQ retrieval and LLM responses.

## Project map

- `cloud/` — Google Cloud Vision and OpenAI integrations.
- `faq/` — retrieval over a local FAQ dataset.
- `ui/` — Flask and Streamlit interfaces.
- `monitoring.py` and `dashboard.py` — monitoring experiments.
- `tests/` — test code.

## Local setup

Python 3.11 recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py --help
```

The application requires appropriate provider credentials for real cloud inference. Supply them through environment variables; never commit them. Review data-handling obligations before submitting sensitive images to a cloud API.

**Status:** experimental prototype. External model inference, cloud credentials, deployment and performance claims have not been independently verified. See [LICENSE](LICENSE).
