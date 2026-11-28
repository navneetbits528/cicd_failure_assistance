# CI/CD Failure Assistant

A local, read-only diagnostic application that analyzes CI/CD pipeline failures using multiple AI decision-making strategies. It compares five classical agents with a tool-enabled LLM agent, presenting their diagnoses, supporting evidence, recommended investigation steps, and confidence scores in a Streamlit interface.

The application is designed to help developers investigate pipeline failures systematically without making changes to source code, infrastructure, or deployments.

## Key capabilities

- **Six diagnostic agents:** Simple Reflex, Model-Based Reflex, Goal-Based, Utility-Based, Learning, and LLM-based.
- **Local LLM execution:** Uses Ollama with Qwen3, with LangChain tools for structured access to pipeline evidence.
- **Consistent comparisons:** Every agent receives the same selected scenario data.
- **Evidence-oriented output:** Displays likely failure category, probable cause, supporting evidence, reasoning, verification checklist, and confidence.
- **Persistent learning history:** The Learning Agent records human-reviewed outcomes in `data/experience.json` and uses those observations in later recommendations.
- **Interactive dashboard:** Run the agents, inspect their results, compare recommendations, record an outcome, and export results as JSON.

## How it works

1. Select a pipeline scenario from the dashboard.
2. The scenario's pipeline status, build logs, test results, dependency information, recent changes, and deployment health are made available to the agents.
3. Five classical agents apply their respective decision strategies.
4. The LLM agent uses local Ollama inference and diagnostic tools to inspect the same scenario evidence before responding.
5. The dashboard presents the six results side by side for review.
6. A reviewer can record whether the Learning Agent's diagnostic approach was successful. That feedback is persisted for subsequent runs.

## Agent strategies

| Agent | Decision approach |
|---|---|
| Simple Reflex | Applies fixed condition-action rules to the current pipeline signals. |
| Model-Based Reflex | Combines current signals with a lightweight model of pipeline stages and recent changes. |
| Goal-Based | Selects an investigation step that advances safe pipeline recovery. |
| Utility-Based | Uses transparent heuristics to balance diagnostic value, effort, reversibility, and operational risk. |
| Learning | Uses human-recorded success and failure counts to adjust how cautiously it recommends investigation steps. |
| LLM (Ollama) | Uses Qwen3 to reason over evidence returned by diagnostic tools and produce an explanatory recommendation. |

The agents may produce different wording or recommendations because they use different decision mechanisms. Their outputs should be compared on the failure category, evidence, likely cause, and next investigation step.

## Architecture

```text
                 +------------------------+
                 |     Streamlit UI       |
                 | Scenario selection     |
                 | Results and comparison |
                 +-----------+------------+
                             |
                     Shared scenario data
                             |
          +------------------+------------------+
          |                  |                  |
  +-------v--------+ +-------v--------+ +-------v--------+
  | Classical      | | Learning       | | LLM Agent      |
  | Agents (4)     | | Agent          | | Ollama/Qwen3   |
  +----------------+ +-------+--------+ +-------+--------+
                              |                  |
                      experience.json     LangChain tools
                                                 |
                                         Scenario evidence
          +--------------------------------------+
          |
  +-------v--------+
  | Agent results  |
  | Comparison     |
  | JSON export    |
  +----------------+
```

## Technology stack

- Python
- Streamlit
- Pandas
- Ollama with Qwen3
- LangChain Core and LangChain Ollama integration
- Pytest

## Prerequisites

- Python 3.10 or newer
- [Ollama](https://ollama.com/download) installed and running locally
- A Qwen3 model downloaded in Ollama (the default dashboard model is `qwen3:8b`)

A smaller Qwen3 model variant can be used on machines with limited memory. Download the variant with Ollama and enter its exact model tag in the dashboard.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/navneetbits528/cicd_failure_assistance.git
cd cicd_failure_assistance
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Set up the local model

Install and start Ollama, then pull the default model:

```bash
ollama pull qwen3:8b
```

Confirm that the model is available:

```bash
ollama list
```

### 5. Launch the application

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit, usually [http://localhost:8501](http://localhost:8501).

## Using the dashboard

1. Choose a scenario from the scenario selector.
2. Review the shared scenario data, if needed.
3. Confirm the Ollama model tag in the model field.
4. Select **Run all six agents**.
5. Expand each agent's result to inspect its diagnosis, reasoning, evidence, checklist, and confidence.
6. Review the comparison table and download the results as JSON.
7. After reviewing the Learning Agent's recommendation, record whether its diagnostic approach was successful. This updates `data/experience.json`.

The LLM agent requires Ollama to be running and the selected model to be available. Classical-agent results can still be produced when the LLM is unavailable.

## Included scenarios

| Scenario | Pipeline condition | Main diagnostic signal |
|---|---|---|
| A | Unit tests fail after a code change | A failing assertion associated with a recent calculation change |
| B | Dependency installation fails | A requested package version cannot be resolved |
| C | Tests pass but deployment checks fail | The application listens on port 8000 while the readiness probe targets port 8080 |
| D | Failure evidence is incomplete | The available logs do not identify the failing stage |

These scenarios are sample inputs for exercising the diagnostic workflow. They are not live integrations with a CI/CD provider.

## Running tests

Run the automated test suite from the repository root:

```bash
pytest -v
```

The classical-agent tests do not require Ollama. LLM behavior should be checked separately with Ollama running and the configured model available.

## Project structure

```text
cicd_failure_assistance/
├── agents/
│   ├── classical.py       # Five classical diagnostic agent strategies
│   └── llm_agent.py       # Ollama LLM agent and diagnostic tools
├── data/
│   └── experience.json    # Persistent Learning Agent history
├── tests/
│   └── test_agents.py    # Automated agent tests
├── app.py                # Streamlit dashboard
├── scenarios.py          # Shared pipeline scenario data
├── requirements.txt      # Python dependencies
├── COMPARISON.md         # Agent decision comparison notes
└── README.md
```

## Design considerations and limitations

- **Read-only by design:** Agents recommend investigation steps; they do not edit code, restart services, roll back releases, or deploy applications.
- **Scenario-driven:** The current implementation analyzes the supplied scenario data. It does not connect directly to GitHub Actions, Jenkins, GitLab CI, or other CI/CD platforms.
- **Learning requires review:** The Learning Agent uses human-entered outcome labels. It does not automatically learn from production pipeline runs.
- **Heuristic confidence:** Confidence values from the classical agents are illustrative scores, not statistically calibrated probabilities.
- **LLM output requires validation:** Local model responses can vary. Check recommendations against the original logs and operational context before acting.
- **Synthetic evidence:** The included scenarios are examples and should not be treated as actual production incident data.

## Security

Do not add API keys, credentials, access tokens, private repository data, or sensitive production logs to the repository or scenario files. Review any diagnostic data before sharing it with a local model or exporting results.
