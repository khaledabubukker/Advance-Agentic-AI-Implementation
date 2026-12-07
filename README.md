# Advance Agentic AI Implementation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/khaledabubukker/Advance-Agentic-AI-Implementation/blob/main/SmartFinance_StockAI_v2_COLAB.ipynb)

A one-notebook, production-style deployment of **Smart Finance + Stock AI**: a multi-agent financial analysis app you can launch from Google Colab with a public URL.

## What you get

- **A Streamlit app** with eight pages, plus a **FastAPI backend**
- **Five CrewAI agents** that research and analyse stocks and finance data
- **A validation loop**: results are checked against a confidence threshold and revised up to a set number of times (both settings are in Cell 1)
- **PDF report export**
- **A public URL** for the app through ngrok, so you can demo it from anywhere

The notebook is titled for production-grade deployment with FastAPI, Streamlit and Railway.

## How to run it

1. Click **Open In Colab** above.
2. Get a free ngrok token from [ngrok.com/signup](https://ngrok.com/signup) (Dashboard, then Your Authtoken).
3. Add it as a Colab Secret named `NGROK_TOKEN` (key icon in the left sidebar). If you skip this, the notebook asks for it with a hidden prompt.
4. Optional: add `OPENAI_API_KEY` as a Colab Secret for live AI analysis. Without it the app runs in demo and finance-only mode.
5. Run the cells in order.

| Cell | What it does |
| --- | --- |
| 1. Config | Loads your keys from Colab Secrets and sets the validation settings |
| 2. Install | Installs the packages, including FastAPI |
| 3. Write files | Creates the `src/`, `config/` and `tests/` structure and writes the app files |
| 4. Launch | Starts the API and the Streamlit app and prints the public URL |
| 5. Restart | Stops everything cleanly if something breaks, then re-run Cell 4 |

## Security

No keys are stored in this repository. Always add them through Colab Secrets and never paste them into a notebook cell.

## Related projects

- [Smart Finance Tracker, version 5](https://github.com/khaledabubukker/digital-smart-finance-tracker-v5): the Dockerised version with a Jenkins pipeline
- [US ground stop case study](https://github.com/khaledabubukker/us-ground-stop-case-study): cascading failure, rate limits and fail-safe design for AI systems

## Licence

See [LICENSE](LICENSE).
