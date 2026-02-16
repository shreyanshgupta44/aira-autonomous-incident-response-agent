# Integration Guide

## Connecting AIRA to Monitoring Tools

AIRA receives incidents via a **webhook URL**. Any tool that can send HTTP POST requests can integrate with AIRA.

### Webhook URL
```
http://your-server:5678/webhook/YOUR_WEBHOOK_ID
```

### Expected Input Format
Send a JSON body with the following fields:

```json
{
  "incident_id": "INC-2024-xxxx",
  "severity": "critical|high|medium|low|info",
  "source": "prometheus|cloudwatch|datadog|etc",
  "alert_name": "HighCPUUsage",
  "affected_resource": {
    "type": "service|database|network|etc",
    "name": "my-service",
    "environment": "staging|production",
    "region": "us-east-1"
  },
  "metrics": {},
  "symptoms": ["symptom 1", "symptom 2"],
  "timestamp": "2026-01-01T00:00:00Z"
}
```

### Supported Monitoring Tools

| Tool | Integration Method |
|------|-------------------|
| **Prometheus** | Alertmanager webhook |
| **Datadog** | Webhook integration |
| **CloudWatch** | SNS → Lambda → Webhook |
| **Splunk** | Alert action → Webhook |
| **PagerDuty** | Webhook extension |
| **Motadata AIOps** | Alert action → Webhook |
| **Grafana** | Contact point → Webhook |

### Example: Prometheus Alertmanager

```yaml
# alertmanager.yml
receivers:
  - name: 'aira'
    webhook_configs:
      - url: 'http://your-server:5678/webhook/YOUR_WEBHOOK_ID'
        send_resolved: false
```

### Example: curl

```bash
curl -X POST http://your-server:5678/webhook/YOUR_WEBHOOK_ID \
  -H "Content-Type: application/json" \
  -d @test-payloads/safe-incident.json
```
