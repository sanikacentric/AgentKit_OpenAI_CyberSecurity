# AgentKit - OpenAI CyberSecurity Agent

An AI-powered cybersecurity agent built using **OpenAI's Agents SDK** and **AgentKit** framework. The system detects malicious invoices, routes alerts, applies security guardrails, and sends notifications — all autonomously through a multi-agent workflow.

## Overview

This project demonstrates how to build a real-world **agentic security system** using OpenAI's function-calling primitives combined with a structured workflow engine. It mirrors an enterprise Agent Builder workflow adapted to Python.

## Use Case: Malicious Invoice Detection

The system automates the detection and response to potentially fraudulent or malicious invoices, a common vector for phishing and financial fraud attacks.

## Workflow Architecture

```
Trigger: On New Invoice
      ↓
[n1: Detector Agent]
  - Analyzes invoice content for red flags
  - Checks vendor against known malicious entities
  - Scores risk level (low/medium/high)
      ↓
[n2: Router Agent]
  - Routes based on risk score
  - Low risk → log and continue
  - High risk → escalate to security team
      ↓
[n3: Transformer Agent]
  - Normalizes and enriches alert data
  - Extracts key entities (vendor, amount, date)
      ↓
[n4: Guardrails Agent]
  - Validates output before action
  - Prevents false positive blocking
      ↓
[n5: Notifier Agent]
  - Sends alerts via email/Slack/webhook
  - Logs incident to SIEM
```

## Key Components

### Detector Agent
```python
class DetectorAgent:
    def analyze_invoice(self, invoice_data):
        # Uses OpenAI function calling to extract:
        # - Suspicious vendor names
        # - Anomalous amounts
        # - Urgency language (phishing indicators)
        # - Mismatched payment details
        return risk_assessment
```

### Router Agent
```python
class RouterAgent:
    def route(self, risk_score):
        if risk_score >= 0.8:
            return self.escalate_to_security()
        elif risk_score >= 0.5:
            return self.flag_for_review()
        else:
            return self.log_and_approve()
```

## Files

| File | Description |
|------|-------------|
| `AgentKit.ipynb` | Full implementation notebook |
| `AgentKit_Malicious_Invoice.pdf` | Sample malicious invoice for testing |
| `Agentkit-Langflow.xlsx` | Workflow configuration and agent specs |

## Tech Stack

| Tool | Purpose |
|------|---------|
| OpenAI Agents SDK | Function-calling agent framework |
| AgentKit | Agent workflow orchestration |
| Python / Jupyter | Development environment |
| LangFlow | Visual workflow design |

## Getting Started

```bash
git clone https://github.com/sanikacentric/AgentKit_OpenAI_CyberSecurity.git
cd AgentKit_OpenAI_CyberSecurity
pip install openai jupyter
export OPENAI_API_KEY="your-key-here"
jupyter notebook
```

## Security Patterns Demonstrated

- **Multi-agent security workflows** — Separation of detection, routing, and notification
- **AI-powered threat detection** — LLM-based anomaly detection in documents
- **Guardrails** — Prevent false positives before taking action
- **Audit logging** — Full traceability of all agent decisions

## License

Open source — for educational and demonstration purposes.
