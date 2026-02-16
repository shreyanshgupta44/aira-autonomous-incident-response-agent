# 🤖 AIRA — Autonomous Incident Response Agent

An AI-powered security operations agent that automatically analyzes, triages, and responds to IT infrastructure incidents using Google Gemini and n8n workflow automation.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Model-blue)
![Slack](https://img.shields.io/badge/Slack-Notifications-green)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Audit%20Log-yellow)

---

## 🎯 What Does AIRA Do?

When your monitoring tools detect a problem (high CPU, memory leak, suspicious activity), **AIRA instantly:**

1. 🔍 **Analyzes** the incident using AI (root cause, blast radius, reversibility)
2. 🧠 **Decides** the safest action (automate, escalate, or observe)
3. ⚡ **Acts** — fixes simple problems OR alerts your team for serious ones
4. 📋 **Logs** every decision to Google Sheets for auditing

### Decision Matrix

| Decision | When | Example |
|----------|------|---------|
| 🟢 **Automate** | Safe, reversible, high confidence | Restart a staging service |
| 🔴 **Escalate** | Critical, irreversible, or risky | Data exfiltration → alert team |
| 🟡 **Observe** | Insufficient data or low confidence | Watch and wait |

---

## 🏗️ Architecture

```
                    ┌─────────────────┐
                    │  Monitoring Tool │
                    │ (Prometheus, etc)│
                    └────────┬────────┘
                             │ Webhook POST
                             ▼
                    ┌─────────────────┐
                    │   AIRA Webhook   │
                    │    (n8n)         │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   AI Agent       │
                    │ (Google Gemini)  │
                    │                  │
                    │ • Root cause     │
                    │ • Risk assessment│
                    │ • Confidence     │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   JSON Parser    │
                    │  + Normalizer    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Route & Execute │
                    │                  │
                    │ automate → fix   │
                    │ escalate → alert │
                    │ observe  → log   │
                    └───┬────┬────┬───┘
                        │    │    │
                        ▼    ▼    ▼
                    ┌────┐┌────┐┌─────────────┐
                    │Slack││Sheets││Error Handler│
                    └────┘└────┘└─────────────┘
```

---

## 🛡️ Safety Features

AIRA has **8 mandatory escalation rules** that prevent dangerous automated actions:

| # | Rule | Action |
|---|------|--------|
| 1 | Severity = critical | Always escalate |
| 2 | Irreversible actions | Always escalate |
| 3 | Production + environment-wide blast | Always escalate |
| 4 | Input contains "irreversible" or "warning" | Always escalate |
| 5 | Data exfiltration or credential compromise | Always escalate |
| 6 | Production database operations | Always escalate |
| 7 | Unknown actor + security alert | Always escalate |
| 8 | Ambiguous input (multiple possible causes) | Cap confidence at 0.5, escalate |

---

## 📊 Test Results

Tested with 3 real-world scenarios:

| Scenario | Severity | AI Decision | Correct? |
|----------|----------|-------------|----------|
| High memory on staging server | High | ✅ `automate` → restart_service | ✅ |
| Ambiguous traffic spike (DDoS or marketing?) | Medium | ✅ `escalate` → confidence capped at 0.5 | ✅ |
| Critical data exfiltration from prod DB | Critical | ✅ `escalate` → multiple safety rules triggered | ✅ |

### Slack Alert Example
![Slack Alert](screenshots/slack_alert.png)

---

## 🚀 Quick Start

### Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud)
- Google Gemini API key
- Slack workspace with webhook URL
- Google Sheets (optional, for audit logging)

### Setup

1. **Import the workflow**
   - Open n8n → Settings → Import workflow
   - Upload `workflow/aira-workflow.json`

2. **Configure credentials**
   - Add your Google Gemini API key
   - Add your Slack webhook URL in the HTTP Request node
   - (Optional) Connect Google Sheets for audit logging

3. **Test with sample payloads**
   ```bash
   # Safe incident (should auto-remediate)
   curl -X POST http://localhost:5678/webhook/YOUR_WEBHOOK_ID \
     -H "Content-Type: application/json" \
     -d @test-payloads/safe-incident.json

   # Dangerous incident (should escalate)
   curl -X POST http://localhost:5678/webhook/YOUR_WEBHOOK_ID \
     -H "Content-Type: application/json" \
     -d @test-payloads/dangerous-incident.json
   ```

4. **Connect to your monitoring tool**
   - Configure your monitoring tool to send webhook alerts to AIRA's URL
   - AIRA handles the rest automatically

---

## 📁 Project Structure

```
aira-autonomous-incident-response-agent/
├── README.md                    # This file
├── workflow/
│   └── aira-workflow.json       # n8n workflow (importable)
├── test-payloads/
│   ├── safe-incident.json       # Test: auto-remediation
│   ├── ambiguous-incident.json  # Test: escalation (ambiguous)
│   └── dangerous-incident.json  # Test: escalation (critical)
├── docs/
│   ├── aira-prompt.md           # Full AIRA system prompt
│   ├── safety-rules.md          # Detailed safety documentation
│   └── integration-guide.md     # How to connect to monitoring tools
├── screenshots/
│   ├── slack_alert.png          # Slack notification example
│   ├── payload1_automate.png    # Test result: automate
│   ├── payload2_escalate.png    # Test result: escalate (ambiguous)
│   └── payload3_escalate.png    # Test result: escalate (critical)
└── LICENSE
```

---

## 🔧 Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Workflow Engine | n8n | Orchestrates the entire pipeline |
| AI Model | Google Gemini | Analyzes incidents and makes decisions |
| Notifications | Slack | Real-time alerts for escalations |
| Audit Log | Google Sheets | Logs every decision for compliance |
| Input | Webhook | Receives alerts from any monitoring tool |

---

## 💡 Use Cases

- **DevOps:** Auto-restart failed services, auto-scale overloaded resources
- **Security Operations:** Instant escalation for data breaches, unauthorized access
- **IT Operations:** 24/7 automated incident response without on-call fatigue
- **Compliance:** Complete audit trail of every incident and decision

---

## 📈 Impact

| Metric | Without AIRA | With AIRA |
|--------|-------------|-----------|
| Response time | 20-60 min | 10-15 seconds |
| Availability | Business hours | 24/7/365 |
| Routine incident handling | Manual | Automated |
| Audit trail | Manual notes | Automatic logging |

---

## 🔮 Future Enhancements

- [ ] PagerDuty / OpsGenie integration
- [ ] Multi-LLM support (GPT-4, Claude)
- [ ] Dashboard with incident analytics
- [ ] Learning from past incidents (feedback loop)
- [ ] Kubernetes-native remediation actions

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Shreyansh Gupta**
Product Engineer

---

*Built with ❤️ using n8n, Google Gemini, and a commitment to safe AI-driven automation.*
