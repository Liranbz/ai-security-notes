# AI Security Notes | A Practical Guide to AI Security

A concise learning series connecting AI security, the OWASP framework, and data science. Each chapter introduces a concept, illustrates it with an example and a visualization, and ends with a hands-on exercise.

This repository accompanies a LinkedIn learning series. No API key or paid service is required.

## Learning roadmap

| Chapter | What you will learn | Hands-on exercise |
| --- | --- | --- |
| [01 — OWASP Risk Map](topics/01-owasp-overview/README.md) | Where do risks arise in an AI application? | Map information flows |
| [02 — Prompt Injection](topics/02-prompt-injection/README.md) | When external data attempts to become an instruction | Analyze a synthetic scenario |
| [03 — ML-Based Detection](topics/03-ml-detection/README.md) | How do we evaluate a detector, and what is the cost of errors? | Notebook with synthetic data and a chart |
| [04 — Excessive Agency](topics/04-excessive-agency/README.md) | What happens when a model is granted too much authority? | Design permissions and approval gates |

## Get started

[Open the notebook in Google Colab](https://colab.research.google.com/github/Liranbz/ai-security-notes/blob/main/topics/03-ml-detection/starter.ipynb)

Or run it locally with Python 3.10 or later:

```bash
git clone https://github.com/Liranbz/ai-security-notes.git
cd ai-security-notes
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows, activate the virtual environment with `.venv\Scripts\activate`.
Open `topics/03-ml-detection/starter.ipynb` and run the cells in order.

## Chapter structure

One concept → example → diagram → hands-on exercise → limitations and a follow-up question.

The chapters provide a starting point for learning and further exploration, not a production-ready security solution.

## Sources and versions

The risk mapping follows the [OWASP Top 10 for LLM Applications — 2025 edition](https://genai.owasp.org/llm-top-10/), reviewed on November 8, 2026. This is an independent learning repository and is not officially affiliated with OWASP. The explanations and diagrams are original; external sources are subject to their respective licenses.

## Usage and contributions

All examples are synthetic and run locally without model calls, network access, or external tools during execution. Do not upload API keys, real conversations, customer data, or organizational information. See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

Code, original text, and synthetic data in this repository are distributed under the [MIT License](LICENSE).
