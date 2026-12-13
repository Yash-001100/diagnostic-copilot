# Diagnostic Copilot

Diagnostic Copilot is a prototype for Australian ISP support agents
troubleshooting NBN services. It is designed to identify who owns a fault,
explain the evidence, and suggest one next test. The prototype uses made-up
data only.

## Install on Windows

Install Python 3.11 and make sure `python --version` reports 3.11 in
PowerShell. From the repository root, create the virtual environment and
install the project and its development dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

## Run checks

From the repository root, run the tools installed in the virtual environment.

```powershell
.\.venv\Scripts\ruff.exe check .
.\.venv\Scripts\pytest.exe
.\.venv\Scripts\python.exe eval/run_eval.py
```

The evaluation stub prints `No evaluation yet`.
