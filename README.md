# AI/ML Learning Experiments

This repository is a space to learn and experiment with artificial intelligence
and machine learning. It is used to explore new concepts, try different methods,
and build practical understanding through small, hands-on projects.

## What you'll find here

Experiments may cover topics such as:

- Machine learning fundamentals and model evaluation
- Deep learning and neural networks
- Data preparation, feature engineering, and visualization
- Generative AI, large language models, and prompt techniques
- New libraries, tools, and approaches worth exploring

The focus is on learning. Experiments may be works in progress, and results
should be treated as educational rather than production-ready.

## Working with an experiment

For each experiment, aim to:

1. State the concept or question you want to explore.
2. Record the data, method, and key choices.
3. Run the experiment and capture the outcome.
4. Note what worked, what didn't, and what you would try next.

Keeping experiments in their own clearly named folders or notebooks can make
them easier to revisit and compare.

## Getting started

Browse the experiment folders and notebooks to see what's available. Setup
instructions and dependencies should be documented alongside an experiment
when they are needed.

### Agent experiment

Run these commands from the repository root. They create a virtual environment
in `.venv` (ignored by git) and install the dependencies for `Agents/L3.py`.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r Agents/requirements.txt
export OPENAI_API_KEY="your-api-key"
python Agents/L3.py
```

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r Agents\requirements.txt
$env:OPENAI_API_KEY = "your-api-key"
python Agents\L3.py
```

In VS Code, select `.venv` as the interpreter with **Python: Select
Interpreter** from the Command Palette.

The included `data/Store_Sales_Price_Elasticity_Promotions_Data.parquet` contains
fictional daily sales for three stores and four products in November 2021.
Prices and sales are in US dollars; `sales` is the daily revenue for each
store and product. The script finds it relative to its own location, so it can
be run from any directory.

Generated chart code may require additional libraries.
